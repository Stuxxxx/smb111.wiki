# Le réseau du SI

Cette page explique **comment les machines du SI sont reliées** : les réseaux, les adresses, les
deux tunnels WireGuard, le DNS, les pare-feu et le chemin que suit chaque flux. Pour s'y
connecter concrètement en SSH, voir [Se connecter aux machines](Se-connecter-aux-machines).

Toutes les adresses viennent du dépôt : `group_vars/all/reseau.yml` (plan d'adressage),
`group_vars/all/vms.yml` (les VM), `group_vars/all/wireguard.yml` (les pairs du VPN) et
`inventory.ini`. Si une adresse change, c'est là qu'on la change, pas sur les machines.

## En une image

```
                                Internet
                                   │
                         box 192.168.1.254  (seul port ouvert : 51820/UDP → rasb)
                                   │
   ════════════════════ réseau local 192.168.1.0/24 (vmbr0) ════════════════════
      │                │                 │                    │              │
   rasb .90         pve .180          pve2 .181            fw .70         sup .71
   bastion          hyperviseur       hyperviseur          (eth1)         supervision
   wg0 10.99.0.1    wg0 10.99.0.100   portable               │            (VM sur pve2)
   wg1 10.98.0.2         │                                    │
      │  ╲               │                                    │
      │   ╲══ wg1 (10.98.0.0/30, UDP 51821) ══════════════════╡ wg1 10.98.0.1
      │                  │                                    │
      │            vmbr1 (pont sans carte)                 fw 10.10.0.1 (eth0)
      │                  └──────────── réseau interne 10.10.0.0/24 ─────────────
      │                                   │          │           │
      │                                idp .5    cp1-3 .11-13  w1-2 .21-22
      │
   wg0 (10.99.0.0/24, UDP 51820) ── postes des admins 10.99.0.2 à .50
```

Trois idées à retenir :

1. **Les VM vivent dans un réseau à part**, `10.10.0.0/24`, que seul `fw` relie au reste du
   monde. L'hyperviseur lui-même n'y a pas d'adresse.
2. **`rasb` est le bastion** : c'est par lui que passent toutes les administrations, depuis
   l'extérieur (VPN `wg0`) comme vers les VM (lien `wg1`).
3. **Tout est interdit par défaut** : chaque flux autorisé est une ligne du dépôt, relue en PR.

Il n'y a **pas de VLAN** : la séparation se fait par des ponts Proxmox distincts (`vmbr0` et
`vmbr1`) et par des tunnels WireGuard, ce qui ne demande aucun matériel réseau particulier.

## Les quatre réseaux

| Réseau | Plage | Qui s'y trouve | Rôle |
|---|---|---|---|
| **Réseau local** (box) | `192.168.1.0/24`, passerelle `192.168.1.254` | box, `rasb`, `pve`, `pve2`, patte externe de `fw`, `sup` | réseau « physique » de la maison ; sortie vers Internet |
| **Réseau interne** | `10.10.0.0/24`, passerelle `10.10.0.1` (`fw`) | VM du SI : `idp`, nœuds k3s… | réseau des services, isolé derrière `fw` |
| **wg0** (VPN des admins) | `10.99.0.0/24` | `rasb` (`.1`, serveur), postes (`.2` à `.50`), `pve` (`.100`) | administrer depuis n'importe où |
| **wg1** (lien d'administration) | `10.98.0.0/30` | `fw` (`.1`), `rasb` (`.2`) | seul chemin d'administration vers le réseau interne |

## Plan d'adressage

| Machine | Rôle | Réseau local | Autres adresses | Joint par Ansible via |
|---|---|---|---|---|
| box | accès Internet, DHCP du réseau local | `192.168.1.254` | — | — |
| `rasb` | machine d'administration (Raspberry Pi 5) | `192.168.1.90` | wg0 `10.99.0.1`, wg1 `10.98.0.2` | lui-même (`connection=local`) |
| `pve` | hyperviseur, porte les VM | `192.168.1.180` | wg0 `10.99.0.100` | `10.99.0.100` (wg0) |
| `pve2` | hyperviseur portable, 2e nœud du cluster | `192.168.1.181` | — | `192.168.1.181` |
| `fw` (VM 110) | pare-feu, passerelle, DNS, relais mail | `192.168.1.70` (eth1) | interne `10.10.0.1` (eth0), wg1 `10.98.0.1` | `192.168.1.70` |
| `sup` (VM 150, sur `pve2`) | supervision | `192.168.1.71` | — | `192.168.1.71` |
| `idp` (VM 120) | Keycloak (SSO) | — | `10.10.0.5` | `10.10.0.5` (par wg1) |
| `cp1`…`cp3` (VM 131-133) | nœuds de contrôle k3s (prévus) | — | `10.10.0.11` à `.13` | à venir |
| `w1`, `w2` (VM 141-142) | nœuds de travail k3s (prévus) | — | `10.10.0.21`, `.22` | à venir |

Les adresses sont **fixes** : celles des VM sont données par cloud-init à la création
(`provision.yml`), celle de `rasb` par une réservation DHCP sur la box. Il n'y a **pas de DHCP**
dans le réseau interne.

## Côté hyperviseur : les deux ponts

Chaque VM est branchée sur un pont Proxmox, l'équivalent d'un switch virtuel :

| Pont | Relié à | Qui y est branché |
|---|---|---|
| `vmbr0` | la carte réseau physique, donc la box | l'hyperviseur lui-même, la patte externe de `fw`, `sup` |
| `vmbr1` | **rien** (`bridge-ports none`, pas d'adresse) | les VM internes et la patte interne de `fw` |

Comme `vmbr1` n'a ni carte ni adresse, **`pve` ne peut pas parler au réseau des VM** : seul `fw`,
branché sur les deux ponts, fait le lien. C'est la règle qui rend l'isolement réel
([Hyperviseur Proxmox](Hyperviseur-Proxmox)).

Le `vmbr1` de `pve2` n'est relié ni à rien ni à celui de `pve` : une VM interne déplacée sur
`pve2` perdrait `fw`. C'est pourquoi `sup`, sur `pve2`, est sur le réseau local
([Cluster Proxmox](Cluster-Proxmox), [Supervision](Supervision)).

## fw : le pare-feu et la passerelle

`fw` est une VM Debian à deux cartes (rôle `fw`, `roles/fw/templates/nftables.conf.j2`) :

- `eth0` dans `vmbr1` : `10.10.0.1`, passerelle et DNS des VM internes ;
- `eth1` dans `vmbr0` : `192.168.1.70`, sa face vers la box.

Il fait trois choses :

| Fonction | Comment |
|---|---|
| **Filtrage** | nftables, politique `drop` en entrée et en transit : seuls les flux listés plus bas passent |
| **Sortie Internet des VM** | NAT (`masquerade`) : vues d'Internet et du réseau local, les VM ont l'adresse `192.168.1.70` |
| **DNS interne** | dnsmasq, sans DHCP (voir plus bas) |

Plus le **relais de messagerie** : les VM envoient leurs e-mails à `fw` sur le port 25, qui les
transmet à Gmail ([Relais mail](Relais-mail)).

Une règle forte : **les VM ne joignent jamais le réseau local** (`192.168.1.0/24` est interdit en
sortie), seulement Internet. Si une VM est compromise, elle ne voit ni `rasb`, ni les
hyperviseurs, ni la box. Seule exception : l'envoi des métriques et journaux vers `sup`.

Chaque changement de règles est appliqué **sous filet de sécurité** : un `at` restaure les
anciennes règles au bout de 10 minutes si Ansible ne parvient plus à se reconnecter.

## Le VPN : deux tunnels WireGuard

WireGuard est un VPN simple : chaque extrémité a une paire de clés, connaît la clé publique de
l'autre, et une liste **`AllowedIPs`** qui dit à la fois quelles adresses on envoie dans le
tunnel (en sortie) et quelles adresses source on accepte de ce pair (en entrée).

### wg0 : le VPN des administrateurs

| | |
|---|---|
| Serveur | `rasb`, `10.99.0.1/24`, écoute en **51820/UDP** (rôle `wireguard`) |
| Entrée depuis Internet | la box redirige `51820/UDP` vers `rasb` : **c'est le seul port ouvert** |
| Clients | un par appareil : postes des admins (`10.99.0.2` à `.50`), `pve` (`10.99.0.100`) |
| Déclarés dans | `group_vars/all/wireguard.yml` (`wg_peers_declares`) |

Côté poste, la configuration générée par `scripts/wg-add-peer.sh` contient :

```
[Interface]
Address = 10.99.0.X/32
DNS = 10.10.0.1                                     # le DNS du SI (fw), joint par rasb puis wg1

[Peer]
PublicKey = <clé publique de rasb>
Endpoint = <ip-publique>:51820
AllowedIPs = 10.99.0.0/24, 192.168.1.0/24, 10.10.0.0/24
PersistentKeepalive = 25
```

Le poste envoie donc dans le tunnel tout ce qui va vers wg0, le réseau local et le réseau
interne ; **le reste (Internet) ne passe pas par le VPN**.

Ce que `rasb` laisse passer pour un poste (table nftables `wgfwd`,
`roles/wireguard/templates/wg-forward.conf.j2`) :

| Destination demandée par un poste | Résultat |
|---|---|
| `rasb` lui-même (`10.99.0.1`) | accepté : SSH, c'est le point d'entrée |
| `pve` en wg0 (`10.99.0.100`) | **port 8006 seulement** (interface web Proxmox, `wg_relais`) |
| un autre poste de wg0 | refusé : les pairs ne se voient pas entre eux |
| `pve`, `pve2`, `fw` sur le réseau local | **refusé** (`wg_lan_interdits`) : on ne les administre qu'en rebond SSH |
| le reste du réseau local (`sup`, la box…) | accepté, avec NAT : la machine voit l'adresse de `rasb`, `192.168.1.90` |
| le réseau interne (par wg1) | **interfaces web de `services_web_admin`** (Keycloak `10.10.0.5:443`) et DNS de `fw` seulement |

Tout le reste est rejeté. **SSH n'est relayé vers aucune machine** : pour l'administration, on
passe toujours par une session sur `rasb` (`ProxyJump`), ce qui laisse une trace nominative
sur le bastion. Voir [Se connecter aux machines](Se-connecter-aux-machines).

L'ajout d'un poste et le diagnostic du tunnel sont détaillés dans
[Tunnel d'administration](Tunnel-d-administration).

### wg1 : le lien d'administration rasb ↔ fw

| | |
|---|---|
| Extrémités | `fw` `10.98.0.1/30` (écoute en **51821/UDP**), `rasb` `10.98.0.2/30` (se connecte) |
| Passe par | le réseau local : `rasb` → `192.168.1.70:51821` (rôle `wg_lien`) |
| `AllowedIPs` côté `rasb` | `10.98.0.1/32, 10.10.0.0/24` : la route vers le réseau interne passe par wg1 |
| `AllowedIPs` côté `fw` | `10.98.0.2/32, 10.99.0.0/24` : `rasb`, et les postes wg0 qu'il relaie |
| Clés privées | dans le vault (`vault_wg_lien_rasb_private`, `vault_wg_lien_fw_private`) |

Pourquoi un tunnel alors que `rasb` et `fw` sont sur le même réseau local ? Parce que `fw`
**interdit** au réseau local d'entrer dans le réseau interne. Le seul trafic accepté vers les
VM est celui qui arrive par wg1, donc authentifié par la clé de `rasb`. Un appareil branché sur
la box, même avec l'adresse de `rasb`, ne peut pas atteindre `idp`.

Il n'y a **pas de NAT** sur wg1 : les VM voient l'adresse réelle de l'émetteur (`10.98.0.2` pour
`rasb`, `10.99.0.X` pour un poste), ce qui garde des journaux lisibles.

## Le DNS

`fw` fait tourner dnsmasq (`roles/fw/templates/dnsmasq.conf.j2`), en **DNS seul**, sans DHCP :

| Question | Réponse |
|---|---|
| `<vm>.smb111.lan` (`idp`, `sup`, `fw`…) | l'adresse de `vms.yml` : un enregistrement par VM, généré automatiquement |
| `mabbox.bytel.fr` (interface de la box) | transmise à la box (`fw_dns_transferts`) |
| tout le reste | transmis à `1.1.1.1` et `9.9.9.9` |

Qui l'utilise :

- les **VM internes** (`10.10.0.1`, donné par cloud-init) ;
- les **postes wg0** (`DNS = 10.10.0.1` dans leur configuration) : c'est ce qui fait marcher
  `https://idp.smb111.lan` et `https://sup.smb111.lan` dans le navigateur.

`rasb` peut l'interroger par wg1 (`dig idp.smb111.lan @10.10.0.1`), mais Ansible n'en a pas
besoin : l'inventaire donne des adresses, pas des noms.

`fw` et `sup` utilisent `1.1.1.1` (ils sont sur le réseau local). `sup` connaît son propre nom par
`/etc/hosts`.

## Les autres pare-feu

`fw` n'est pas seul : chaque machine filtre aussi ce qui la concerne.

| Machine | Pare-feu | Ce qu'il accepte (en plus des réponses) |
|---|---|---|
| `rasb` | table `wgfwd` (relais wg0) | voir le tableau de wg0 ci-dessus |
| `pve`, `pve2` | pare-feu intégré de Proxmox (rôle `pve_firewall`), politique `DROP` | SSH, 8006, consoles : depuis l'ensemble `management` = `rasb` (`192.168.1.90`), wg0 (`10.99.0.0/24`), les deux nœuds entre eux ; corosync entre nœuds |
| `sup` | nftables, table `smb111` | SSH, Grafana (443), alertes (9093) depuis `rasb` ; métriques (9090) et journaux (3100) depuis `rasb`, `pve`, `pve2`, `fw` |
| toutes | fail2ban sur SSH | 3 essais ratés en 10 min = 1 h de bannissement ; les adresses de `rasb` sont en liste blanche partout (plus wg0 sur les hyperviseurs, tout le réseau local sur `rasb`) |
| toutes | SSH durci (rôle `common`) | clé uniquement, pas de `root` (sauf entre nœuds Proxmox), 3 essais par connexion |

## Matrice des flux

Tous les flux autorisés du SI. Ce qui n'est pas dans ce tableau est bloqué.

| Source | Destination | Port | Chemin | Objet |
|---|---|---|---|---|
| Internet (postes) | `rasb` | 51820/udp | box → `rasb` | tunnel wg0 |
| poste wg0 | `rasb` `10.99.0.1` | 22/tcp | wg0 | SSH, point d'entrée de toute administration |
| poste wg0 | `pve` `10.99.0.100` | 8006/tcp | wg0 → `rasb` → wg0 | interface web Proxmox |
| poste wg0 | `idp` `10.10.0.5` | 443/tcp | wg0 → `rasb` → wg1 → `fw` | console Keycloak |
| poste wg0 | `fw` `10.10.0.1` | 53 | wg0 → `rasb` → wg1 | DNS du SI |
| poste wg0 | `sup` `192.168.1.71` | 443/tcp | wg0 → `rasb` (NAT) | Grafana |
| `rasb` | `pve` | 22, 8006/tcp | wg0 (`10.99.0.100`) | Ansible, API Proxmox (`provision.yml`) |
| `rasb` | `pve2` | 22, 8006/tcp | réseau local | Ansible, API Proxmox |
| `rasb` | `fw` | 22/tcp, 51821/udp | réseau local | Ansible, établissement de wg1 |
| `rasb` | VM internes | 22, 6443/tcp, ping | wg1 → `fw` | Ansible, API Kubernetes |
| `rasb` | `sup` | 22, 443, 9093/tcp | réseau local | Ansible, Grafana, contrôle de veille |
| `rasb` | `pve`, `pve2` | Wake-on-LAN | réseau local (diffusion) | réveil des hyperviseurs ([Reveil PVE](Reveil-PVE)) |
| `pve` ↔ `pve2` | | 22, 8006, corosync | réseau local | cluster Proxmox |
| VM internes | `fw` | 53, 25/tcp | réseau interne | DNS, relais mail |
| VM internes | Internet | tout | `fw` (NAT) | paquets, images |
| VM internes | `sup` | 9090, 3100/tcp | `fw` (NAT) | métriques et journaux |
| `rasb`, `pve`, `pve2`, `fw` | `sup` | 9090, 3100/tcp | réseau local | métriques et journaux |
| `sup` | `idp` | 443/tcp | réseau local → `fw` (sans NAT) | connexion à Grafana par Keycloak |
| `fw`, `sup`, `rasb` | `smtp.gmail.com` | 587/tcp | box | envoi des e-mails |

## Suivre un paquet : trois exemples

**Ouvrir la console Keycloak depuis chez soi** (`https://idp.smb111.lan`) :

1. Le navigateur demande `idp.smb111.lan` au DNS `10.10.0.1` : la requête part dans wg0
   (`AllowedIPs` contient `10.10.0.0/24`), `rasb` la relaie dans wg1, `fw` répond `10.10.0.5`.
2. La connexion vers `10.10.0.5:443` suit le même chemin : poste → wg0 → `rasb` (autorisé par
   `services_web_admin`) → wg1 → `fw` (autorisé : source `10.99.0.0/24`, port 443) → `idp`.
3. `idp` répond à `10.99.0.X` : sa passerelle est `fw`, qui renvoie dans wg1 (`AllowedIPs` de
   `fw` contient `10.99.0.0/24`), puis `rasb` dans wg0.

**`ssh idp` depuis un poste** : le poste ouvre une session SSH vers `rasb` (`10.99.0.1`), et c'est
`rasb` qui ouvre la connexion vers `10.10.0.5:22`, par wg1, avec l'adresse `10.98.0.2`. La
connexion directe poste → `idp:22` serait refusée par `rasb`. Détails dans
[Se connecter aux machines](Se-connecter-aux-machines).

**`idp` installe une mise à jour** : `idp` → `fw` (passerelle) → NAT sur `192.168.1.70` → box →
`deb.debian.org`. S'il tentait de joindre `192.168.1.90`, `fw` jetterait le paquet.

## Vérifier et diagnostiquer

```bash
# sur rasb
sudo wg show                                 # wg0 et wg1 : handshakes récents ?
ip route get 10.10.0.5                       # doit sortir par wg1
sudo nft list table ip wgfwd                 # relais des postes
dig +short idp.smb111.lan @10.10.0.1         # DNS du SI, par wg1

# sur fw (ssh fw)
sudo nft list ruleset                        # règles chargées
sudo journalctl -k -g 'fw-.*-rejet' -n 20    # derniers paquets rejetés, avec source et port
sudo systemctl status dnsmasq

# depuis un poste, VPN monté
ping 10.99.0.1                               # rasb répond
nslookup idp.smb111.lan                      # 10.10.0.5
curl -k -o /dev/null -w '%{http_code}\n' https://10.99.0.100:8006    # 200
```

| Symptôme | Piste |
|---|---|
| plus rien ne répond depuis l'extérieur | redirection 51820/UDP sur la box, IP publique changée (`Endpoint`), `rasb` éteint |
| `rasb` répond, mais pas les VM internes | wg1 coupé (`sudo wg show wg1 latest-handshakes`), `fw` ou `pve` éteint |
| `idp.smb111.lan` introuvable depuis un poste | `DNS = 10.10.0.1` absent de la configuration du poste, ou ligne dans le fichier `hosts` |
| `ping pve` ne répond pas depuis un poste | normal : seul le port 8006 est relayé |
| une VM n'accède pas à Internet | `fw` : `ip_forward`, règles, ou passerelle de la VM |
| chez soi sur un réseau en `192.168.1.0/24` | conflit avec `AllowedIPs` du VPN : le réseau local de la maison et celui du SI ont la même plage |

Pour les règles de wg0 elles-mêmes (le rôle double d'`AllowedIPs`, `tcpdump`), voir
[Tunnel d'administration](Tunnel-d-administration#vérifier-et-diagnostiquer).
