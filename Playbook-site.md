# Playbook site.yml

`site.yml`, à la racine du dépôt, décrit l'état voulu de **toutes les machines du SI**. Il
ne tourne jamais tout seul : on le lance à la main depuis rasb, en entier ou en partie. Il
est idempotent : le relancer ne change que ce qui s'écarte de la description.

```bash
ansible-playbook site.yml --check --diff          # simuler tout le SI
ansible-playbook site.yml                         # appliquer tout le SI
ansible-playbook site.yml --limit idp             # une seule machine
ansible-playbook site.yml --tags keycloak         # un seul rôle (par son tag)
ansible-playbook site.yml --limit fw --tags mail  # un rôle sur une machine
```

Retour à la liste : [Les playbooks](Playbooks).

## Comment le fichier est construit

`site.yml` ne contient aucune tâche : il est fait de **8 plays**, et chaque play associe un
groupe de machines de `inventory.ini` à une liste de rôles. Ansible exécute les plays dans
l'ordre du fichier, et dans chaque play les rôles dans l'ordre de la liste.

Deux façons d'écrire un rôle dans la liste :

```yaml
  roles:
    - common              # forme courte : le rôle, sans option
    - role: pki           # forme longue : le rôle + des options
      tags: [pki]         # étiquette, pour le lancer seul avec --tags pki
```

Un rôle **sans tag** ne tourne que si on lance `site.yml` sans `--tags`. Avec `--tags pki`,
seuls les rôles marqués `pki` s'exécutent.

## Play 1 : configuration commune à toutes les machines

```yaml
- name: Configuration commune à toutes les machines
  hosts: all
  become: true
  roles:
    - common
    - role: pki
      tags: [pki]
    - role: alloy
      tags: [alloy, supervision]
```

| Ligne | Ce qu'elle veut dire |
|---|---|
| `- name: …` | Début du play, nom affiché dans le terminal. |
| `hosts: all` | Toutes les machines de l'inventaire : rasb, pve, pve2, fw, idp, sup. |
| `become: true` | Passer root sur chaque machine. |
| `- common` | Base de toute machine, sans tag (toujours joué sans `--tags`). |
| `- role: pki` / `tags: [pki]` | Confiance dans la PKI du SI. |
| `- role: alloy` / `tags: [alloy, supervision]` | Agent de supervision. Deux tags : `--tags alloy` ou `--tags supervision` le déclenchent. |

Ce que font les rôles :

- **common** : installe les paquets de base et fail2ban ; durcit SSH
  (`/etc/ssh/sshd_config.d/00-hardening.conf`, vérifié par `sshd -t` avant d'être posé) ;
  configure fail2ban ; installe et règle unattended-upgrades (correctifs de sécurité
  quotidiens, voir [Mises à jour](Mises-a-jour)) ; active les timers `apt-daily` ; génère
  les locales ; coupe LLMNR et mDNS dans systemd-resolved.
- **pki** : vérifie qu'une PKI existe dans `pki/` (sinon : « lancer d'abord
  playbooks/pki-init.yml ») ; copie `pki/racine.crt` dans
  `/usr/local/share/ca-certificates/smb111-racine.crt` et lance `update-ca-certificates`.
  Toute machine fait alors confiance aux certificats émis par le SI (voir [PKI](PKI)).
- **alloy** : ajoute le dépôt APT de Grafana, installe l'agent Alloy, lui donne accès au
  journal, pose sa configuration. Alloy envoie journaux et métriques à sup (voir
  [Supervision](Supervision)).

## Play 2 : machine d'administration

```yaml
- name: Machine d'administration
  hosts: admin
  become: true
  roles:
    - poste_admin
    - role: wireguard
      tags: [wireguard]
    - role: wg_lien
      tags: [wg1]
```

`hosts: admin` = le groupe `[admin]` de l'inventaire, c'est-à-dire rasb seule.

- **poste_admin** : installe un Ansible partagé (pipx, dans `/usr/local/bin`) et ses
  collections ; met en place les notifications par e-mail (msmtp, `smb111-notifier`) ;
  clone la copie automatique du dépôt (`/var/lib/smb111/depot`) ; crée les services et
  timers de **sauvegarde, maintenance, contrôle**, de veille de la supervision et
  d'`ansible-pull`, et les active ou non selon `host_vars/rasb/main.yml` ; partage le mot
  de passe du vault et la clé SSH du projet avec le groupe `admins`. Voir
  [Machine d'administration](Machine-d-administration).
- **wireguard** : tunnel `wg0` vers pve et vers les postes des administrateurs, avec
  routage et règles nftables de relais (voir [Tunnel d'administration](Tunnel-d-administration)).
- **wg_lien** : lien `wg1` entre rasb et fw, par lequel rasb joint le réseau interne (idp).

## Play 3 : hyperviseurs

```yaml
- name: Hyperviseur
  hosts: proxmox
  become: true
  roles:
    - role: pve_firewall
      tags: [pve_firewall]
    - role: wol
      tags: [wol]
```

`hosts: proxmox` = pve et pve2.

- **pve_firewall** : écrit les règles du pare-feu Proxmox (datacenter et nœud : entrée
  bloquée sauf l'ensemble « management »). Elles sont appliquées **sous filet de
  sécurité** : une commande `at` programmée désactive le pare-feu quelques minutes plus
  tard ; si SSH et l'API passent toujours depuis rasb, le filet est annulé. Une erreur ne
  peut donc pas enfermer dehors.
- **wol** : garde le Wake-on-LAN activé sur la carte réseau à chaque démarrage, et installe
  sur rasb la commande `reveil-pve` (voir [Reveil PVE](Reveil-PVE)).

## Play 4 : pare-feu du SI

```yaml
- name: Pare-feu du SI
  hosts: pare_feu
  become: true
  roles:
    - compte_ansible
    - role: fw
      tags: [fw]
    - role: wg_lien
      tags: [fw, wg1]
    - role: relais_mail
      tags: [fw, mail]
```

`hosts: pare_feu` = fw.

- **compte_ansible** : verrouille le mot de passe du compte `ansible` et limite sa clé à
  une connexion venant de rasb (`from="…"` dans `authorized_keys`) ; puis rouvre une
  connexion pour vérifier qu'Ansible entre toujours.
- **fw** : règles nftables (politique « drop ») appliquées sous filet de sécurité comme pour
  Proxmox, puis routage IPv4 et DNS interne (dnsmasq, sans DHCP). L'ordre est voulu : les
  règles sont en place avant que fw route ou serve le DNS.
- **wg_lien** : côté fw du lien `wg1` avec rasb.
- **relais_mail** : Postfix sans boîte aux lettres, qui transmet les e-mails des machines
  au service d'envoi (voir [Relais mail](Relais-mail)).

Le tag `fw` est sur trois rôles : `--tags fw` reconfigure tout fw.

## Play 5 : VM du réseau interne

```yaml
- name: VM du réseau interne
  hosts: interne
  become: true
  roles:
    - compte_ansible
```

`hosts: interne` = idp aujourd'hui (et les futures VM internes). Seul **compte_ansible** :
le reste dépend de la fonction de chaque VM, d'où les plays suivants.

## Play 6 : fournisseur d'identité

```yaml
- name: Fournisseur d'identité (SSO)
  hosts: idp
  become: true
  roles:
    - role: keycloak
      tags: [keycloak]
    - role: keycloak_comptes
      tags: [keycloak, comptes]
```

`hosts: idp` = la machine idp (un nom de machine marche comme un groupe).

- **keycloak** : PostgreSQL et sa base ; compte système `keycloak` ; télécharge et extrait
  Keycloak dans la version `keycloak_version`, avec un lien `/opt/keycloak` vers la version
  active ; certificat TLS émis par la PKI (rôle `certificat`) ; `keycloak.conf` et service
  systemd ; attend que Keycloak soit prêt. Voir [Keycloak installation](Keycloak-installation).
- **keycloak_comptes** : par l'API de Keycloak, crée le compte d'automatisation au premier
  passage, puis le realm, les groupes, les clients OIDC des services et les comptes ;
  enfin relève les membres du groupe des administrateurs pour écrire sur rasb la liste des
  destinataires des e-mails. Voir [Keycloak utilisation](Keycloak-utilisation).

`--tags comptes` ne rejoue que la gestion des comptes, sans toucher à l'installation.

## Play 7 : supervision

```yaml
- name: Supervision (Prometheus, Loki, Alertmanager, Grafana)
  hosts: supervision
  become: true
  roles:
    - compte_ansible
    - role: supervision
      tags: [supervision]
```

`hosts: supervision` = sup.

- **compte_ansible** : comme pour fw.
- **supervision** : horloge recalée au réveil de pve2 (chrony), pare-feu nftables de sup,
  route vers idp par fw, Docker, certificat PKI, puis configuration et lancement des
  conteneurs Prometheus, Alertmanager, Loki, Grafana et nginx. Voir [Supervision](Supervision).

## Play 8 : administrateurs

```yaml
- name: Gestion des administrateurs
  import_playbook: playbooks/admins.yml
```

`import_playbook` insère ici tout le contenu de `playbooks/admins.yml` : les comptes des
humains sont posés sur toutes les machines en fin de passage. Détail : [admins.yml](Playbook-admins).

## Les tags disponibles

| Tag | Ce qu'il rejoue |
|---|---|
| `pki` | Racine de la PKI sur toutes les machines |
| `alloy` | Agent Alloy sur toutes les machines |
| `supervision` | Agent Alloy partout + rôle supervision sur sup |
| `wireguard` | Tunnel wg0 sur rasb |
| `wg1` | Lien wg1, côtés rasb et fw |
| `pve_firewall` | Pare-feu des hyperviseurs |
| `wol` | Wake-on-LAN et `reveil-pve` |
| `fw` | Tout fw : pare-feu, lien wg1, relais mail |
| `mail` | Relais mail sur fw |
| `keycloak` | Installation de Keycloak + comptes |
| `comptes` | Comptes Keycloak seulement |

`common`, `poste_admin`, `compte_ansible` et `admins` n'ont pas de tag dans `site.yml` : ils
ne tournent qu'avec un `site.yml` lancé sans `--tags` (ou `playbooks/admins.yml` pour les
comptes).

## Quand le relancer

- Après chaque fusion qui touche un rôle, `group_vars/` ou `host_vars/` : **fusionner
  n'applique rien**, il faut lancer le playbook.
- Après la création d'une VM par [provision.yml](Playbook-provision) : `--limit <vm>`.
- Après une régénération de la PKI : `--tags pki,keycloak`.

La convergence automatique (`ansible-pull`), si on l'activait sur rasb, jouerait
`playbooks/admins.yml` et pas `site.yml` (`admin_pull_playbook` dans
`host_vars/rasb/main.yml`). Voir [Convergence automatique](Convergence-automatique).
