# Playbook provision.yml

`playbooks/provision.yml` crée les VM du SI (fw, idp, sup…) en **clonant le template
cloud-init** de Proxmox. Il tourne sur rasb et pilote Proxmox par son API. Il se lance à la
main, avant le premier `site.yml` d'une nouvelle VM.

```bash
ansible-playbook playbooks/provision.yml                    # toutes les VM de vms.yml
ansible-playbook playbooks/provision.yml -e cible=fw        # une seule VM
ansible-playbook playbooks/provision.yml -e demarrer=false  # créer sans démarrer
```

Prérequis : le template `debian-13-template` (vmid 9000) sur pve, le jeton d'API dans le
vault, le tunnel `wg0` actif. Retour à la liste : [Les playbooks](Playbooks).

## Les données : group_vars/all/vms.yml

La liste des VM n'est pas dans le playbook :

```yaml
vms:
  - { name: fw,   vmid: 110, ip: 10.10.0.1,  cores: 1, memory: 1024, disk: 10, externe: true }
  - { name: idp,  vmid: 120, ip: 10.10.0.5,  cores: 2, memory: 1536, disk: 20 }
  ...
  - { name: sup,  vmid: 150, ip: 192.168.1.71, cores: 2, memory: 4096, disk: 40, node: pve2, reseau: local }
```

| Champ | Sens |
|---|---|
| `name`, `vmid` | Nom et numéro de la VM dans Proxmox |
| `ip` | Adresse fixe, posée par cloud-init |
| `cores`, `memory`, `disk` | CPU, mémoire (Mio), disque (Go) |
| `externe: true` | 2e carte réseau sur le réseau local (fw seulement) |
| `node` | Nœud Proxmox qui porte la VM (défaut : pve) |
| `reseau: local` | Carte unique sur le réseau local (vmbr0) au lieu du réseau interne derrière fw |

L'ordre compte : fw est en premier, il porte la passerelle des autres.

## L'en-tête du play

```yaml
- name: Créer les VM sur Proxmox
  hosts: proxmox[0]
  gather_facts: false
  connection: local
```

| Ligne | Ce qu'elle veut dire |
|---|---|
| `hosts: proxmox[0]` | Le premier membre du groupe `proxmox`, donc pve : c'est lui qui porte le template. |
| `gather_facts: false` | Pas de relevé d'informations système : inutile ici. |
| `connection: local` | Les tâches s'exécutent **sur rasb**, qui parle à l'API de pve. On ne se connecte pas à pve en SSH (sauf pour 3 tâches, qui le disent). |

## Les variables du play

```yaml
  vars:
    ansible_python_interpreter: /opt/pipx/venvs/ansible/bin/python
    demarrer: true
    cible: ""
    vms_cibles: >-
      {{ vms | selectattr('name', 'equalto', cible) | list if cible else vms }}
    vms_locales: "{{ vms_cibles | selectattr('reseau', 'defined') | selectattr('reseau', 'equalto', 'local') | list }}"
    pve_api: &pve_api
      api_host: "{{ pve_api_host }}"
      api_user: "{{ pve_api_user }}"
      api_token_id: "{{ pve_api_token_id }}"
      api_token_secret: "{{ pve_api_token_secret }}"
      validate_certs: false
    pve: &pve
      <<: *pve_api
      node: "{{ pve_node }}"
```

- `ansible_python_interpreter` : le Python de l'Ansible partagé, qui contient la
  bibliothèque d'API Proxmox.
- `demarrer`, `cible` : valeurs par défaut, remplacées par `-e demarrer=false` ou
  `-e cible=fw`.
- `vms_cibles` : si `cible` est donné, la seule VM de ce nom ; sinon toutes. `>-` permet
  d'écrire l'expression sur plusieurs lignes.
- `vms_locales` : parmi elles, celles qui ont `reseau: local`.
- `&pve_api` / `*pve_api` / `<<:` : une **ancre YAML**. `&pve_api` nomme le bloc de
  connexion à l'API, `<<: *pve_api` le recopie ailleurs. Les tâches écrivent ainsi
  `<<: *pve` au lieu de répéter les 6 lignes. Le jeton vient du vault.

## Les tâches, dans l'ordre

### 1. La mémoire tient sur chaque nœud

```yaml
    - name: Vérifier que la mémoire des VM tient dans chaque nœud
      ansible.builtin.assert:
        that: memoire_noeud | int <= hostvars[item].pve_memoire_max_vms | int
      loop: "{{ groups['proxmox'] }}"
```

`assert` arrête tout si la condition est fausse. Pour pve puis pve2, on additionne la
mémoire des VM qui y vivent et on la compare à `pve_memoire_max_vms` du nœud
(`host_vars/pve`, `host_vars/pve2`). On découvre l'erreur avant d'avoir créé quoi que ce soit.

### 2. Le template existe

`proxmox_vm_info` cherche `pve_template` ; `failed_when: … length == 0` fait échouer la
tâche s'il n'est pas trouvé.

### 3. Cloner le template

```yaml
    - name: Cloner le template
      community.proxmox.proxmox_kvm:
        <<: *pve
        clone: "{{ pve_template }}"
        name: "{{ item.name }}"
        newid: "{{ item.vmid }}"
        storage: "{{ pve_storage }}"
        full: true
        timeout: 300
      loop: "{{ vms_cibles }}"
```

Une VM par tour de boucle. `full: true` = clone complet (disque indépendant du template).
Une VM qui existe déjà n'est pas recréée.

### 4. Migrer les VM vers leur nœud

`proxmox_vm_info` relève sur quel nœud est chaque VM qui a un champ `node`. Puis :

```yaml
    - name: Migrer les VM vers leur nœud
      ansible.builtin.command: "qm migrate {{ item.item.vmid }} {{ item.item.node }}"
      delegate_to: "{{ item.proxmox_vms[0].node }}"
      connection: ssh
      become: true
      when:
        - item.proxmox_vms | length > 0
        - item.proxmox_vms[0].node != item.item.node
```

- `delegate_to` + `connection: ssh` : cette tâche s'exécute en SSH **sur le nœud qui porte
  la VM**, car `qm` est une commande locale de Proxmox.
- `when` : seulement si la VM n'est pas déjà sur le bon nœud. La migration est hors ligne
  (VM arrêtée) car le stockage `local-lvm` n'est pas partagé entre nœuds.
- `item.item` : la boucle porte sur les résultats de la tâche précédente ; `item.item` est
  la VM d'origine dans `vms`.

### 5. Dimensionner CPU et mémoire

`proxmox_kvm` avec `update: true` règle `cores`, `memory` et `onboot: true` (démarrage avec
l'hyperviseur).

### 6. Agrandir le disque

`qm config` lit la configuration (en SSH sur le nœud), puis `qm resize … scsi0 <disk>G`
agrandit le disque **seulement si** `size=<disk>G` n'apparaît pas déjà (`when`).

### 7. Cartes réseau

- Pour les VM `externe` (fw) : ajoute `net1` sur `pve_bridge_externe` (réseau local).
- Pour les VM `reseau: local` (sup) : met `net0` sur le réseau local au lieu du réseau
  interne.

### 8. Injecter cloud-init

```yaml
        ciuser: ansible
        sshkeys: "{{ lookup('ansible.builtin.file', '/etc/ansible/smb111.pub') }}"
        nameservers: "{{ '1.1.1.1' if item.name == 'fw' or item in vms_locales else passerelle_interne }}"
        ipconfig:
          ipconfig0: ip=<ip>/24,gw=<passerelle>
          ipconfig1: ip=<ip externe de fw>   # fw seulement
```

Au premier démarrage, cloud-init crée le compte `ansible` avec la clé publique du projet
(pas de mot de passe), pose l'adresse IP, la passerelle (fw pour les VM internes, la box
pour fw et sup) et le DNS.

### 9. Démarrer et attendre SSH

`state: started` démarre chaque VM (sauf `-e demarrer=false`), puis `wait_for` attend que
le port 22 réponde, jusqu'à 5 minutes. fw est exclu de l'attente : il n'est joignable
qu'une fois configuré par `site.yml`.

### 10. Récapitulatif

Affiche le nombre et les noms des VM traitées.

## Après provision.yml

```bash
ansible-playbook site.yml --limit fw      # fw en premier : il porte le réseau interne
ansible-playbook site.yml --limit idp
```

Voir [Hyperviseur Proxmox](Hyperviseur-Proxmox) et [Première installation](Premiere-installation).
