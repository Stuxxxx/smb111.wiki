# Mises à jour

Deux mécanismes complémentaires mettent les machines à jour, et un contrôle quotidien vérifie
qu'ils font leur travail.

| Mécanisme | Où il tourne | Quand | Ce qu'il met à jour | Redémarre ? |
|---|---|---|---|---|
| **unattended-upgrades** | sur chaque machine, seul | chaque jour | les correctifs de **sécurité** Debian | jamais |
| **maintenance.yml** | depuis `rasb`, sur tout le parc | dimanche 03:00 | **tout** (`apt dist-upgrade`) | oui, les VM seulement |
| **check.yml** | depuis `rasb`, sur tout le parc | chaque jour 06:00 | rien (lecture seule) | non |

## La semaine type

| Moment | Ce qui se passe |
|---|---|
| Chaque jour, vers 06:00 | unattended-upgrades installe les correctifs de sécurité, sans redémarrer |
| Chaque jour, 06:00 | `check.yml` : correctifs en attente, redémarrage en attente, timers actifs ; e-mail si problème |
| Chaque nuit, 02:00 | sauvegarde de Keycloak |
| Dimanche, 03:00 | `maintenance.yml` : mise à jour complète, une machine à la fois, bilan par e-mail |
| Après le bilan | si `rasb` ou `pve` sont « en attente », les redémarrer à la main à un moment annoncé |

## 1. unattended-upgrades : les correctifs de sécurité quotidiens

Posé par le rôle `common` sur toutes les machines :

- `/etc/apt/apt.conf.d/50unattended-upgrades` : **quoi** mettre à jour. Seulement l'origine
  `Debian-Security` : les autres mises à jour Debian et **tous les paquets Proxmox** n'arrivent
  que par `maintenance.yml`. Les paquets de `unattended_blacklist` (`k3s`, `containerd`,
  `kubelet`) sont exclus. **Jamais de redémarrage** : si un correctif en demande un, le fichier
  `/var/run/reboot-required` apparaît et c'est la maintenance (ou toi) qui s'en occupe.
- `/etc/apt/apt.conf.d/20auto-upgrades` : **si** et à quelle fréquence. `unattended_enabled:
  false` dans le `host_vars/` d'une machine désactive les mises à jour automatiques pour elle.
- Les timers Debian `apt-daily.timer` et `apt-daily-upgrade.timer` déclenchent le tout.

unattended-upgrades n'envoie pas d'e-mail : c'est `check.yml` qui te tient au courant.

```bash
systemctl list-timers apt-daily.timer apt-daily-upgrade.timer --no-pager
sudo unattended-upgrade --dry-run --debug          # ce qui serait installé maintenant
less /var/log/unattended-upgrades/unattended-upgrades.log
cat /var/run/reboot-required.pkgs 2>/dev/null      # paquets qui réclament un redémarrage
```

## 2. maintenance.yml : la mise à jour complète du dimanche

Programmée sur `rasb` par le rôle `poste_admin` (`admin_maintenance_enabled: true` dans
`host_vars/rasb/main.yml`, horaire `admin_maintenance_schedule`). Elle tourne dans la copie
réservée du dépôt, `/var/lib/smb111/depot`, **réalignée sur `main` juste avant** : ce qui est
fusionné est ce qui tournera dimanche, une branche en cours n'a aucun effet. Elle passe après
la sauvegarde de 02:00.

Déroulé, **une machine à la fois** (`serial: 1`) et **arrêt au premier échec** :

1. prévision : la liste des paquets qui vont changer (pour le bilan) ;
2. vidage du nœud Kubernetes (groupe `k3s`, sans effet tant qu'il n'existe pas) ;
3. mise à jour complète : `apt update`, `dist-upgrade`, `autoremove` — y compris Proxmox et les noyaux ;
4. redémarrage si nécessaire, **sauf** pour `rasb` (Ansible ne peut pas redémarrer la machine
   qui l'exécute) et `pve`/`pve2` (redémarrer l'hyperviseur coupe tout le SI) ;
5. remise en service du nœud Kubernetes ;
6. bilan de la machine et ligne dans `/var/log/maintenance.log`.

Un second play envoie le **bilan** par e-mail aux admins : « tout est à jour » ou « N
redémarrage(s) à prévoir ». Si une machine échoue, les suivantes ne sont pas mises à jour et tu
reçois à la place l'e-mail d'échec avec le journal : corriger, puis relancer à la main.

```bash
ansible-playbook playbooks/maintenance.yml                               # tout le parc
ansible-playbook playbooks/maintenance.yml --limit idp                   # une machine
ansible-playbook playbooks/maintenance.yml -e maintenance_reboot=false   # sans redémarrage
ansible-playbook playbooks/maintenance.yml -e maintenance_notifier=false # sans e-mail
sudo systemctl start maintenance.service       # exactement comme le timer

systemctl list-timers maintenance.timer --no-pager
journalctl -u maintenance.service -n 50 --no-pager
```

Les redémarrages en attente de `rasb` et `pve` se font à la main, à un moment annoncé :

```bash
sudo reboot              # rasb
ssh pve sudo reboot      # pve : tout le SI s'arrête quelques minutes
```

## 3. check.yml : le contrôle quotidien

Timer `check.timer`, chaque jour à 06:00, en lecture seule sur les machines. Pour les mises à
jour, il contrôle :

| Contrôle | Échoue si |
|---|---|
| **reboot** | `/var/run/reboot-required` est présent (liste des paquets en cause) |
| **securite** | un seul correctif de sécurité attend, ou unattended-upgrades est désactivé |
| **timers** | `apt-daily`, `apt-daily-upgrade`, `maintenance`… ne sont pas actifs sur `rasb` |

Un hôte non conforme déclenche un e-mail avec le rapport (voir [Notifications](Notifications)).
