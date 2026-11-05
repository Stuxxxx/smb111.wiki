# Playbook admins.yml

`playbooks/admins.yml` crée les comptes nominatifs des administrateurs sur **toutes les
machines** : compte, droit sudo et clé SSH. Il se lance à la main, et `site.yml` l'appelle
à la fin. Il n'a pas de timer.

```bash
ansible-playbook playbooks/admins.yml --check --diff     # simuler
ansible-playbook playbooks/admins.yml                    # appliquer
ansible-playbook playbooks/admins.yml --limit idp        # une seule machine
```

Retour à la liste : [Les playbooks](Playbooks).

## 1. Le fichier playbooks/admins.yml

Un playbook ne fait presque rien lui-même : il dit **sur quelles machines** appliquer
**quel rôle**. Le vrai travail est dans le rôle (partie 2).

```yaml
---
# Accès des administrateurs : comptes, sudo et clés SSH.
# Lancé seul (ansible-playbook playbooks/admins.yml), par site.yml et par
# ansible-pull quand il est activé (admin_pull_playbook).
- name: Gestion des administrateurs
  hosts: all
  become: true
  roles:
    - admins
```

| Ligne | Ce qu'elle veut dire |
|---|---|
| `---` | Début d'un fichier YAML. Pure convention, sans effet. |
| `# …` | Commentaires, ignorés par Ansible. Ils disent qui lance ce playbook : toi à la main, `site.yml` (qui l'importe à la fin), ou `ansible-pull` (désactivé aujourd'hui, voir [Convergence automatique](Convergence-automatique)). |
| `- name: Gestion des administrateurs` | Début d'un « play ». Le tiret dit que c'est un élément de liste : un playbook est une liste de plays, ici un seul. Le nom s'affiche dans le terminal (`PLAY [Gestion des administrateurs]`). |
| `hosts: all` | Les machines visées : `all` = toutes celles de `inventory.ini` (rasb, pve, pve2, fw, idp, sup). On peut réduire au lancement avec `--limit`. |
| `become: true` | Passer root (via sudo) sur chaque machine. Indispensable : créer des comptes ou écrire dans `/etc/sudoers.d` demande root. |
| `roles:` | La liste des rôles à appliquer, dans l'ordre. |
| `- admins` | Le rôle `admins`. Ansible lit `roles/admins/tasks/main.yml` (le dossier `roles/` est indiqué par `roles_path` dans `ansible.cfg`). |

Ce que le fichier **ne dit pas** mais qui s'applique quand même, via `ansible.cfg` : on se
connecte avec le compte `ansible` (`remote_user`) et la clé `/etc/ansible/smb111`
(`private_key_file`), et la liste des machines vient de `inventory.ini`. Sur rasb, pas de
SSH : l'inventaire dit `ansible_connection=local`.

## 2. Le rôle roles/admins/tasks/main.yml

Le rôle contient 5 tâches, exécutées dans l'ordre sur chaque machine. Chaque tâche = un
`name` (affiché dans le terminal) + un **module** (l'outil Ansible utilisé) + ses
paramètres.

### Tâche 1 : installer sudo

```yaml
- name: Paquet sudo
  ansible.builtin.apt:
    name: sudo
    state: present
```

- `ansible.builtin.apt` : le module qui gère les paquets Debian (comme `apt install`).
- `name: sudo` : le paquet concerné.
- `state: present` : il doit être installé. Déjà là → `ok`, rien ne se passe.

### Tâche 2 : créer le groupe admins

```yaml
- name: Groupe admins
  ansible.builtin.group:
    name: admins
    state: present
```

- `ansible.builtin.group` : gère les groupes Unix (comme `groupadd`).
- Le groupe `admins` doit exister.

### Tâche 3 : donner sudo au groupe

```yaml
- name: Le groupe admins peut utiliser sudo sans mot de passe
  ansible.builtin.copy:
    dest: /etc/sudoers.d/admins
    content: "%admins ALL=(ALL) NOPASSWD: ALL\n"
    mode: "0440"
    validate: visudo -cf %s
```

- `ansible.builtin.copy` avec `content` : écrit ce texte dans le fichier `dest`.
- `%admins ALL=(ALL) NOPASSWD: ALL` : règle sudo. `%admins` = les membres du groupe ;
  `ALL=(ALL)` = sur cette machine, en tant que n'importe qui ; `NOPASSWD: ALL` = toutes les
  commandes, sans mot de passe (les comptes n'en ont pas, on se connecte par clé).
- `mode: "0440"` : lecture seule pour root et son groupe, exigé par sudo.
- `validate: visudo -cf %s` : avant de remplacer le fichier, Ansible le fait vérifier par
  `visudo`. Une faute de syntaxe ici casserait sudo sur toute la machine ; avec cette ligne,
  la tâche échoue et l'ancien fichier reste.

### Tâche 4 : créer (ou supprimer) les comptes

```yaml
- name: Comptes des administrateurs
  ansible.builtin.user:
    name: "{{ item.name }}"
    groups: admins
    append: true
    shell: /bin/bash
    state: "{{ item.state | default('present') }}"
    remove: "{{ item.state | default('present') == 'absent' }}"
  loop: "{{ admins }}"
  loop_control:
    label: "{{ item.name }}"
```

- `loop: "{{ admins }}"` : répète la tâche pour chaque entrée de la variable `admins` (la
  liste de la partie 3). À chaque tour, l'entrée courante s'appelle `item`.
- `{{ … }}` : une expression, remplacée par sa valeur. `{{ item.name }}` devient `sacha`,
  puis `Orfeo`, etc.
- `ansible.builtin.user` : gère les comptes (comme `useradd` / `userdel`).
- `groups: admins` + `append: true` : ajoute le compte au groupe `admins` sans le retirer de
  ses autres groupes.
- `shell: /bin/bash` : son shell de connexion.
- `state: "{{ item.state | default('present') }}"` : si l'entrée a un champ `state`, on le
  prend, sinon `present`. Mettre `state: absent` dans la liste supprime le compte.
- `remove: … == 'absent'` : vaut `true` seulement quand on supprime ; le dossier personnel
  est alors effacé aussi.
- `loop_control: label` : dans le terminal, affiche juste le nom (`ok: [idp] => (item=leo)`)
  au lieu de tout l'objet.

### Tâche 5 : poser les clés SSH

```yaml
- name: Clés SSH (seules celles du dépôt sont acceptées)
  ansible.posix.authorized_key:
    user: "{{ item.name }}"
    key: "{{ lookup('file', inventory_dir ~ '/keys/' ~ item.name ~ '.pub') }}"
    exclusive: true
  when: item.state | default('present') == 'present'
  loop: "{{ admins }}"
  loop_control:
    label: "{{ item.name }}"
```

- `ansible.posix.authorized_key` : gère `~/.ssh/authorized_keys` d'un compte.
- `lookup('file', …)` : lit un fichier **sur rasb** (pas sur la machine cible).
  `inventory_dir` = le dossier de `inventory.ini` (ton clone), `~` colle des morceaux de
  texte. Pour leo, ça lit `keys/leo.pub`.
- `exclusive: true` : `authorized_keys` ne contiendra **que** cette clé. Une clé ajoutée à
  la main sur une machine est retirée au passage suivant.
- `when: … == 'present'` : la tâche est sautée (`skipping`) pour un compte qu'on supprime.

## 3. Les données qu'il lit

Le rôle ne contient aucun nom : il lit la liste dans `group_vars/all/admins.yml`
(`group_vars/all/` = valable pour toutes les machines).

```yaml
admins:
  - name: sacha
  - name: Orfeo
  - name: leo
  - name: kilian
  - name: seeeb
  - name: sacha_port
```

Pour chaque nom, une clé publique dans `keys/<nom>.pub`. Si elle manque, la tâche 5 échoue
pour ce compte.

Pour supprimer quelqu'un, on ne retire pas la ligne : on ajoute `state: absent`. Si on
effaçait la ligne, Ansible ne saurait plus que ce compte existe et le laisserait en place.

## 4. Exemple : ajouter un administrateur

Disons que tu ajoutes `marie`. Tout se fait sur rasb, dans ton clone.

```bash
cd ~/smb111
git checkout main && git pull
git checkout -b access/marie
# 1. déposer sa clé publique dans keys/marie.pub
# 2. ajouter "  - name: marie" dans group_vars/all/admins.yml
ansible-playbook playbooks/admins.yml --check --diff
ansible-playbook playbooks/admins.yml
git add keys/marie.pub group_vars/all/admins.yml
git commit -m "access: ajout de marie"
git push -u origin access/marie
```

Elle teste ensuite : `ssh marie@<machine>` puis `sudo -v`.

Pour retirer quelqu'un, même chemin, avec dans `group_vars/all/admins.yml` :

```yaml
  - name: leo
    state: absent
```

Fusionner la PR ne change rien sur les machines : c'est le lancement du playbook qui
applique. [check.yml](Playbook-check) signale chaque matin un compte présent sur une machine
mais absent de la liste. Voir aussi [Gestion des droits](Gestion-des-droits).
