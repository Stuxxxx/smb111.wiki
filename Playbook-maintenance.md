# Playbook maintenance.yml

`playbooks/maintenance.yml` met à jour **tous les paquets de toutes les machines**
(`apt dist-upgrade`), **une machine à la fois**, redémarre les VM qui le demandent, puis
envoie un bilan par e-mail. Il tourne **chaque dimanche à 03:00** par le timer
`maintenance.timer` de rasb, et peut se lancer à la main.

```bash
ansible-playbook playbooks/maintenance.yml --check            # voir ce qui serait fait
ansible-playbook playbooks/maintenance.yml                    # tout le parc
ansible-playbook playbooks/maintenance.yml --limit idp        # une machine
ansible-playbook playbooks/maintenance.yml -e maintenance_reboot=false    # sans redémarrage
ansible-playbook playbooks/maintenance.yml -e maintenance_notifier=false  # sans e-mail
```

À ne pas confondre avec unattended-upgrades (rôle `common`), qui applique chaque jour les
seuls **correctifs de sécurité**. Retour à la liste : [Les playbooks](Playbooks). Voir
aussi [Mises à jour](Mises-a-jour).

## Comment il est lancé le dimanche

- `maintenance.timer` : `OnCalendar=Sun *-*-* 03:00:00` (`admin_maintenance_schedule`),
  jusqu'à 15 minutes de décalage aléatoire, `Persistent=true`.
- `maintenance.service` : réaligne `/var/lib/smb111/depot` sur `main`, puis
  `smb111-avec-pve ansible-playbook playbooks/maintenance.yml`. En cas d'échec,
  `notification-echec@` envoie un e-mail.

Il passe après la sauvegarde de 02:00 : si une mise à jour casse Keycloak, la sauvegarde de
la nuit est là.

Le fichier contient **deux plays** : la maintenance, puis le bilan.

## Play 1 : maintenance du parc

### L'en-tête

```yaml
- name: Maintenance du parc
  hosts: all
  become: true
  serial: 1
  max_fail_percentage: 0

  vars:
    maintenance_reboot: true
    maintenance_sans_redemarrage: "{{ groups.get('admin', []) + groups.get('proxmox', []) }}"
```

| Ligne | Ce qu'elle veut dire |
|---|---|
| `hosts: all` | Toutes les machines. |
| `serial: 1` | **Une machine à la fois** : Ansible fait toutes les tâches sur la 1re, puis passe à la 2e, etc. Une seule machine est en travaux à un instant donné. |
| `max_fail_percentage: 0` | Au premier échec, tout s'arrête : on ne casse pas les machines suivantes de la même façon. |
| `maintenance_reboot: true` | Redémarrer si besoin ; `-e maintenance_reboot=false` l'empêche. |
| `maintenance_sans_redemarrage` | Les machines qui ne redémarrent **jamais** seules : le groupe `admin` (rasb) et le groupe `proxmox` (pve, pve2). `groups.get('admin', [])` = la liste des machines de ce groupe, ou une liste vide. |

Pourquoi ces exceptions :

- **rasb** exécute le playbook : Ansible refuse de redémarrer la machine qui le fait tourner.
- **pve, pve2** portent les VM : les redémarrer coupe tout le SI d'un coup.

Leur redémarrage est noté « en attente » dans le bilan, et [check.yml](Playbook-check) le
rappelle chaque matin. Il se fait à la main, à un moment annoncé.

### Tâche 1 : heure de début

`set_fact` retient `now().timestamp()` (l'heure en secondes) pour calculer la durée.

### Tâche 2 : paquets à mettre à jour

```yaml
    - name: Paquets à mettre à jour
      ansible.builtin.command: apt-get --simulate dist-upgrade
      environment:
        LC_ALL: C
      register: apt_prevision
      changed_when: false
      check_mode: false
```

- `apt-get --simulate` : liste ce qui serait installé, sans rien faire.
- `LC_ALL: C` : sortie en anglais, pour pouvoir la lire de façon fiable (lignes `Inst …`).
- `changed_when: false` : une simulation ne change rien, on ne l'affiche pas comme `changed`.
- `check_mode: false` : exécutée même avec `--check`.

### Tâche 3 : drain Kubernetes

```yaml
    - name: Retirer le nœud du cluster (drain)
      ansible.builtin.command:
        cmd: kubectl drain {{ inventory_hostname }} --ignore-daemonsets --delete-emptydir-data --timeout=300s
      delegate_to: "{{ groups['control_plane'] | default([inventory_hostname]) | first }}"
      when: inventory_hostname in groups.get('k3s', [])
```

Seulement pour une machine du groupe `k3s` (**aucune aujourd'hui**, prévu pour le futur
cluster) : déplace ses applications ailleurs avant la mise à jour. `delegate_to` lance
`kubectl` depuis un nœud de contrôle.

### Tâche 4 : mise à jour complète

```yaml
    - name: Mise à jour complète
      ansible.builtin.apt:
        upgrade: dist
        update_cache: true
        autoremove: true
```

L'équivalent de `apt update && apt dist-upgrade && apt autoremove`.

### Tâches 5 et 6 : redémarrage

```yaml
    - name: Un redémarrage est-il nécessaire ?
      ansible.builtin.stat:
        path: /var/run/reboot-required
      register: reboot_required

    - name: Redémarrer
      ansible.builtin.reboot:
        reboot_timeout: 600
      when: redemarrage_autorise
      vars:
        redemarrage_autorise: >-
          {{ reboot_required.stat.exists and maintenance_reboot | bool
             and inventory_hostname not in maintenance_sans_redemarrage }}
```

- Debian crée `/var/run/reboot-required` quand un paquet (noyau, libc…) demande un
  redémarrage.
- `reboot` redémarre et **attend que la machine revienne** (jusqu'à 10 minutes) avant de
  continuer.
- Il ne redémarre que si : le fichier existe, **et** `maintenance_reboot` est vrai, **et**
  la machine n'est pas rasb, pve ou pve2.

### Tâches 7 et 8 : retour en service

- `service_facts` relit l'état des services après un redémarrage.
- `kubectl uncordon` remet le nœud Kubernetes en service (groupe `k3s` seulement).

### Tâche 9 : bilan de la machine

```yaml
        maintenance_bilan:
          paquets: "{{ paquets }}"
          redemarrage: "{{ 'aucun' if not reboot_required.stat.exists else ('fait' if … else 'attente') }}"
          duree: "{{ now().timestamp() | int - maintenance_debut | int }}"
          systeme: "{{ distribution ~ ' ' ~ version }}"   # ex. « Debian 13 »
```

Retient pour cette machine : la liste des paquets (lignes `Inst <paquet>` de la simulation),
l'état du redémarrage (`aucun`, `fait` ou `attente`), la durée en secondes et le système.

### Tâche 10 : journal

`lineinfile` ajoute une ligne dans `/var/log/maintenance.log` de la machine, par exemple
« 2026-11-02T03:12:40Z maintenance appliquée, 12 paquet(s), redémarrage fait ».

## Play 2 : bilan de la maintenance

```yaml
- name: Bilan de la maintenance
  hosts: all
  gather_facts: false
  become: false
```

Un second play, qui ne touche plus aux machines : il rassemble les bilans.

- `maintenance_descriptions` et `maintenance_groupes` donnent un libellé à chaque machine
  (« Fournisseur d'identité (Keycloak) », « Pare-feu »…).
- **Bilan de chaque machine** (`run_once`, boucle sur `ansible_play_hosts_all`) : construit
  la liste `bilan_hotes` à partir de `hostvars[machine].maintenance_bilan`. Une machine sans
  bilan apparaît « NON TRAITÉ ».
- **Synthèse** : machines en attente de redémarrage, nombre de redémarrées, total des
  paquets, date.
- **Envoi** (sur rasb, `ignore_errors: true`) : HTML depuis
  `templates/maintenance-bilan.html.j2` + version texte, sujet « Maintenance : tout est à
  jour » ou « Maintenance : N redémarrage(s) à prévoir », avec les commandes à taper :

```text
À faire à la main, à un moment annoncé :
  sudo reboot   (sur rasb)
  ssh pve sudo reboot
```

Si le premier play a échoué, ce bilan ne part pas : c'est l'e-mail de
`notification-echec@` qui arrive, avec le journal.

```bash
journalctl -u maintenance.service -e     # journal du dernier passage
cat /var/log/maintenance.log             # historique, sur chaque machine
```
