# Documentation smb111

Documentation d'exploitation du SI. Pour obtenir un accès et comprendre le fonctionnement du dépôt, voir le [README du dépôt](https://github.com/Stuxxxx/smb111#readme).

| Page | Contenu |
|---|---|
| [Keycloak installation](Keycloak-installation) | installation de la VM `idp` (Keycloak, SSO) |
| [Keycloak utilisation](Keycloak-utilisation) | utilisation de `idp` : accès, console, utilisateurs, dépannage |
| [Reveil PVE](Reveil-PVE) | démarrer les hyperviseurs à distance (Wake-on-LAN) |
| [Cluster Proxmox](Cluster-Proxmox) | cluster Proxmox `pve` + `pve2` (portable) : préparation, création, quorum |
| [Relais mail](Relais-mail) | relais de messagerie sur `fw` : envoi des e-mails des VM |
| [PKI](PKI) | PKI interne : création, émission des certificats, confiance sur les postes |
| [Sauvegarde](Sauvegarde) | sauvegarde et restauration de Keycloak |
| [Notifications](Notifications) | tâches programmées sur `rasb` et notifications des admins par e-mail |
| [Supervision](Supervision) | supervision : VM `sup` (Prometheus, Loki, Grafana), alertes par e-mail, mise en place |
