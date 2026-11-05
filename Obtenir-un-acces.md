# Obtenir un accès administrateur

Les accès sont gérés **par le dépôt**, pas à la main sur les machines. Ajouter sa clé publique
dans `keys/` et son nom dans la liste des administrateurs suffit : Ansible crée le compte,
installe la clé et accorde les droits `sudo` sur toutes les machines du projet.

> Une fusion dans `main` revient à distribuer un accès `root` sur l'ensemble du SI.
> C'est pour cette raison que chaque ajout est relu avant d'être appliqué.

**Tout ce qui suit se fait depuis ton PC**, avant d'avoir le moindre accès aux machines.

## Étape 1 — Être ajouté comme collaborateur GitHub

Le responsable du projet t'ajoute dans *Settings → Collaborators* avec le rôle **Write**.
Sans ce droit, impossible de pousser une branche sur le dépôt.

Cette étape ne donne **aucun accès aux machines** : elle permet seulement de proposer des
modifications.

## Étape 2 — Créer sa clé SSH sur son PC

```bash
ssh-keygen -t ed25519 -C "prenom@laptop"
cat ~/.ssh/id_ed25519.pub        # la partie PUBLIQUE, celle qu'on partage
```

- Choisis une **phrase de passe** : cette clé donnera un accès administrateur.
- `~/.ssh/id_ed25519` (sans `.pub`) est **privé** : il ne sort jamais de ton PC, ne se copie
  nulle part, ne se colle dans aucun chat.
- `~/.ssh/id_ed25519.pub` est **public** : c'est lui que tu partages.

Pour ne pas retaper la phrase de passe à chaque connexion :

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

## Étape 3 — Déclarer cette clé dans GitHub

Sur github.com : *Settings → SSH and GPG keys → New SSH key*, titre `laptop`, et colle la clé
publique affichée à l'étape 2.

Vérifie :

```bash
ssh -T git@github.com        # doit te saluer par ton pseudo GitHub
```

Cette même clé sert donc à deux choses depuis ton PC : pousser sur GitHub, et bientôt te
connecter à `rasb`. C'est normal : une clé, une machine.

## Étape 4 — Proposer son accès

```bash
git clone git@github.com:Stuxxxx/smb111.git
cd smb111
git checkout -b access/prenom

cp ~/.ssh/id_ed25519.pub keys/prenom.pub
```

Puis ajoute-toi dans `group_vars/all/admins.yml` :

```yaml
admins:
  - name: sacha
  - name: prenom        # <- ta ligne
```

Le nom du fichier `keys/<nom>.pub` doit être **identique** au `name` déclaré : c'est ce qui
permet au playbook de les associer. Identifiants en **minuscules**, sans accent ni espace.

```bash
git add keys/prenom.pub group_vars/all/admins.yml
git commit -m "access: ajout de prenom"
git push -u origin access/prenom
```

Ouvre ensuite la Pull Request sur GitHub. Ansible n'est pas nécessaire sur ton PC : tu ne
modifies que des données, pas du code.

## Étape 5 — Relecture et application

Le responsable relit (la PR ne doit contenir que le fichier `.pub` et la ligne ajoutée),
approuve, fusionne, puis applique le playbook depuis la machine d'administration :
`ansible-playbook playbooks/admins.yml`.

**Le déclencheur de l'accès est la fusion suivie de l'exécution du playbook**, jamais
l'ouverture de la Pull Request. Une PR ouverte ne donne rien à personne.

## Étape 6 — Première connexion

```bash
ssh prenom@192.168.1.90
sudo -n true && echo "sudo OK"
```

Ton compte n'a **pas** de mot de passe : la connexion se fait uniquement par clé, et `sudo`
fonctionne sans mot de passe pour le groupe `admins`.

Pour joindre les autres machines (`pve`, `fw`, `idp`…) depuis ton PC, par le VPN et le rebond
par `rasb`, voir [Se connecter aux machines](Se-connecter-aux-machines).

## Étape 7 — La suite : [Premiers pas sur rasb](Premiers-pas-sur-rasb)

Une fois connecté, tu travailles **depuis `rasb`**, pas depuis ton PC : c'est là que se
trouvent l'inventaire, la clé des machines et le mot de passe du vault.

Il te faudra donc une **seconde clé, créée sur `rasb`**, pour pousser sur GitHub depuis cette
machine. Ce n'est pas un doublon : une clé privée ne se déplace jamais d'une machine à
l'autre, donc travailler depuis deux machines veut dire deux clés.

| Clé | Créée sur | Sert à | Sa partie publique va dans |
|---|---|---|---|
| clé d'accès | ton PC | te connecter à `rasb` et pousser depuis ton PC | `keys/prenom.pub` et ton compte GitHub |
| clé de travail | `rasb` | pousser sur GitHub depuis `rasb` | ton compte GitHub |

**→ Suis [Premiers pas sur rasb](Premiers-pas-sur-rasb)**, qui détaille la
création de cette clé, le clonage de ton propre dépôt sur `rasb` et les commandes du quotidien.

## Ajouter une seconde machine personnelle

Une clé **par machine** : ne recopie jamais une clé privée d'un poste à l'autre. Ajoute la
nouvelle clé publique **à la suite** dans ton fichier existant, sans écraser l'ancienne :

```bash
cat ~/.ssh/id_ed25519.pub >> keys/prenom.pub
cat keys/prenom.pub      # doit contenir DEUX lignes
```

Chaque ligne du fichier devient une clé autorisée.

Le modèle de droits complet (retrait d'un admin, révocation d'urgence) est dans [Gestion des droits](Gestion-des-droits).
