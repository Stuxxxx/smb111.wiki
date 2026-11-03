# Machine d'administration (rasb)

`rasb` est un Raspberry Pi 5 (8 Go) sur le réseau local, à l'adresse `192.168.1.90`
(`10.99.0.1` dans le tunnel wg0). Il ne rend **aucun service de production** : il construit,
pilote et entretient le reste du SI.

| Fonction | Assurée par |
|---|---|
| Nœud de contrôle Ansible (un clone du dépôt par administrateur) | rôle `poste_admin` |
| Serveur du tunnel d'administration wg0 | rôle `wireguard` ([Tunnel d'administration](Tunnel-d-administration)) |
| Lien wg1 vers `fw`, seul chemin vers le réseau des VM | rôle `wg_lien` |
| Tâches programmées : contrôle, sauvegarde, maintenance, veille | rôle `poste_admin` ([Notifications](Notifications)) |
| Réveil et extinction des hyperviseurs | rôle `poste_admin` ([Reveil PVE](Reveil-PVE)) |

Cette page décrit l'installation d'un `rasb` neuf. Seules les étapes 1 à 3 sont manuelles :
tout le reste est posé par `site.yml`.

## 1. Système (manuel)

Raspberry Pi OS 64 bits basé sur Debian 13 (trixie), nom d'hôte `rasb`, utilisateur initial
`sacha`, SSH activé.

```bash
sudo apt update && sudo apt full-upgrade -y
```

**Pages mémoire de 4 Ko.** Le noyau par défaut du Pi 5 utilise des pages de 16 Ko, mal
supportées par certains logiciels (bases de données notamment). On force le noyau générique :

```bash
echo "kernel=kernel8.img" | sudo tee -a /boot/firmware/config.txt
sudo reboot
getconf PAGESIZE        # 4096
```

**cgroups mémoire**, requis pour limiter les ressources des conteneurs :

```bash
sudo sed -i 's/$/ cgroup_memory=1 cgroup_enable=memory/' /boot/firmware/cmdline.txt
sudo reboot
cat /sys/fs/cgroup/cgroup.controllers    # doit contenir "memory"
```

> `cmdline.txt` doit tenir sur **une seule ligne**, sous peine de rendre le système non amorçable.

## 2. Réseau et accès (manuel)

- Câble Ethernet (`eth0`) et **réservation DHCP** sur la box : `192.168.1.90`. Le Wi-Fi n'est pas
  utilisé.
- Clé SSH de ton poste déposée sur le Pi : `ssh-copy-id sacha@192.168.1.90`.
- Sur la box, redirection de **51820/UDP** vers `rasb` : c'est le seul port ouvert sur Internet,
  pour le tunnel wg0.

Le durcissement SSH (clé uniquement, pas de root) et fail2ban sont posés ensuite par le rôle
`common`. Le réseau local est en liste blanche de fail2ban sur `rasb` (`host_vars/rasb/main.yml`)
pour éviter de se bannir pendant les tests.

## 3. Premier passage d'Ansible (manuel, une fois)

> Procédure reconstituée à partir du code et des notes d'installation : elle n'a pas été
> rejouée sur un Pi neuf. Si une étape diffère, corrige cette page.

Ansible n'est pas encore installé : on l'installe pour soi, le temps du premier passage, qui
installe ensuite la version partagée.

```bash
sudo apt install -y pipx git
pipx install --include-deps ansible
pipx inject ansible kubernetes proxmoxer requests
git clone https://github.com/Stuxxxx/smb111.git ~/smb111 && cd ~/smb111
~/.local/bin/ansible-galaxy collection install -r requirements.yml
```

`ansible.cfg` lit le mot de passe du vault dans `/etc/ansible/vault_pass` : il faut le poser à
la main pour ce premier passage (le rôle `poste_admin` le reprendra ensuite, avec le groupe
`admins`). Écrire aussi `~/vault_bootstrap.yml` (droits `600`, voir
[Secrets et vault](Secrets-et-vault)) :

```bash
sudo install -d /etc/ansible
sudo sh -c 'cat > /etc/ansible/vault_pass' && sudo chown root:sacha /etc/ansible/vault_pass && sudo chmod 640 /etc/ansible/vault_pass
# (coller le mot de passe, Entrée, puis Ctrl+D)
~/.local/bin/ansible-playbook site.yml --limit rasb -e @~/vault_bootstrap.yml
```

Ce passage pose `/etc/ansible/vault_pass` et la clé des machines `/etc/ansible/smb111`, installe
Ansible et ses collections pour tous les administrateurs (`/usr/local/bin`,
`/usr/share/ansible/collections`), crée les comptes des admins, le tunnel wg0, le lien wg1 et
les tâches programmées. Les passages suivants se lancent simplement avec
`ansible-playbook site.yml`.

## 4. Ce que pose le rôle poste_admin

| Élément | Emplacement |
|---|---|
| Ansible partagé (pipx) et ses bibliothèques Python | `/opt/pipx`, commandes dans `/usr/local/bin` |
| Collections de `requirements.yml` | `/usr/share/ansible/collections` |
| Mot de passe du vault | `/etc/ansible/vault_pass` (`640 root:admins`) |
| Clé SSH des machines | `/etc/ansible/smb111` (`640 root:admins`) et `.pub` |
| Copie réservée du dépôt pour les tâches programmées | `/var/lib/smb111/depot` |
| Timers : `check`, `sauvegarde`, `maintenance`, `veille-supervision`, `ansible-pull` | selon `admin_*_enabled` dans `host_vars/rasb/main.yml` |
| Notifications par e-mail des admins | `smb111-notifier`, `notification-echec@.service` |
| Réveil et extinction des hyperviseurs | `reveil-pve`, `extinction-pve`, `smb111-avec-pve` |

## 5. Clés présentes sur rasb

| Fichier | Usage | Phrase de passe |
|---|---|---|
| `/etc/ansible/smb111` | Ansible → compte `ansible` des machines | non (tâches programmées) |
| `~/.ssh/github` de chaque admin | pousser sur GitHub depuis `rasb` | au choix |
| `~/.ssh/authorized_keys` de chaque admin | clés de `keys/<nom>.pub`, gérées par Ansible | — |

L'agent SSH ne doit pas être transféré (`ssh -A`) : il exposerait ta clé personnelle à
l'administrateur root de toute machine où tu te connectes.

## Vérifier

```bash
ansible all -m ping
systemctl list-timers --no-pager | grep -E 'check|sauvegarde|maintenance|veille|apt'
sudo wg show                      # wg0 (postes, pve) et wg1 (fw) avec des handshakes récents
```
