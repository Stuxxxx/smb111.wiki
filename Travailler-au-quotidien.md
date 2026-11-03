# Travailler au quotidien

Toutes les commandes se lancent **sur `rasb`, dans ton clone** (`~/smb111`). Le cycle est
toujours le même : partir de `main`, créer une branche, simuler, appliquer, proposer une PR.

## La journée type

### 1. Partir de la dernière version

```bash
cd ~/smb111
git checkout main && git pull
```

Toujours, avant de commencer. Sinon tu travailles sur une base périmée et tu créeras un conflit
à la fusion.

### 2. Créer sa branche

```bash
git checkout -b feat/role-k3s-server
```

Une branche = un sujet. Ton invite affiche la branche courante : vérifie que ce n'est pas
`(main)` avant de modifier quoi que ce soit.

### 3. Travailler

Exemple avec un nouveau rôle :

```bash
mkdir -p roles/k3s_server/{tasks,defaults,templates,handlers}
vim roles/k3s_server/tasks/main.yml
```

Puis déclare-le dans `site.yml`, dans le play qui correspond à son groupe de machines
(voir [Comprendre le dépôt](Comprendre-le-depot)).

Pour éditer confortablement : VS Code sur ton poste, avec l'extension **Remote - SSH**,
connecté à `rasb`. Les fichiers et le terminal restent sur la machine d'administration.

### 4. Simuler

```bash
ansible-playbook site.yml --check --diff
```

Ansible montre ce qu'il **ferait**, sans rien changer. Un `changed` inattendu sur une clé ou un
fichier existant signale une erreur.

### 5. Appliquer et vérifier

```bash
ansible-playbook site.yml
ansible-playbook site.yml        # 2e fois : doit afficher changed=0
```

Le second passage est le test d'idempotence. S'il reste des `changed`, le code décrit des
actions au lieu d'un état : le plus souvent une tâche `command` ou `shell` sans condition.

> **Avant d'appliquer, préviens l'équipe.** `rasb` est partagée : si quelqu'un d'autre
> applique sa branche au même moment, vous vous écrasez mutuellement. En cas de doute, reste
> au `--check`.

Cibler une partie du parc :

```bash
ansible-playbook site.yml --limit idp          # une machine
ansible-playbook site.yml --tags keycloak      # un rôle
```

### 6. Commiter et proposer

```bash
git add -A
git status                       # relis ce que tu t'apprêtes à envoyer
git commit -m "feat: rôle k3s_server"
git push -u origin feat/role-k3s-server
```

Ouvre ensuite la Pull Request sur GitHub, via la bannière qui apparaît sur le dépôt.

### 7. Après la fusion

```bash
git checkout main && git pull
git branch -d feat/role-k3s-server
```

**Fusionner n'est pas appliquer** : une PR fusionnée ne change rien sur les machines tant que
personne n'a lancé le playbook. Seules les tâches programmées (maintenance, contrôle,
sauvegarde) repartent toutes seules de `main` (voir [Notifications](Notifications)).

## Nommage

| Type | Branche | Commit |
|---|---|---|
| Nouvelle fonctionnalité | `feat/nom` | `feat: ajoute le rôle k3s_server` |
| Correction | `fix/nom` | `fix: corrige le chemin du kubeconfig` |
| Accès | `access/prenom` | `access: ajout de prenom` |
| Documentation du dépôt | `docs/nom` | `docs: met à jour le README` |

Un commit = un changement cohérent. Message à l'impératif, en français, sans point final.
Un changement d'accès fait l'objet d'une **PR séparée** : il doit rester lisible d'un coup d'œil.

La documentation, elle, se modifie directement dans ce wiki (bouton *Edit* de chaque page).

## Ce que la CI vérifie

À chaque push et chaque Pull Request, GitHub Actions exécute **gitleaks**, qui analyse tout
l'historique à la recherche de clés privées, mots de passe et jetons, et vérifie que les clés
de la PKI sont chiffrées. Un échec bloque la fusion. Le résultat est visible dans l'onglet
**Actions** et dans la Pull Request.

## Récupérer le travail des autres

Quand une PR d'un coéquipier est fusionnée pendant que tu travailles :

```bash
git checkout main && git pull        # tu récupères son travail
git checkout feat/mon-sujet
git rebase main                      # tu remets ton travail par-dessus la nouvelle base
```

En cas de conflit, Git indique les fichiers concernés. Ouvre-les, choisis quoi garder (les
marqueurs `<<<<<<<`, `=======`, `>>>>>>>` délimitent les deux versions), puis :

```bash
git add <fichier-résolu>
git rebase --continue
```

Pour abandonner et revenir à l'état d'avant : `git rebase --abort`.

Le meilleur moyen d'éviter les conflits reste de fusionner les PR au fil de l'eau, et de ne pas
modifier à plusieurs les mêmes fichiers partagés (`group_vars/all/admins.yml`, `site.yml`).

## Changer de sujet en cours de route

```bash
git stash                            # met de côté
git checkout main && git pull
git checkout -b fix/urgent
# ... travail urgent ...
git checkout feat/mon-sujet
git stash pop                        # récupère ce que tu avais mis de côté
```

## Se sortir d'un mauvais pas

```bash
git status                           # toujours commencer par là
git diff                             # ce que tu as modifié, non encore ajouté
git log --oneline -5                 # les derniers commits

git restore <fichier>                # annuler les modifications d'un fichier
git restore --staged <fichier>       # retirer un fichier de la zone de préparation
git reset --soft HEAD~1              # annuler le dernier commit, garder les modifications
```

Tant que tu n'as pas poussé, tout se rattrape localement. Une fois poussé sur ta branche, ce
n'est pas grave non plus : la branche est à toi, tu peux la corriger et repousser.

## Points de vigilance

| Situation | À faire |
|---|---|
| Tu es sur `main` | `git checkout -b <branche>` avant toute modification |
| Le fichier ne correspond plus à ce que tu attends | vérifier que ta modification est bien dans `main` |
| Tu ajoutes un secret | jamais en clair : `ansible-vault edit group_vars/all/vault.yml` ([Secrets et vault](Secrets-et-vault)) |
| Tu modifies les accès | PR séparée, jamais mélangée à un changement de rôle |
| Tu vas appliquer un playbook | prévenir l'équipe : la machine est partagée |
| Un `changed` persiste au 2e passage | bug d'idempotence, à corriger avant la PR |
| Il te manque un outil (`dig`, etc.) | l'ajouter à `common_packages` plutôt que `apt install` à la main |
