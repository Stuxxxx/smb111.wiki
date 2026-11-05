# Se connecter aux machines

Cette page explique comment ouvrir un terminal sur n'importe quelle machine du SI : depuis ton
PC (avec le fichier `~/.ssh/config` et le rebond par `rasb`), ou depuis `rasb` lui-même. Pour
comprendre *pourquoi* le chemin est celui-là, voir [Réseau](Reseau).

Prérequis : ton compte existe, c'est-à-dire que ta clé est dans `keys/<nom>.pub`, ton nom dans
`group_vars/all/admins.yml`, et que `playbooks/admins.yml` a été appliqué
([Obtenir un accès](Obtenir-un-acces)). Le playbook crée ton compte, avec `sudo`, **sur toutes
les machines** : `rasb`, `pve`, `pve2`, `fw`, `sup`, `idp`…

## Le principe : tout passe par rasb

On ne se connecte **jamais directement** à une machine du SI depuis son PC. On se connecte à
`rasb`, et c'est `rasb` qui ouvre la connexion vers la machine visée : c'est le **rebond**
(`ProxyJump`).

```
ton PC ──(wg0 ou réseau local)──► rasb ──► pve, pve2, fw, sup (réseau local ou wg0)
                                       └──► idp et VM internes (par wg1, à travers fw)
```

- Les pare-feu n'acceptent SSH **que depuis `rasb`** : `fw` et `sup` depuis `192.168.1.90`, les
  hyperviseurs depuis `rasb` ou wg0, les VM internes depuis `10.98.0.2` (wg1). Même avec le VPN
  monté, `rasb` refuse de relayer un SSH direct de ton PC vers une machine.
- Avec `ProxyJump`, **ta clé privée reste sur ton PC** : `rasb` ne fait que transporter une
  connexion chiffrée de bout en bout entre ton PC et la machine visée. Rien à copier sur `rasb`.
- Tu te connectes **avec ton propre compte**, jamais `root` ni `ansible` : chaque action est
  rattachée à un nom dans les journaux.

| Machine | Adresse vue de `rasb` | Comment `rasb` la joint |
|---|---|---|
| `rasb` | `10.99.0.1` (VPN) ou `192.168.1.90` (à la maison) | — |
| `pve` | `10.99.0.100` | wg0 |
| `pve2` | `192.168.1.181` | réseau local |
| `fw` | `192.168.1.70` | réseau local |
| `sup` | `192.168.1.71` | réseau local |
| `idp` | `10.10.0.5` | wg1, à travers `fw` |
| nœuds k3s (à venir) | `10.10.0.11` à `.13`, `.21`, `.22` | wg1, à travers `fw` |

## Depuis ton PC

### 1. Monter le VPN (si tu n'es pas à la maison)

Active le tunnel WireGuard wg0 dans ton client ([Tunnel d'administration](Tunnel-d-administration)
pour obtenir ta configuration). Vérifie : `ping 10.99.0.1`.

Sur le réseau local de la maison, le VPN n'est pas nécessaire pour atteindre `rasb` : utilise
l'entrée `rasb-local` décrite plus bas.

### 2. Écrire le fichier ~/.ssh/config

Le fichier :

| Système | Emplacement |
|---|---|
| Linux, macOS | `~/.ssh/config` (droits `600` : `chmod 600 ~/.ssh/config`) |
| Windows 10/11 (OpenSSH intégré) | `%USERPROFILE%\.ssh\config`, **sans extension** : `notepad "$env:USERPROFILE\.ssh\config."` (le point final empêche le Bloc-notes d'ajouter `.txt`) |

Contenu, en remplaçant `<ton_nom>` par ton identifiant **exact** de `admins.yml` (majuscules
comprises : `Orfeo` n'est pas `orfeo`) et la clé si la tienne n'est pas `id_ed25519` :

```
# ---- smb111 -------------------------------------------------------------
# Réglages communs à toutes les machines du SI
Host rasb rasb-local pve pve2 fw sup idp
    User <ton_nom>
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes
    ForwardAgent no
    ServerAliveInterval 30

# Le bastion, par le VPN wg0
Host rasb
    HostName 10.99.0.1

# Le bastion, depuis le réseau local de la maison (sans VPN)
Host rasb-local
    HostName 192.168.1.90

# Hyperviseurs
Host pve
    HostName 10.99.0.100
    ProxyJump rasb

Host pve2
    HostName 192.168.1.181
    ProxyJump rasb

# Pare-feu et supervision, sur le réseau local
Host fw
    HostName 192.168.1.70
    ProxyJump rasb

Host sup
    HostName 192.168.1.71
    ProxyJump rasb

# VM du réseau interne, derrière fw
Host idp
    HostName 10.10.0.5
    ProxyJump rasb
# -------------------------------------------------------------------------
```

Pourquoi chaque ligne :

| Option | Rôle |
|---|---|
| `Host idp` | le nom court que tu tapes : `ssh idp` |
| `HostName` | l'adresse réelle. Pour une machine en rebond, c'est l'adresse **vue de `rasb`**, pas de ton PC |
| `User` | ton compte nominatif, sinon SSH prend le nom de ta session locale |
| `ProxyJump rasb` | passer par l'entrée `rasb` du même fichier (qui a elle-même son adresse et son compte) |
| `IdentityFile` + `IdentitiesOnly yes` | ne proposer que cette clé : les machines coupent après 3 essais (`MaxAuthTries 3`), et un agent chargé de plusieurs clés suffit à les épuiser |
| `ForwardAgent no` | ne jamais transférer ton agent : root d'une machine pourrait s'en servir pour se connecter ailleurs en ton nom |
| `ServerAliveInterval 30` | garde la session ouverte à travers le VPN et les NAT |

Une nouvelle VM interne ? Ajoute un bloc sur le modèle d'`idp` avec son adresse de `vms.yml`, et
son nom à la ligne `Host rasb rasb-local …` du haut.

### 3. Se connecter

```bash
ssh rasb                 # le bastion
ssh idp                  # rebond automatique par rasb
ssh pve sudo reboot      # une commande directement
sudo -v                  # une fois connecté : sudo sans mot de passe doit passer
```

À la maison, sans VPN : `ssh -J rasb-local idp` (l'option `-J` de la ligne de commande passe
avant le `ProxyJump` du fichier).

La première fois, SSH demande de confirmer l'empreinte de **chaque** machine (celle de `rasb`,
puis celle de la machine visée) : réponds `yes`.

### 4. Copier des fichiers, ouvrir un port

Toutes les commandes qui utilisent SSH lisent le même fichier, le rebond est donc automatique :

```bash
scp idp:/etc/os-release .                         # récupérer un fichier
scp rapport.txt fw:/tmp/                          # en déposer un
rsync -av sup:/var/log/nginx/ ./logs-sup/          # un dossier
```

Pour une interface web que le VPN ne relaie pas (par exemple Proxmox sur `pve2`, puisque seul
`pve` est relayé), un tunnel local suffit :

```bash
ssh -N -L 8007:192.168.1.181:8006 rasb
# puis https://localhost:8007 dans le navigateur (Ctrl+C pour fermer)
```

En pratique, l'interface de `pve` (`https://10.99.0.100:8006`) gère déjà les deux nœuds du
cluster.

## Depuis rasb (le Pi)

Quand tu es connecté sur `rasb`, trois façons d'agir sur une autre machine, par ordre de
préférence.

### 1. Par Ansible, sans ouvrir de session

C'est la façon normale de travailler : Ansible utilise le compte `ansible` et la clé
`/etc/ansible/smb111`, déjà en place, et connaît toutes les adresses par l'inventaire.

```bash
cd ~/smb111
ansible all -m ping                                   # tout le monde répond ?
ansible idp -a 'systemctl is-active keycloak'         # une commande
ansible idp -b -a 'journalctl -u keycloak -n 50 --no-pager'   # -b : avec sudo
ansible fw -b -m shell -a 'nft list ruleset | head -40'       # avec un tube : module shell
```

Une action qui modifie une machine de façon durable se fait par un playbook et une PR, pas par
une commande ponctuelle : sinon le prochain passage d'Ansible l'écrase
([Convergence automatique](Convergence-automatique)).

### 2. Avec ton compte, en SSH

Pour une vraie session interactive depuis `rasb`, il te faut une clé **créée sur `rasb`** (une clé
privée ne voyage jamais d'une machine à l'autre, et l'agent de ton PC n'est pas transféré).
Une seule fois :

```bash
# sur rasb
ssh-keygen -t ed25519 -C "<ton_nom>@rasb"      # avec une phrase de passe
cat ~/.ssh/id_ed25519.pub
```

Ajoute cette ligne **à la suite** de ton fichier `keys/<ton_nom>.pub`, sans écraser l'autre
(voir [Obtenir un accès](Obtenir-un-acces#ajouter-une-seconde-machine-personnelle)), puis PR,
fusion et `ansible-playbook playbooks/admins.yml`.

Ensuite, sur `rasb`, dans `~/.ssh/config` (à côté du bloc `github.com` posé par
[Premiers pas sur rasb](Premiers-pas-sur-rasb)), **sans** `ProxyJump` puisque tu es déjà sur le
bastion :

```
Host pve
    HostName 10.99.0.100
Host pve2
    HostName 192.168.1.181
Host fw
    HostName 192.168.1.70
Host sup
    HostName 192.168.1.71
Host idp
    HostName 10.10.0.5

Host pve pve2 fw sup idp
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes
```

Puis `ssh idp`, `ssh fw`… comme depuis ton PC.

### 3. En dépannage : le compte ansible

Si ton compte ne fonctionne plus sur une machine (clé mal déployée, `admins.yml` en échec), tu
peux entrer avec le compte d'automatisation, dont la clé est lisible par le groupe `admins` :

```bash
# sur rasb uniquement
ssh -i /etc/ansible/smb111 ansible@10.10.0.5
```

Cette clé n'est acceptée **que depuis `rasb`** (option `from=` de `authorized_keys` : `192.168.1.90`,
plus `10.98.0.2` pour les VM internes et `10.99.0.1` pour `pve`). Les journaux ne disent plus qui
s'est connecté : réserve-la au dépannage, répare ton compte, et ne copie jamais cette clé hors
de `rasb`.

## Problèmes fréquents

| Message | Cause probable | Que faire |
|---|---|---|
| `Could not resolve hostname idp` | fichier `config` absent, mal placé, ou nommé `config.txt` (Windows) | vérifier l'emplacement ; `ssh -G idp \| grep hostname` montre ce que SSH a compris |
| `Connection timed out` vers `rasb` | VPN non monté, ou pas à la maison avec `rasb-local` | `ping 10.99.0.1` ; relancer le tunnel |
| `Connection timed out` après `rasb` | machine éteinte (`pve2` en veille la nuit, voir [Reveil PVE](Reveil-PVE)) ou wg1 coupé | `ssh rasb reveil-pve` ; `ssh rasb sudo wg show wg1 latest-handshakes` |
| `Permission denied (publickey)` | compte pas encore créé, mauvais `User`, ou mauvaise clé | `admins.yml` a-t-il tourné ? identifiant exact (casse) ? `ssh -v idp` montre la clé proposée |
| `Too many authentication failures` | l'agent propose trop de clés (limite : 3) | `IdentitiesOnly yes` et `IdentityFile` dans le bloc |
| `REMOTE HOST IDENTIFICATION HAS CHANGED` | la VM a été recréée (`provision.yml`) : nouvelle empreinte | si c'est bien le cas, `ssh-keygen -R 10.10.0.5` (l'adresse de `HostName`), puis reconnecte-toi. Sinon, ne pas passer outre et prévenir les admins |
| plus de réponse après plusieurs erreurs | bannissement fail2ban (3 échecs en 10 min = 1 h) | attendre, ou depuis une autre machine : `sudo fail2ban-client set sshd unbanip <ip>` |

Pour comprendre l'erreur, `ssh -v idp` affiche chaque étape : connexion à `rasb`, puis ouverture
du canal vers `10.10.0.5:22`, puis authentification sur `idp`.

## À ne pas faire

- `ssh -A` (transfert d'agent) : expose ta clé à toute machine où tu te connectes.
- Copier ta clé privée sur `rasb` ou ailleurs : crée une clé par machine.
- Ajouter une clé à la main dans `authorized_keys` : elle disparaît au prochain `admins.yml`, qui
  n'accepte que les clés du dépôt.
- Ouvrir SSH en direct dans un pare-feu « pour aller plus vite » : chaque accès passe par une PR.
