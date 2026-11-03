# Hyperviseur Proxmox (pve)

Installation de l'hyperviseur, mise sous contrôle d'Ansible, et création des machines
virtuelles du SI. Le second nœud, `pve2`, a sa propre page : [Cluster Proxmox](Cluster-Proxmox).

| Élément | Valeur |
|---|---|
| Version | Proxmox VE 9 (base Debian 13) |
| Nom du nœud | `pve` (c'est ce nom que l'API utilise, `pve_node`) |
| Adresse sur le réseau local | 192.168.1.180 |
| Adresse dans le tunnel wg0 | 10.99.0.100 |
| Stockage des disques | `local-lvm` |
| Pont externe / interne | `vmbr0` (réseau de la box) / `vmbr1` (réseau des VM, derrière `fw`) |

## 1. Installation (manuel, une fois)

**BIOS** : activer VT-x / AMD-V (virtualisation) et VT-d / AMD-Vi (IOMMU), ainsi que le
Wake-on-LAN (voir [Reveil PVE](Reveil-PVE)).

**Installateur** :

| Champ | Valeur |
|---|---|
| Disque | ZFS RAID1 avec deux disques, `ext4` sinon (avec ZFS, limiter `ARC max size` à ~4 Go) |
| FQDN | doit contenir un point (`pve.smb111.lan`) |
| IP | fixe (192.168.1.180), hors plage DHCP ou réservée sur la box |
| Passerelle | 192.168.1.254 (la box) |

**Câble Ethernet obligatoire** : le Wi-Fi ne peut pas porter les VM (un point d'accès n'accepte
qu'une adresse MAC par station, et jette les trames des VM).

**Portable** : neutraliser la mise en veille à la fermeture du capot :

```bash
sed -i 's/^#*HandleLidSwitch=.*/HandleLidSwitch=ignore/' /etc/systemd/logind.conf
sed -i 's/^#*HandleLidSwitchExternalPower=.*/HandleLidSwitchExternalPower=ignore/' /etc/systemd/logind.conf
systemctl restart systemd-logind
```

**Dépôts** : interface → nœud → *Updates → Repositories* : désactiver `pve-enterprise`, ajouter
`No-Subscription`, puis `apt update && apt full-upgrade -y`.

**Pont interne** : *System → Network → Create → Linux Bridge*, nom `vmbr1`, **tous les autres
champs vides**, puis *Apply Configuration*. Résultat attendu :

```
auto vmbr1
iface vmbr1 inet manual
        bridge-ports none
        bridge-stp off
        bridge-fd 0
```

`inet manual` (aucune adresse) et `bridge-ports none` (aucune carte) garantissent que
**l'hyperviseur ne peut pas router vers le réseau des VM** : seul `fw` le peut. C'est la règle
d'architecture la plus importante.

## 2. Tunnel wg0 (manuel)

L'hyperviseur est un pair du tunnel d'administration dont `rasb` est le serveur.

Sur `pve` :

```bash
apt install -y wireguard-tools
umask 077
wg genkey > /etc/wireguard/privatekey
wg pubkey < /etc/wireguard/privatekey          # à déclarer côté rasb
```

Dans le dépôt, `group_vars/all/wireguard.yml` (PR, puis `ansible-playbook site.yml --limit rasb --tags wireguard`) :

```yaml
  - name: proxmox
    public_key: "<clé publique de pve>"
    ip: 10.99.0.100
```

Sur `pve`, `/etc/wireguard/wg0.conf` (`chmod 600`) :

```ini
[Interface]
PrivateKey = <contenu de /etc/wireguard/privatekey>
Address = 10.99.0.100/32

[Peer]
PublicKey = <clé publique de rasb : sudo wg show wg0 public-key>
Endpoint = 192.168.1.90:51820
AllowedIPs = 10.99.0.0/24
PersistentKeepalive = 25
```

```bash
systemctl enable --now wg-quick@wg0
```

Vérification depuis `rasb` : `ping 10.99.0.100`, puis
`curl -k -o /dev/null -w '%{http_code}\n' https://10.99.0.100:8006`.

## 3. Accès d'Ansible (manuel)

Proxmox n'installe pas `sudo` et n'utilise que `root`, or le rôle `common` interdit la
connexion SSH en root. Ansible passe donc par un compte dédié, `ansible` :

```bash
apt install -y sudo
useradd -m -s /bin/bash ansible
echo 'ansible ALL=(ALL) NOPASSWD: ALL' > /etc/sudoers.d/ansible && chmod 440 /etc/sudoers.d/ansible
install -d -m 700 -o ansible -g ansible /home/ansible/.ssh
# coller le contenu de /etc/ansible/smb111.pub de rasb :
echo 'from="10.99.0.1,192.168.1.90" <clé publique>' > /home/ansible/.ssh/authorized_keys
chown ansible:ansible /home/ansible/.ssh/authorized_keys && chmod 600 /home/ansible/.ssh/authorized_keys
```

> **Toujours garder un accès hors bande** (la console web de Proxmox, ou le clavier) avant
> d'appliquer un rôle de durcissement à une machine dont on dépend pour se connecter.

**Jeton d'API**, pour `provision.yml` : *Datacenter → Permissions → Users* : utilisateur
`ansible`, realm `pve` ; permission sur `/` avec le rôle `PVEAdmin` ; *API Tokens* : token ID
`smb111`, **Privilege Separation décoché**. La valeur ne s'affiche qu'une fois : elle va dans le
vault sous `vault_pve_token`.

Puis, depuis `rasb` :

```bash
ansible pve -m ping
ansible-playbook site.yml --limit pve        # durcissement, comptes, pare-feu, Wake-on-LAN
```

Les variables de l'hyperviseur sont dans `group_vars/proxmox/main.yml` (API, stockage,
template, ponts, mémoire allouable aux VM) et `host_vars/pve/main.yml`.

## 4. Template cloud-init (manuel, une fois)

Créé une fois, cloné pour chaque VM.

```bash
cd /var/lib/vz/template/iso
wget https://cloud.debian.org/images/cloud/trixie/latest/debian-13-genericcloud-amd64.qcow2
wget https://cloud.debian.org/images/cloud/trixie/latest/SHA512SUMS
sha512sum -c SHA512SUMS --ignore-missing 2>/dev/null | grep amd64     # doit dire OK

qm create 9000 --name debian-13-template --memory 2048 --cores 2 \
  --net0 virtio,bridge=vmbr1 --ostype l26
qm importdisk 9000 debian-13-genericcloud-amd64.qcow2 local-lvm
qm set 9000 --scsihw virtio-scsi-pci --scsi0 local-lvm:vm-9000-disk-0
qm set 9000 --ide2 local-lvm:cloudinit
qm set 9000 --boot order=scsi0 --serial0 socket --vga serial0
qm set 9000 --agent enabled=1
qm template 9000
```

- La vérification SHA512 est obligatoire avant d'utiliser une image système.
- `--serial0 socket --vga serial0` : sans console série, la console Proxmox reste noire.
- Le disque du template fait la taille de l'image ; il est agrandi par VM au clonage.

## 5. Créer les VM

Les VM sont décrites dans `group_vars/all/vms.yml` : c'est le seul fichier à modifier pour en
ajouter une (nom, vmid, IP, CPU, mémoire, disque, nœud, réseau).

```bash
ansible-playbook playbooks/provision.yml                  # toutes les VM
ansible-playbook playbooks/provision.yml -e cible=idp     # une seule
ansible-playbook playbooks/provision.yml -e demarrer=false
```

Enchaînement : vérification du template → clonage → CPU et mémoire → agrandissement du disque →
interface externe (`fw` seulement) → cloud-init → migration vers son nœud si besoin → démarrage
→ attente de SSH.

- **`fw` d'abord** : elle est la passerelle et le DNS des autres VM.
- `provision.yml` décrit une **action**, pas un état (le module Proxmox renvoie toujours
  `changed`) : c'est pourquoi il est séparé de `site.yml`, qui doit rester rejouable sans effet.
- Le module s'exécute sur `rasb` avec le Python d'Ansible partagé
  (`ansible_python_interpreter: /opt/pipx/venvs/ansible/bin/python`), qui contient `proxmoxer`.

## Commandes de référence

```bash
# Sur l'hyperviseur
pvesm status                 # stockages
qm list                      # VM
qm config <vmid>
qm start|stop <vmid>
pveversion

# Depuis rasb
ansible pve -m ping
ansible-playbook playbooks/provision.yml -e cible=<nom>
```
