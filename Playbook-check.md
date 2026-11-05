# Playbook check.yml

`playbooks/check.yml` vérifie que chaque machine est **conforme** (mises à jour, SSH,
fail2ban, comptes, disque, certificats, sauvegardes…) **sans rien modifier** : seul le cache
apt est rafraîchi. Il écrit un rapport sur rasb. Il tourne **chaque jour à 06:00** par le
timer `check.timer`, qui envoie aussi le rapport par e-mail.

```bash
ansible-playbook playbooks/check.yml                              # tout le parc
ansible-playbook playbooks/check.yml --limit rasb                 # une machine
ansible-playbook playbooks/check.yml -e check_notifier=true       # + e-mail, comme le timer
ansible-playbook playbooks/check.yml -e check_echec_si_non_conforme=true   # échoue si un KO
cat /var/log/smb111/dernier.md                                    # le dernier rapport
```

Retour à la liste : [Les playbooks](Playbooks).

## Comment il est lancé chaque matin

- `check.timer` : `OnCalendar=*-*-* 06:00:00` (`admin_check_schedule`), jusqu'à 10 minutes
  de décalage aléatoire, `Persistent=true`.
- `check.service` : réaligne `/var/lib/smb111/depot` sur `main`, puis
  `smb111-avec-pve ansible-playbook playbooks/check.yml -e check_notifier=true`. Si les
  hyperviseurs dorment, le script les réveille et attend que les machines répondent et
  que leur heure soit synchronisée avant de lancer le contrôle.

## L'en-tête et les variables

```yaml
- name: Contrôles de conformité
  hosts: all
  gather_facts: false

  vars:
    check_ordre: [reboot, securite, ssh, fail2ban, comptes, disque, timers, horloge,
                  wireguard, certificats, sauvegarde]
    comptes_autorises: >-
      {{ check_comptes_autorises
         | default(['root'] + (admins | default([])
           | rejectattr('state', 'defined') | map(attribute='name') | list)) }}
    shells_non_interactifs: [/usr/sbin/nologin, /sbin/nologin, /bin/false, …]
```

| Ligne | Ce qu'elle veut dire |
|---|---|
| `hosts: all` | Toutes les machines. |
| `gather_facts: false` | Pas de relevé complet : chaque contrôle va chercher ce dont il a besoin. |
| pas de `become` | Les tâches tournent sans root, sauf celles qui ont `become: true`. |
| `check_ordre` | Les 11 contrôles, dans l'ordre des colonnes du rapport. |
| `comptes_autorises` | `root` + les administrateurs de `group_vars/all/admins.yml` qui n'ont pas `state` (donc pas ceux qu'on supprime). |
| `shells_non_interactifs` | Les shells qui empêchent la connexion : un compte qui en a un n'est pas « interactif ». |

Les seuils se règlent avec des variables (en tête du fichier) : `check_disque_seuil`
(15 %), `check_certificats_jours` (30), `check_sauvegarde_heures` (26),
`check_retention_jours` (30), `check_timers_attendus`, `check_sauvegardes`. Pour rasb, ces
deux dernières sont dans `host_vars/rasb/main.yml`.

## Partie 1 : relever les informations

Chaque tâche lit quelque chose et le garde (`register`). `changed_when: false` : lire ne
change rien. `failed_when: false` : une lecture qui échoue ne doit pas arrêter le contrôle,
elle donnera un KO plus loin.

| Tâche | Ce qu'elle lit |
|---|---|
| Volumes sous le seuil | `df -P` (sans tmpfs, overlay, efivarfs…) filtré par `awk` : les volumes avec moins de 15 % libres |
| Redémarrage en attente ? | `stat /var/run/reboot-required`, puis `slurp` (lecture de fichier) de `reboot-required.pkgs` pour la liste des paquets |
| Rafraîchir le cache apt | `apt update` si le cache a plus d'une heure (`cache_valid_time: 3600`), la seule écriture du playbook |
| Mises à jour disponibles | `apt-get --simulate dist-upgrade` |
| Mises à jour automatiques | contenu de `/etc/apt/apt.conf.d/20auto-upgrades` |
| Configuration de sshd | `sshd -T`, la configuration réellement appliquée |
| État des services | `service_facts`, l'état de tous les services (dont fail2ban) |
| Jail sshd | `fail2ban-client status sshd` |
| Base des comptes | `getent passwd` |
| Timers attendus | `systemctl is-enabled <timer>` pour chacun de `check_timers_attendus` |
| Horloge | `timedatectl show -p NTPSynchronized --value` |
| Racine de la PKI | `stat /usr/local/share/ca-certificates/smb111-racine.crt` |
| Échéance des certificats | pour chaque certificat de `/etc/ssl/smb111` : `openssl x509 -checkend` (30 jours) |
| Tunnel WireGuard | `wg show wg0 latest-handshakes`, seulement si `wg_enabled` |
| Sauvegardes récentes | `find` d'un fichier de plus de 1 Ko et de moins de 26 h, pour chaque `check_sauvegardes` |

## Partie 2 : juger chaque contrôle

```yaml
    - name: Synthèse des contrôles
      ansible.builtin.set_fact:
        check_resultats:
          reboot:
            ok: "{{ not reboot_required.stat.exists }}"
            detail: "{{ pkgs_reboot | join(', ') or 'aucun redémarrage en attente' }}"
          ...
```

Pour chacun des 11 contrôles, `set_fact` calcule `ok` (vrai/faux) et `detail` (le texte du
rapport). Les `vars:` sous la tâche préparent les valeurs intermédiaires (paquets de
sécurité, options SSH, comptes hors liste…).

| Contrôle | OK si… |
|---|---|
| `reboot` | pas de `/var/run/reboot-required` |
| `securite` | aucune ligne `Inst … Security` dans la simulation, et `Unattended-Upgrade "1"` présent |
| `ssh` | `passwordauthentication no`, `kbdinteractiveauthentication no`, `permitrootlogin no` |
| `fail2ban` | service `running` et `enabled`, jail sshd présente |
| `comptes` | aucun compte interactif hors de `comptes_autorises`, aucun UID 0 autre que root |
| `disque` | aucun volume sous le seuil |
| `timers` | tous les timers attendus répondent `enabled` |
| `horloge` | `NTPSynchronized=yes` |
| `wireguard` | tunnel désactivé sur la machine, ou `wg show` réussit |
| `certificats` | racine installée et aucun certificat qui expire dans moins de 30 jours |
| `sauvegarde` | chaque sauvegarde attendue a un fichier récent (ou aucune n'est attendue sur la machine) |

```yaml
    - name: Statut global de l'hôte
      ansible.builtin.set_fact:
        check_resume: "{{ check_ordre | map('extract', check_resultats) | map(attribute='ok') | map('bool') | map('ternary', 'OK', '**KO**') | list }}"
        check_conforme: "{{ false not in statuts }}"
```

`check_resume` = la ligne du tableau (`OK`, `**KO**`, … dans l'ordre de `check_ordre`) ;
`check_conforme` = vrai si aucun contrôle n'est faux.

## Partie 3 : le rapport, une seule fois sur rasb

```yaml
    - name: Rapport de conformité
      run_once: true
      delegate_to: localhost
      become: false
      vars:
        rapports_dir: "{{ check_rapports_dir | default('/var/log/smb111') }}"
        cibles: "{{ query('ansible.builtin.inventory_hostnames', ansible_limit | default('all')) }}"
        conformes: …
        non_conformes: "{{ cibles | difference(conformes) }}"
      block:
```

- `run_once` + `delegate_to: localhost` : exécuté une fois, sur rasb, après que toutes les
  machines ont été contrôlées. Le commentaire du fichier explique pourquoi c'est dans ce
  play et pas dans un play à part : avec `--limit`, un play `localhost` serait filtré.
- `cibles` : les machines visées (tient compte de `--limit`).
- `conformes` / `non_conformes` : réparties selon `check_conforme`. Une machine
  injoignable n'a pas de `check_conforme` : elle tombe dans `non_conformes`.

Dans le bloc, dans l'ordre :

1. **Horodatage** : `2026-11-05_0600`.
2. **Écrire le rapport** `/var/log/smb111/check_<horodatage>.md` : « N/M hôtes conformes »,
   un tableau machine × contrôle, puis pour chaque machine non conforme la liste de ses KO
   avec le détail. Une machine injoignable a « injoignable » dans sa ligne.
3. **`dernier.md`** : lien symbolique vers ce rapport.
4. **Ménage** : supprime les rapports de plus de 30 jours.
5. **Résumé** dans le terminal : « 5/6 hôtes conformes, rapport : … ».
6. **E-mail** (si `check_notifier`, donc avec le timer) : HTML depuis
   `templates/check-rapport.html.j2` + le rapport en texte, sujet « Contrôle : tout est
   conforme (6/6) » ou « Contrôle : à voir sur pve, sup ». `ignore_errors: true` : le
   contrôle est fait même si l'e-mail ne part pas.
7. **Échec volontaire** (si `-e check_echec_si_non_conforme=true` et au moins un KO) : le
   playbook se termine en erreur, utile pour un script qui teste le code retour.

## Lire un rapport

```text
# Contrôle de conformité du 2026-11-05_0600

**5/6** hôtes conformes.

| Hôte | reboot | securite | ssh | … |
|------|--------|--------|--------|
| rasb | **KO** | OK | OK | … |

## rasb

- **reboot** : linux-image-amd64
```

Ici rasb attend un redémarrage après la mise à jour du noyau du dimanche : il se fait à la
main (`sudo reboot`), voir [maintenance.yml](Playbook-maintenance).
