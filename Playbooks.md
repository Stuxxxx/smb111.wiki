# Les playbooks

Le dépôt contient **8 playbooks** : `site.yml` à la racine, qui construit tout le SI, et 7
dans `playbooks/`. Trois tournent seuls la nuit depuis `rasb` ; les autres se lancent à la
main. Chaque playbook a sa page, qui l'explique ligne par ligne.

| Playbook | À quoi il sert | Lancement | Machines |
|---|---|---|---|
| [site.yml](Playbook-site) | Applique toute la configuration du SI | À la main | Toutes, groupe par groupe |
| [admins.yml](Playbook-admins) | Comptes, sudo et clés SSH des administrateurs | À la main, ou via `site.yml` | Toutes |
| [provision.yml](Playbook-provision) | Crée les VM sur Proxmox | À la main | pve (via l'API) |
| [pki-init.yml](Playbook-pki-init) | Crée l'autorité de certification du SI | À la main, une fois | rasb seule |
| [sauvegarde.yml](Playbook-sauvegarde) | Sauvegarde la base Keycloak sur rasb | Timer, chaque nuit à 02:00 | idp |
| [restauration.yml](Playbook-restauration) | Restaure la base Keycloak | À la main, en cas de besoin | idp |
| [maintenance.yml](Playbook-maintenance) | Mises à jour apt, machine par machine | Timer, dimanche à 03:00 | Toutes |
| [check.yml](Playbook-check) | Contrôle de conformité, en lecture seule | Timer, chaque jour à 06:00 | Toutes |

Pour monter le SI de zéro, l'ordre est : `pki-init.yml`, puis `provision.yml`, puis
`site.yml` (voir [Première installation](Premiere-installation)).

## Vocabulaire en 2 minutes

- **Playbook** : un fichier YAML qui dit *sur quelles machines* faire *quel travail*. Il
  contient un ou plusieurs **plays**.
- **Play** : un bloc qui commence par `- name:` et contient `hosts:` (les machines) et soit
  `roles:` (des rôles à appliquer), soit `tasks:` (des tâches écrites directement).
- **Rôle** : un dossier de `roles/` qui regroupe des tâches réutilisables
  (`roles/<nom>/tasks/main.yml`), avec ses modèles et valeurs par défaut.
- **Tâche** : une action, faite par un **module** (`apt`, `user`, `copy`…). Un module décrit
  un *état voulu* : si la machine y est déjà, rien ne change (`ok`), sinon il corrige
  (`changed`).
- **Variable** : une valeur écrite `{{ nom }}`. Elles viennent de `group_vars/` (par groupe
  de machines, `all` = toutes), de `host_vars/` (par machine), des `vars:` du play ou de la
  ligne de commande (`-e nom=valeur`).
- **Inventaire** (`inventory.ini`) : la liste des machines, rangées en groupes (`admin`,
  `proxmox`, `pare_feu`, `interne`, `supervision`).

## Les commandes à connaître

Toutes se lancent **sur `rasb`, dans ton clone** (`cd ~/smb111`) : c'est là qu'Ansible
trouve `ansible.cfg` (inventaire, compte `ansible`, clé SSH, mot de passe du vault). Elles
marchent pour n'importe quel playbook.

| Commande | Ce qu'elle fait |
|---|---|
| `ansible-playbook <playbook>` | Applique pour de vrai. |
| `ansible-playbook <playbook> --check --diff` | **Simulation** : montre ce qui changerait, sans rien toucher. `--diff` affiche le détail des fichiers. À faire avant chaque vrai lancement. |
| `ansible-playbook <playbook> --limit idp` | Seulement sur idp. Plusieurs : `--limit idp,fw`. Un groupe : `--limit proxmox`. |
| `ansible-playbook <playbook> --list-hosts` | Affiche les machines visées, sans rien lancer. |
| `ansible-playbook <playbook> --list-tasks` | Affiche les tâches (et leurs tags), sans rien lancer. |
| `ansible-playbook <playbook> --list-tags` | Affiche les tags disponibles. |
| `ansible-playbook site.yml --tags keycloak` | Ne joue que les rôles qui portent ce tag. |
| `ansible-playbook <playbook> -e nom=valeur` | Donne une valeur à une variable (ex. `-e cible=fw`). |
| `ansible-playbook <playbook> -v` | Plus de détails (`-vvv` pour déboguer une connexion SSH). |
| `ansible all -m ping` | Vérifie qu'Ansible joint chaque machine (`pong`). |

Les options se combinent : `ansible-playbook site.yml --limit idp --tags keycloak --check --diff`.

## Lire le résultat

Chaque lancement se termine par le **PLAY RECAP**, une ligne par machine :

```text
PLAY RECAP *********************************************************
fw    : ok=7  changed=0  unreachable=0  failed=0  skipped=0
idp   : ok=7  changed=1  unreachable=0  failed=0  skipped=0
```

| Compteur | Signification |
|---|---|
| `ok` | Tâches déjà conformes, rien à faire. |
| `changed` | Tâches qui ont modifié quelque chose. |
| `unreachable` | Machine injoignable (éteinte, tunnel coupé). |
| `failed` | Une tâche a échoué : le message rouge plus haut dit laquelle et pourquoi. |
| `skipped` | Tâche sautée par sa condition `when`. |

Un second lancement juste après doit donner `changed=0` partout : c'est le test
d'idempotence.

## Ce qui tourne tout seul

Le rôle `poste_admin` crée trois timers systemd sur rasb, activés dans
`host_vars/rasb/main.yml` :

| Heure | Timer | Playbook |
|---|---|---|
| Chaque nuit, 02:00 | `sauvegarde.timer` | [sauvegarde.yml](Playbook-sauvegarde) |
| Dimanche, 03:00 | `maintenance.timer` | [maintenance.yml](Playbook-maintenance) |
| Chaque jour, 06:00 | `check.timer` | [check.yml](Playbook-check) |

Avant chaque exécution, le service réaligne sa copie privée du dépôt
(`/var/lib/smb111/depot`) sur `main` : seul le code fusionné tourne. La commande passe par
`smb111-avec-pve`, qui réveille pve et pve2 s'ils dorment, lance le playbook, puis les
rendort (voir [Reveil PVE](Reveil-PVE)). En cas d'échec, `notification-echec@` envoie un
e-mail aux administrateurs (voir [Notifications](Notifications)).

```bash
systemctl list-timers                          # prochains passages
journalctl -u maintenance.service -e           # journal du dernier passage
sudo systemctl start check.service             # lancer un passage tout de suite
```
