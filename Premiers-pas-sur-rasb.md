# Premiers pas sur rasb

À faire **une seule fois**, une fois ton compte créé (voir [Obtenir un accès](Obtenir-un-acces)).
Tout se passe sur `rasb`, la machine d'administration : c'est elle qui détient l'inventaire,
la clé des machines (`/etc/ansible/smb111`) et le mot de passe du vault.

```bash
ssh <prenom>@192.168.1.90
```

## 1. Une clé pour GitHub, créée sur rasb

Une clé privée ne quitte jamais la machine où elle est née : pour pousser depuis `rasb`, il
faut une clé propre à `rasb`.

```bash
ssh-keygen -t ed25519 -f ~/.ssh/github -N "" -C "<prenom>@rasb"
cat ~/.ssh/github.pub        # à coller dans TON compte GitHub → Settings → SSH and GPG keys

cat >> ~/.ssh/config <<'EOF'
Host github.com
  IdentityFile ~/.ssh/github
  IdentitiesOnly yes
EOF
chmod 600 ~/.ssh/config
ssh -T git@github.com        # doit te saluer par ton pseudo
```

## 2. Ton propre clone

Chacun travaille dans son propre dossier : partager un clone signifierait partager la branche
courante, et les fichiers changeraient sous tes yeux.

```bash
git clone git@github.com:Stuxxxx/smb111.git ~/smb111
cd ~/smb111
```

## 3. Ton identité Git

Sans elle, `git commit` refuse de fonctionner (« Author identity unknown »). Utilise ton
adresse *noreply* GitHub (*Settings → Emails*) pour ne pas publier ton adresse personnelle :

```bash
git config --global user.name "<Prénom>"
git config --global user.email "<identifiant>+<pseudo>@users.noreply.github.com"
```

## 4. Vérifier que tout fonctionne

Rien à installer : Ansible, ses collections et le mot de passe du vault sont déjà sur `rasb`
(posés par le rôle `poste_admin`).

```bash
cd ~/smb111
ansible all -m ping                              # toutes les machines répondent "pong"
ansible-vault view group_vars/all/vault.yml >/dev/null && echo "vault OK"
ansible-playbook site.yml --check --diff --limit rasb   # simulation, ne change rien
```

Si une machine ne répond pas, c'est souvent qu'elle est éteinte (`pve2`, voir
[Reveil PVE](Reveil-PVE)) ou que le tunnel `wg1` vers les VM est coupé
(`sudo wg show wg1 latest-handshakes`).

## Et ensuite

- [Travailler au quotidien](Travailler-au-quotidien) : le cycle branche → simulation → PR.
- [Comprendre le dépôt](Comprendre-le-depot) : si Ansible est nouveau pour toi.
