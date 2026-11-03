# Tunnel d'administration (wg0 et wg1)

Un seul port est ouvert sur Internet pour l'administration : **51820/UDP**, vers `rasb`. Tout
le reste passe par des tunnels WireGuard.

| Tunnel | Entre | Sert à |
|---|---|---|
| **wg0** (10.99.0.0/24) | `rasb` (serveur, 10.99.0.1) ↔ postes des admins (10.99.0.2 à .50) et `pve` (10.99.0.100) | administrer depuis l'extérieur |
| **wg1** (10.98.0.0/30) | `rasb` (10.98.0.2) ↔ `fw` (10.98.0.1) | seul chemin vers le réseau des VM 10.10.0.0/24 |

`rasb` est le **bastion** : deux pairs de wg0 ne peuvent pas se parler, sauf exception déclarée
dans le dépôt (`wg_relais` et `services_web_admin`).

## Ajouter un poste d'administrateur

Une entrée par **appareil**, pas par personne. Sur le poste, générer la paire de clés
(`wg genkey | tee privatekey | wg pubkey`), puis sur `rasb`, dans ton clone :

```bash
./scripts/wg-add-peer.sh leo-laptop '<clé publique du poste>'
```

Le script attribue la prochaine adresse libre, ajoute le pair dans
`group_vars/all/wireguard.yml` et affiche la configuration à donner au poste. La clé **privée**
du poste n'est jamais manipulée : elle reste sur sa machine. Ensuite : PR, fusion, puis
`ansible-playbook site.yml --limit rasb --tags wireguard`.

## Joindre les machines depuis son poste

SSH n'est **pas** relayé entre pairs : on rebondit par `rasb` avec `ProxyJump`, en utilisant
toujours l'adresse du tunnel.

```
Host rasb
    HostName 10.99.0.1
    User <prenom>

Host pve
    HostName 10.99.0.100
    User <prenom>
    ProxyJump rasb

Host idp
    HostName 10.10.0.5
    User <prenom>
    ProxyJump rasb
```

Les interfaces web, elles, sont relayées explicitement : Proxmox (`https://10.99.0.100:8006`) et
les services de `services_web_admin` (Keycloak…), par `rasb` puis wg1.

## Ajouter un relais

Une entrée de plus dans `wg_relais` (`host_vars/rasb/main.yml`) ou dans `services_web_admin`
(`group_vars/all/reseau.yml`), une PR, puis `ansible-playbook site.yml --limit rasb --tags wireguard`.
Chaque relais est une décision explicite, versionnée et relue.

## Vérifier et diagnostiquer

```bash
# sur rasb
cat /proc/sys/net/ipv4/ip_forward        # 1
sudo wg show                             # handshakes récents sur wg0 et wg1
sudo nft list table ip wgfwd             # règles de relais chargées

# depuis un poste, tunnel monté
curl -k -o /dev/null -w '%{http_code}\n' https://10.99.0.100:8006    # 200
```

`ping` vers `pve` depuis un poste **ne répond pas** : seul le TCP 8006 est relayé, c'est
attendu. Diagnostiquer avec `curl` ou `nc`.

| `sudo tcpdump -ni wg0 'tcp port 8006'` montre… | Cause |
|---|---|
| rien | le poste n'envoie pas dans le tunnel : `AllowedIPs` du client |
| des `[S]` entrants, rien en sortie | `ip_forward = 0`, ou la table `wgfwd` refuse |
| un aller sans retour | `AllowedIPs` de l'hyperviseur trop restreint |

`AllowedIPs` a deux rôles à la fois, source de la plupart des pannes : en sortie, il décide ce
qui part dans le tunnel ; en entrée, il limite les adresses qu'un pair a le droit d'utiliser.
