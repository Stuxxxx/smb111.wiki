# Comprendre le dépôt

Cette page explique Ansible à partir des vrais fichiers du dépôt, pour quelqu'un qui le
découvre.

## Ansible en deux minutes

Ansible **décrit l'état voulu** des machines dans des fichiers YAML, puis se connecte à chacune
en SSH pour la mettre dans cet état. On ne lui dit pas « tape telle commande », on lui dit « le
paquet fail2ban doit être installé, ce fichier doit avoir ce contenu, ce service doit tourner ».

- **Pas d'agent.** Rien n'est installé sur les machines gérées à part Python et SSH. Tout part
  du *nœud de contrôle* : `rasb`.
- **Idempotence.** Relancer un playbook dix fois donne le même résultat. Ce qui est déjà
  conforme s'affiche `ok`, ce qu'Ansible a dû modifier s'affiche `changed`.
- **Le dépôt est la vérité.** Une modification faite à la main sur une machine est écrasée au
  passage suivant.

| Notion | En clair | Exemple dans le dépôt |
|---|---|---|
| Inventaire | la liste des machines et leurs groupes | `inventory.ini` |
| Playbook | « sur tel groupe, applique ça » | `site.yml`, `playbooks/maintenance.yml` |
| Play | un bloc d'un playbook : des machines + ce qu'on y fait | « Pare-feu du SI » dans `site.yml` |
| Tâche | une action élémentaire | « Paquets de base » dans `roles/common` |
| Module | l'outil qu'utilise une tâche | `ansible.builtin.apt`, `ansible.builtin.template` |
| Rôle | un paquet réutilisable de tâches, fichiers et variables | `roles/common`, `roles/keycloak` |
| Handler | une tâche lancée seulement si on l'a prévenue d'un changement | `restart sshd` |
| Template | un fichier modèle avec des trous remplis par des variables | `jail.local.j2` |
| Variables | les valeurs qui personnalisent tout ça par machine | `group_vars/`, `host_vars/` |
| Vault | un fichier de variables chiffré | `group_vars/all/vault.yml` |
| Collection | un paquet de modules supplémentaires | `community.postgresql` |

## Carte du dépôt

| Chemin | Ce que c'est |
|---|---|
| `ansible.cfg` | configuration : inventaire, compte SSH `ansible`, clé `/etc/ansible/smb111`, mot de passe du vault |
| `inventory.ini` | les machines (`rasb`, `pve`, `pve2`, `fw`, `idp`, `sup`) rangées en groupes |
| `site.yml` | playbook principal : configure tout le SI |
| `playbooks/` | playbooks d'exploitation : `admins.yml`, `provision.yml`, `maintenance.yml`, `check.yml`, `sauvegarde.yml`, `restauration.yml`, `pki-init.yml` |
| `roles/` | un dossier par brique : `common`, `admins`, `poste_admin`, `fw`, `keycloak`, `supervision`… |
| `group_vars/all/` | variables communes : réseau, admins, VM, mail, PKI… et `vault.yml` |
| `group_vars/<groupe>/` | variables d'un groupe (`proxmox`, `interne`) |
| `host_vars/<machine>/main.yml` | variables d'une seule machine |
| `requirements.yml` | collections à installer |
| `keys/` | clés SSH publiques des admins (`keys/<nom>.pub`) |
| `pki/` | certificats de l'autorité interne (la clé de l'intermédiaire est chiffrée) |
| `.github/workflows/` | la CI (gitleaks) |

Un rôle a toujours la même forme : `tasks/main.yml` (le point d'entrée), `handlers/main.yml`,
`defaults/main.yml` (valeurs par défaut), `templates/*.j2`, parfois `files/`.

## L'inventaire

```ini
[admin]
rasb ansible_connection=local ansible_user=sacha

[proxmox]
pve ansible_host=10.99.0.100 ansible_user=ansible
pve2 ansible_host=192.168.1.181 ansible_user=ansible

[pare_feu]
fw ansible_host=192.168.1.70 ansible_user=ansible

[interne]
idp ansible_host=10.10.0.5

[supervision]
sup ansible_host=192.168.1.71
```

- `rasb`, `pve`… sont les **noms d'inventaire** : ceux qu'on retrouve dans `host_vars/` et dans
  `--limit`.
- `ansible_host` est l'adresse réelle : `pve` par le tunnel wg0, `idp` par le lien wg1 vers le
  réseau interne, `fw`, `pve2` et `sup` sur le réseau local.
- `ansible_connection=local` : `rasb` se gère lui-même, sans SSH.
- Le groupe implicite **`all`** contient toutes les machines.

## Playbooks, tâches, handlers

Un play de `site.yml` :

```yaml
- name: Pare-feu du SI
  hosts: pare_feu        # le groupe de inventory.ini
  become: true           # passer root (sudo)
  roles:
    - compte_ansible
    - role: fw
      tags: [fw]
```

Une tâche, dans `roles/common/tasks/main.yml` :

```yaml
- name: Durcissement SSH
  ansible.builtin.template:
    src: 00-hardening.conf.j2
    dest: /etc/ssh/sshd_config.d/00-hardening.conf
    validate: /usr/sbin/sshd -t -f %s    # refuse un fichier qui casserait ssh
  notify: restart sshd                   # prévenir le handler si changement
```

Le handler `restart sshd` ne tourne **qu'une fois, à la fin du play**, et seulement si le
fichier a changé. Autres mots-clés fréquents : `loop` (répéter pour chaque élément, `item`),
`when` (condition), `register` (garder un résultat), `tags` (étiquette). Les `{{ … }}` sont du
Jinja2 : ils sont remplacés par la valeur des variables.

## Rôles, templates et variables : l'exemple de fail2ban

1. Le template `roles/common/templates/jail.local.j2` contient `ignoreip = {{ fail2ban_ignoreip }}`.
2. La valeur par défaut est dans `roles/common/defaults/main.yml` : `127.0.0.1/8 ::1`.
3. Des surcharges l'adaptent :

| Fichier | S'applique à | `fail2ban_ignoreip` |
|---|---|---|
| `roles/common/defaults/main.yml` | tout le monde | `127.0.0.1/8 ::1` |
| `group_vars/interne/main.yml` | `idp` | + l'adresse wg1 de `rasb` |
| `group_vars/proxmox/main.yml` | `pve`, `pve2` | + wg0, `rasb` et les nœuds du cluster |
| `host_vars/fw/main.yml` | `fw` | + `rasb` |
| `host_vars/rasb/main.yml` | `rasb` | + tout le réseau local |

4. Résultat : un seul modèle, un `jail.local` différent sur chaque machine.

Priorité, du plus faible au plus fort : `defaults/` du rôle → `group_vars/all/` →
`group_vars/<groupe>/` → `host_vars/<machine>/` → `vars:` d'un play → `-e` en ligne de commande.
Pour changer un comportement sur une seule machine, on surcharge sa variable dans
`host_vars/`, on ne touche pas au rôle.

Les secrets suivent une convention : ils s'appellent `vault_…` dans `vault.yml`, et une
variable lisible pointe dessus (`mail_service_mdp: "{{ vault_mail_service_mdp }}"`). Voir
[Secrets et vault](Secrets-et-vault).

## Tags, --limit, --check

- `--limit idp` : seulement ces machines. `--limit 'all:!pve2'` : tout sauf `pve2`.
- `--tags fw` : seulement les rôles marqués `fw`. Attention, `common`, `poste_admin` et
  `compte_ansible` n'ont pas de tag : ils ne tournent qu'avec un `site.yml` complet.
- `--check --diff` : répétition à blanc, montre les lignes qui changeraient.
- `ansible-playbook site.yml --list-tags` liste les tags.

Les collections de `requirements.yml` apportent les modules hors `ansible.builtin`
(`community.postgresql` pour Keycloak, `community.proxmox` pour `provision.yml`,
`middleware_automation.keycloak` pour les comptes…). Elles sont installées sur `rasb` par le
rôle `poste_admin`.

## Ce que fait `ansible-playbook site.yml`

Les plays tournent dans l'ordre du fichier ; dans un play, chaque tâche s'exécute sur toutes
ses machines avant de passer à la suivante.

1. **Préparation** : lecture de `ansible.cfg`, de l'inventaire, des variables, déchiffrement du vault.
2. **Configuration commune** (toutes les machines) : `common` (paquets, SSH, fail2ban, mises à
   jour de sécurité), `pki` (certificat racine), `alloy` (agent de supervision).
3. **Machine d'administration** (`rasb`) : `poste_admin` (Ansible partagé, tâches programmées,
   vault), `wireguard` (wg0), `wg_lien` (wg1 côté `rasb`).
4. **Hyperviseur** (`pve`, `pve2`) : `pve_firewall`, `wol`.
5. **Pare-feu du SI** (`fw`) : `compte_ansible`, `fw` (nftables, DNS/DHCP), `wg_lien`, `relais_mail`.
6. **VM du réseau interne** (`idp`) : `compte_ansible`.
7. **Fournisseur d'identité** (`idp`) : `keycloak`, `keycloak_comptes`.
8. **Supervision** (`sup`) : `compte_ansible`, `supervision`.
9. **Gestion des administrateurs** : `playbooks/admins.yml` (rôle `admins`) sur toutes les machines.
10. **PLAY RECAP** : un bilan par machine.

| Résultat | Sens |
|---|---|
| `ok` | déjà conforme |
| `changed` | Ansible a modifié quelque chose ; un 2e passage doit donner 0 |
| `skipped` | tâche sautée par un `when` |
| `failed` | erreur : la machine est retirée de la suite, les autres continuent |
| `unreachable` | SSH impossible (machine éteinte, tunnel coupé) |
