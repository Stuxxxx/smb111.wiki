# Gestion des droits

Qui peut faire quoi, par quel mécanisme, et selon quelle procédure.

> Le dépôt Git est la **seule source de vérité** des accès. Une modification manuelle sur une
> machine est annulée au passage suivant d'Ansible.

- Les clés publiques des administrateurs vivent dans `keys/` ; la liste dans
  `group_vars/all/admins.yml`.
- `playbooks/admins.yml` (rôle `admins`) crée les comptes, installe les clés et accorde `sudo`
  sur **toutes** les machines de l'inventaire.
- Les clés sont posées en `exclusive: true` : toute clé absente du dépôt est supprimée.

Conséquence : **fusionner dans `main` revient à distribuer un accès `root` sur l'ensemble du
SI**. La protection du dépôt n'est pas une formalité, c'est le contrôle d'accès du projet.

## Les deux plans de droits

| Plan | Ce qu'il contrôle | Où il se configure |
|---|---|---|
| **Dépôt** | qui peut proposer, approuver, fusionner | GitHub : rôles, ruleset, CODEOWNERS |
| **Machines** | qui peut se connecter et administrer | Ansible : rôle `admins`, groupe `admins`, `sudoers.d` |

Le second découle du premier : on n'obtient un accès machine qu'en faisant accepter une
modification du dépôt.

## Plan dépôt : GitHub

Le dépôt est **public** : les *rulesets* GitHub ne s'appliquent pas à un dépôt privé d'un compte
gratuit, et aucun secret n'y est en clair. N'importe qui peut lire et cloner ; personne ne peut
écrire sans droit explicite.

| Rôle | Pousser une branche | Approuver | Contourner les règles |
|---|---|---|---|
| Public | non (fork uniquement) | non | non |
| Collaborateur **Write** | oui | oui | non |
| Collaborateur **Admin** / propriétaire (`Stuxxxx`) | oui | oui | **oui** |

> Les membres de l'équipe reçoivent le rôle **Write**, jamais **Admin** : Admin permet de
> contourner le ruleset et de modifier les paramètres du dépôt.

**Ruleset sur `main`** :

| Règle | Motif |
|---|---|
| Require a pull request before merging | aucune écriture directe sur `main` |
| Required approvals : 1 | sans elle, un auteur fusionne sa propre PR sans relecture |
| Require review from Code Owners | rend `CODEOWNERS` contraignant |
| Dismiss stale approvals when new commits are pushed | empêche de faire approuver une PR anodine puis d'y glisser une clé |
| Restrict deletions | `main` ne peut pas être supprimée |
| Bypass list : *Repository admin* | dérogation du responsable |

`.github/CODEOWNERS` contient `* @Stuxxxx` : l'approbation est réservée au responsable.

**La dérogation du responsable** est une possibilité, pas un mode de fonctionnement : elle sert
aux corrections urgentes ou à l'indisponibilité de l'équipe, et chaque usage est justifié dans
un commentaire de la PR. Le compte du responsable devient ainsi un point unique de défaillance :
la double authentification y est obligatoire.

**gitleaks** s'exécute à chaque push et chaque PR sur tout l'historique : un secret détecté
bloque la fusion.

## Plan machines : Ansible

`playbooks/admins.yml` s'exécute sur `hosts: all` et :

1. crée le groupe `admins` ;
2. installe `/etc/sudoers.d/admins` (`%admins ALL=(ALL) NOPASSWD: ALL`), validé par `visudo` ;
3. crée ou supprime les comptes listés dans `group_vars/all/admins.yml` ;
4. installe les clés de `keys/<nom>.pub` en mode `exclusive: true`.

| Choix | Motif | Contrepartie |
|---|---|---|
| `exclusive: true` sur les clés | une clé ajoutée à la main disparaît | un `.pub` vide ou erroné coupe l'accès |
| `sudo` sans mot de passe | les comptes n'ont pas de mot de passe, Ansible doit s'élever seul | la sécurité repose sur les clés SSH et la relecture des PR |
| `hosts: all` | un admin ajouté une fois a accès partout | une erreur se propage partout aussi vite |
| `validate: visudo -cf %s` | une erreur de syntaxe bloquerait `sudo` pour tous | — |

SSH : clé uniquement (`PasswordAuthentication no`, `PermitRootLogin no`, `MaxAuthTries 3`, rôle
`common`) ; fail2ban bannit 1 h après 3 échecs en 10 min.

**Être administrateur implique l'accès aux secrets** : qui peut lancer les playbooks peut lire
ce qu'ils déchiffrent (voir [Secrets et vault](Secrets-et-vault)).

## Procédures

### Ajouter un administrateur

Voir [Obtenir un accès](Obtenir-un-acces). Côté responsable, à la relecture de la PR, vérifier :

- exactement **deux** fichiers modifiés : `keys/<nom>.pub` et `group_vars/all/admins.yml` ;
- le `.pub` contient une ligne par machine de la personne, chacune commençant par `ssh-ed25519` ;
- aucune autre ligne d'`admins.yml` n'a bougé ;
- gitleaks est au vert.

> Si la PR modifie aussi un playbook ou un rôle : refuser et demander une PR séparée.

Puis, après la fusion, depuis `rasb` :

```bash
cd ~/smb111 && git checkout main && git pull
ansible-playbook playbooks/admins.yml --check --diff   # création du compte, rien d'autre
ansible-playbook playbooks/admins.yml
```

Un `changed` sur la clé d'un administrateur existant signale une anomalie : interrompre et
vérifier.

### Retirer un administrateur

Ne pas supprimer la ligne : la marquer, pour garder la trace dans l'historique.

```yaml
  - name: prenom
    state: absent
```

Après fusion et exécution du playbook, le compte et son dossier personnel sont supprimés de
toutes les machines. Le fichier `keys/prenom.pub` peut rester : il n'est plus lu.

### Révocation en urgence

Si une clé est compromise, ne pas attendre le cycle de relecture :

1. marquer le compte `state: absent` et fusionner (dérogation du responsable si nécessaire) ;
2. lancer immédiatement `ansible-playbook playbooks/admins.yml` ;
3. retirer la personne des collaborateurs GitHub, et son pair WireGuard de
   `group_vars/all/wireguard.yml` (puis `ansible-playbook site.yml --limit rasb --tags wireguard`) ;
4. vérifier sur chaque machine que `/home/<nom>` n'existe plus.

Le délai de révocation est donc le temps d'exécution du playbook.

## Traçabilité

L'historique Git est le journal d'audit des accès :

| Question | Où trouver la réponse |
|---|---|
| Qui a demandé un accès, et quand ? | commit d'ajout dans `keys/` |
| Qui l'a validé ? | approbation et fusion de la PR |
| Quel était l'état des accès à une date donnée ? | `git log` sur `group_vars/all/admins.yml` |
| Qui a contourné une règle ? | journaux de sécurité GitHub |

```bash
git log --follow -p group_vars/all/admins.yml    # historique complet des accès
git log --diff-filter=A -- keys/                 # date d'ajout de chaque clé
```

## Limites connues

1. Le compte du responsable est un point unique de défaillance (atténuation : 2FA, dérogations tracées).
2. Les clés publiques exposent la liste des personnes ayant un accès.
3. Accès administrateur = accès aux secrets, sans cloisonnement.
4. `sudo` sans mot de passe : une session SSH détournée donne immédiatement `root`.
5. La clé `/etc/ansible/smb111` n'a pas de phrase de passe, condition des tâches programmées.
