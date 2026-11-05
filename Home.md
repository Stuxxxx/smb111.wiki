# smb111 — documentation

smb111 est un SI entièrement décrit en code : des playbooks Ansible, lancés depuis la
machine d'administration `rasb`, installent et maintiennent toutes les machines. Le dépôt
[Stuxxxx/smb111](https://github.com/Stuxxxx/smb111) contient le code ; ce wiki explique
comment s'en servir.

Choisis ton point de départ :

| Je suis… | Commence par |
|---|---|
| nouvel administrateur, sans aucun accès | [Obtenir un accès](Obtenir-un-acces), puis [Premiers pas sur rasb](Premiers-pas-sur-rasb) |
| administrateur, je veux comprendre le code | [Comprendre le dépôt](Comprendre-le-depot) |
| administrateur, je modifie quelque chose | [Travailler au quotidien](Travailler-au-quotidien) |
| je reconstruis le SI de zéro | [Première installation](Premiere-installation) |
| je veux comprendre le réseau ou me connecter à une machine | [Réseau](Reseau), puis [Se connecter aux machines](Se-connecter-aux-machines) |
| je cherche une procédure précise | le tableau ci-dessous |

## Démarrer

| Page | Contenu |
|---|---|
| [Obtenir un accès](Obtenir-un-acces) | de zéro à la première connexion sur `rasb` : collaborateur GitHub, clé SSH, PR d'accès |
| [Premiers pas sur rasb](Premiers-pas-sur-rasb) | clé GitHub sur `rasb`, ton propre clone, vérifications |
| [Se connecter aux machines](Se-connecter-aux-machines) | `~/.ssh/config` et rebond par `rasb`, connexion depuis `rasb`, erreurs SSH courantes |
| [Travailler au quotidien](Travailler-au-quotidien) | branches, simulation, application, PR, conflits, nommage |
| [Comprendre le dépôt](Comprendre-le-depot) | Ansible expliqué avec les vrais fichiers du dépôt |

## Installer

| Page | Contenu |
|---|---|
| [Première installation](Premiere-installation) | l'ordre complet pour reconstruire le SI de zéro |
| [Machine d'administration](Machine-d-administration) | installation de `rasb` (Raspberry Pi 5) |
| [Hyperviseur Proxmox](Hyperviseur-Proxmox) | installation de `pve`, template cloud-init, création des VM |
| [Cluster Proxmox](Cluster-Proxmox) | `pve` + `pve2` (portable) : préparation, création, quorum |
| [PKI](PKI) | autorité de certification interne, émission des certificats |
| [Keycloak installation](Keycloak-installation) | VM `idp` (Keycloak, SSO) |
| [Relais mail](Relais-mail) | relais de messagerie sur `fw` |
| [Supervision](Supervision) | VM `sup` : Prometheus, Loki, Alertmanager, Grafana |

## Exploiter

| Page | Contenu |
|---|---|
| [Mises à jour](Mises-a-jour) | correctifs quotidiens, maintenance du dimanche, contrôle quotidien |
| [Notifications](Notifications) | tâches programmées sur `rasb` et e-mails aux admins |
| [Sauvegarde](Sauvegarde) | sauvegarde et restauration de Keycloak |
| [Keycloak utilisation](Keycloak-utilisation) | console, comptes, dépannage |
| [Reveil PVE](Reveil-PVE) | démarrer les hyperviseurs à distance (Wake-on-LAN) |

## Sécurité et droits

| Page | Contenu |
|---|---|
| [Réseau](Reseau) | réseaux, adresses, VPN wg0 et wg1, DNS, pare-feu et matrice des flux |
| [Gestion des droits](Gestion-des-droits) | qui peut faire quoi, ajout, retrait et révocation d'un admin |
| [Secrets et vault](Secrets-et-vault) | le coffre chiffré, sa clé, l'amorçage |
| [Tunnel d'administration](Tunnel-d-administration) | wg0 et wg1 : VPN des admins, bastion, ajout d'un poste |
| [Convergence automatique](Convergence-automatique) | `ansible-pull` : le dépôt réappliqué tout seul |
