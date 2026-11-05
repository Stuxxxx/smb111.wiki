# Playbook sauvegarde.yml

`playbooks/sauvegarde.yml` copie la **base de Keycloak** (comptes, groupes, double
authentification) d'idp vers rasb. Il tourne **chaque nuit à 02:00** par le timer
`sauvegarde.timer` de rasb, et peut se lancer à la main.

```bash
ansible-playbook playbooks/sauvegarde.yml                         # à la main, sans e-mail
ansible-playbook playbooks/sauvegarde.yml -e sauvegarde_notifier=true   # comme le timer
ls -lh /var/backups/smb111/idp/                                   # les sauvegardes sur rasb
```

Retour à la liste : [Les playbooks](Playbooks). Voir aussi [Sauvegarde](Sauvegarde).

## Comment il est lancé la nuit

Le rôle `poste_admin` crée sur rasb :

- `sauvegarde.timer` : `OnCalendar=*-*-* 02:00:00` (`admin_sauvegarde_schedule`), avec
  jusqu'à 5 minutes de décalage aléatoire, et `Persistent=true` (un passage manqué, rasb
  éteinte, est rattrapé au démarrage).
- `sauvegarde.service` : réaligne `/var/lib/smb111/depot` sur `main`, puis lance
  `smb111-avec-pve ansible-playbook playbooks/sauvegarde.yml -e sauvegarde_notifier=true`
  (pve est réveillé s'il dort, puis rendormi). En cas d'échec, `notification-echec@`
  envoie un e-mail.

Il est activé par `admin_sauvegarde_enabled: true` dans `host_vars/rasb/main.yml`.

## L'en-tête et les variables

```yaml
- name: Sauvegarde de Keycloak
  hosts: idp
  become: true
  gather_facts: false

  vars:
    export_dossier_vm: /var/backups/keycloak
    dossier_rasb: "{{ sauvegarde_dir }}/{{ inventory_hostname }}"
```

| Ligne | Ce qu'elle veut dire |
|---|---|
| `hosts: idp` | Les tâches s'exécutent sur idp (sauf celles marquées `delegate_to: localhost`, sur rasb). |
| `become: true` | root sur idp, pour lire la base. |
| `export_dossier_vm` | Où l'export est écrit sur idp. |
| `dossier_rasb` | Où il est rangé sur rasb : `/var/backups/smb111/idp`. `inventory_hostname` = le nom de la machine en cours, ici `idp`. |

Les durées de conservation viennent de `group_vars/all/sauvegarde.yml` :
`sauvegarde_retention_jours: 30`, `sauvegarde_conserver_min: 7`,
`sauvegarde_retention_vm_jours: 3`.

## Étape 1 : export et rapatriement

```yaml
    - name: Export et rapatriement
      ansible.builtin.import_tasks: taches/export-keycloak.yml
```

`import_tasks` insère ici les tâches de `playbooks/taches/export-keycloak.yml`, partagées
avec [restauration.yml](Playbook-restauration) :

1. Crée `/var/backups/keycloak` sur idp, propriété de `postgres`, droits `0700`.
2. `readlink -f /opt/keycloak` donne la version de Keycloak en service.
3. Construit le nom : `keycloak_<date>_<heure>_<version>.dump`, par exemple
   `keycloak_2026-11-05_020112_26.4.0.dump`. La version est dans le nom car une base ne se
   restaure que sous la même version.
4. `pg_dump --format=custom` exporte la base, en tant que `postgres` (`become_user`).
   Keycloak reste en service : `pg_dump` lit un instantané cohérent.
5. `pg_restore --list` relit le fichier : s'il est illisible, la tâche échoue ici.
6. Crée `/var/backups/smb111/idp` sur rasb (`delegate_to: localhost`).
7. `fetch` copie le fichier d'idp vers rasb, puis droits `0640`.

## Étape 2 : ménage sur idp

```yaml
    - name: Anciennes sauvegardes sur la VM
      ansible.builtin.find:
        paths: "{{ export_dossier_vm }}"
        patterns: "keycloak_*.dump"
        age: "{{ sauvegarde_retention_vm_jours }}d"
      register: anciennes_vm

    - name: Retirer les anciennes sauvegardes de la VM
      ansible.builtin.file:
        path: "{{ item.path }}"
        state: absent
      loop: "{{ anciennes_vm.files }}"
```

`find` liste les exports de plus de 3 jours, `file: state: absent` les supprime. On garde
quelques jours sur idp pour restaurer vite.

## Étape 3 : ménage sur rasb

```yaml
      vars:
        limite: "{{ now().timestamp() - (sauvegarde_retention_jours | int) * 86400 }}"
        a_garder: >-
          {{ (sur_rasb.files | sort(attribute='mtime', reverse=true))[:sauvegarde_conserver_min | int]
             | map(attribute='path') | list }}
        expirees: >-
          {{ sur_rasb.files | rejectattr('path', 'in', a_garder)
             | selectattr('mtime', 'lt', limite | float) | list }}
```

- `limite` : maintenant moins 30 jours, en secondes.
- `a_garder` : les 7 plus récentes (tri par date de modification, les 7 premières).
- `expirees` : toutes les autres qui sont plus vieilles que la limite.

Si les sauvegardes s'arrêtent pendant des semaines, les 7 dernières ne sont jamais effacées.

## Étape 4 : destinataires des e-mails

```yaml
    - name: Destinataires des notifications (admins de Keycloak)
      ansible.builtin.import_role:
        name: keycloak_comptes
        tasks_from: destinataires
```

Rejoue seulement `roles/keycloak_comptes/tasks/destinataires.yml` : lit dans Keycloak les
membres actifs du groupe des administrateurs qui ont une adresse, et écrit la liste sur
rasb. Elle a pu changer depuis la console Keycloak. Si Keycloak ne répond pas, l'ancienne
liste reste. Voir [Notifications](Notifications).

## Étape 5 : bilan par e-mail

```yaml
    - name: Envoyer le bilan aux administrateurs
      when: sauvegarde_notifier | default(false) | bool
      delegate_to: localhost
      become: false
      run_once: true
      ignore_errors: true
      block:
        ...
      always:
        ...
```

| Ligne | Ce qu'elle veut dire |
|---|---|
| `when: sauvegarde_notifier …` | Seulement si `-e sauvegarde_notifier=true` (le timer le met, pas toi à la main). |
| `delegate_to: localhost` | Sur rasb, qui envoie les e-mails. |
| `run_once: true` | Une seule fois, même si plusieurs machines étaient visées. |
| `ignore_errors: true` | La sauvegarde est faite : un e-mail qui ne part pas ne doit pas la marquer en échec. |
| `block` / `always` | Le bloc crée un HTML temporaire depuis `templates/sauvegarde-bilan.html.j2` et l'envoie par `smb111-notifier --html … "Sauvegarde réussie : Keycloak"` ; `always` supprime le fichier temporaire dans tous les cas. |

## Si ça échoue

Le play s'arrête à la tâche en erreur, le bilan ne part pas, et `notification-echec@`
envoie un e-mail avec le journal. Le lendemain matin, [check.yml](Playbook-check) signale
aussi toute sauvegarde de plus de 26 h (contrôle `sauvegarde`).

```bash
journalctl -u sauvegarde.service -e      # journal du dernier passage
```
