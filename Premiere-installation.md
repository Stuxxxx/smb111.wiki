# Première installation

L'ordre complet pour reconstruire le SI de zéro. Chaque étape renvoie à sa page détaillée ;
l'ordre compte, car chaque brique s'appuie sur les précédentes.

| # | Étape | Où | Page |
|---|---|---|---|
| 1 | Installer `rasb` et lancer son premier passage d'Ansible | `rasb` | [Machine d'administration](Machine-d-administration) |
| 2 | Installer Proxmox, le tunnel wg0, le compte `ansible`, le jeton d'API, le template | `pve` puis `rasb` | [Hyperviseur Proxmox](Hyperviseur-Proxmox) |
| 3 | Créer la PKI interne | `rasb` | [PKI](PKI) |
| 4 | Créer et configurer `fw`, puis le lien wg1 | `rasb` | ci-dessous |
| 5 | Relais des e-mails sur `fw` | `rasb` | [Relais mail](Relais-mail) |
| 6 | Créer `idp` et installer Keycloak | `rasb` | [Keycloak installation](Keycloak-installation) |
| 7 | Ajouter `pve2` et former le cluster | `pve2` puis `rasb` | [Cluster Proxmox](Cluster-Proxmox) |
| 8 | Créer `sup` et la supervision | `rasb` | [Supervision](Supervision) |
| 9 | Passage complet et contrôle | `rasb` | ci-dessous |

## Avant de commencer

- Le mot de passe du vault (gestionnaire de mots de passe du responsable) : sans lui, rien ne
  se déchiffre. Voir [Secrets et vault](Secrets-et-vault).
- La clé de la racine de la PKI, conservée **hors ligne** par un responsable, si l'on garde la
  PKI existante.
- Un accès hors bande à chaque machine (écran et clavier, ou console Proxmox) : un rôle de
  durcissement mal configuré peut couper l'accès SSH.

## Étape 4 : le pare-feu fw

`fw` est la passerelle, le DNS et le DHCP du réseau des VM (10.10.0.0/24) : elle passe avant
toutes les autres VM.

```bash
ansible-playbook playbooks/provision.yml -e cible=fw
ansible fw -m ping                       # joint sur son interface externe, 192.168.1.70
ansible-playbook site.yml --limit fw     # nftables, dnsmasq, compte ansible, wg1 côté fw
ansible-playbook site.yml --limit rasb --tags wg1
sudo wg show wg1 latest-handshakes       # sur rasb : le lien est monté
```

Les clés privées de wg1 sont dans le vault (`vault_wg_lien_rasb_private`,
`vault_wg_lien_fw_private`) ; leurs parties publiques dans `group_vars/all/wireguard.yml`.
Une fois wg1 monté, `rasb` joint les VM internes (`idp`…) par ce lien.

## Étape 9 : passage complet et contrôle

```bash
ansible-playbook site.yml --check --diff    # rien d'inattendu
ansible-playbook site.yml
ansible-playbook site.yml                   # 2e fois : changed=0 partout
ansible-playbook playbooks/check.yml        # contrôle de conformité de tout le parc
```

Enfin, vérifier que les tâches programmées sont actives sur `rasb` (voir
[Notifications](Notifications)) et qu'une première sauvegarde a été faite (voir
[Sauvegarde](Sauvegarde)). Pour restaurer Keycloak depuis une sauvegarde existante plutôt que
partir d'une base vide : `ansible-playbook playbooks/restauration.yml`.
