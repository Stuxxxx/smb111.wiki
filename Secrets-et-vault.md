# Secrets et vault

**Aucun secret ne doit apparaître en clair dans le dépôt**, qui est public. Tout passe par
`ansible-vault`.

Sont des secrets : mots de passe, clés privées, jetons d'API, secrets OIDC, clé de la PKI.
N'en sont **pas** : les clés publiques `.pub`, les adresses IP privées, les noms d'hôte.

Deux choses portent le nom de « vault » et se confondent facilement : le **coffre** (le fichier
chiffré) et sa **clé** (le mot de passe qui l'ouvre).

## Le coffre : lu automatiquement à chaque exécution

`group_vars/all/vault.yml` contient les secrets du projet, **chiffrés en AES256**, et il est
versionné dans le dépôt public : un `git clone` suffit à tout reconstruire, sans qu'aucun secret
ne soit lisible.

Ansible le déchiffre à la volée avec la clé posée sur `rasb` (`/etc/ansible/vault_pass`,
`640 root:admins`, déclarée dans `ansible.cfg`). **Tu n'as rien à faire** : une tâche peut
utiliser `{{ vault_pve_token }}` et ça fonctionne.

```bash
ansible-vault view group_vars/all/vault.yml     # consulter
ansible-vault edit group_vars/all/vault.yml     # modifier
```

Convention : un secret s'appelle `vault_…`, et une variable lisible pointe dessus, par exemple
dans `group_vars/all/mail.yml` :

```yaml
mail_service_mdp: "{{ vault_mail_service_mdp }}"
```

On voit ainsi dans le dépôt qu'un secret existe et où il sert, sans voir sa valeur. La même
technique chiffre `pki/intermediaire.key`, et la CI vérifie que ce fichier reste chiffré.

## La clé du coffre : posée une fois, pas à chaque exécution

Le mot de passe du vault ne peut pas être stocké **dans** le vault : il faudrait déjà l'avoir
pour le lire. C'est le problème classique de l'amorçage des secrets.

Il vit donc dans un fichier en clair, hors du dépôt : `~/vault_bootstrap.yml` (droits `600`,
présent dans `.gitignore`). Il sert uniquement à **poser** `/etc/ansible/vault_pass` sur une
machine d'administration.

```yaml
vault_password: <le mot de passe>
```

```
~/vault_bootstrap.yml          en clair, hors dépôt, sur le compte du responsable
        ↓ passé avec -e
/etc/ansible/vault_pass        posé sur rasb par le rôle poste_admin, 640 root:admins
        ↓ lu via ansible.cfg
group_vars/all/vault.yml       déchiffré à la volée
        ↓
tous les autres secrets du projet
```

| Situation | Commande |
|---|---|
| **Au quotidien** | `ansible-playbook site.yml` |
| Configurer une **nouvelle** machine d'administration | `ansible-playbook site.yml --limit rasb -e @~/vault_bootstrap.yml` |
| **Changer** le mot de passe du vault | `ansible-vault rekey group_vars/all/vault.yml pki/intermediaire.key`, puis la commande ci-dessus |

La tâche qui dépose le mot de passe porte `when: vault_password is defined` : sans le bootstrap,
elle apparaît en `skipping` et le fichier déjà présent reste en place. C'est le comportement
attendu, pas une erreur. Elle porte aussi `no_log: true`, pour que le mot de passe n'apparaisse
ni dans la sortie ni dans `journalctl`.

Le mot de passe est long (`openssl rand -base64 32`) parce que le fichier chiffré est public. Sa
perte rend le vault définitivement illisible : une copie est conservée hors de `rasb`, dans un
gestionnaire de mots de passe. Le fichier de bootstrap, lui, se reconstitue depuis
`/etc/ansible/vault_pass`.

## La clé SSH des machines

`/etc/ansible/smb111` est la clé avec laquelle Ansible se connecte au compte `ansible` de
chaque machine. Sa partie privée est dans le vault (`vault_smb111_private_key`) et le rôle
`poste_admin` la pose sur `rasb`, lisible par le groupe `admins`. Elle n'a pas de phrase de
passe, condition nécessaire aux tâches programmées ; sur les machines, elle n'est acceptée que
depuis `rasb` (option `from=` posée par le rôle `compte_ansible`).

## Si un secret a été poussé par erreur

Préviens immédiatement, **révoque-le** (il est compromis, même après suppression), puis
nettoie l'historique.
