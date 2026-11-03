# Convergence automatique (ansible-pull)

> **État actuel : désactivé** (`admin_pull_enabled: false` dans `host_vars/rasb/main.yml`). Les
> accès s'appliquent donc à la main, après fusion : `ansible-playbook playbooks/admins.yml`.

Une fois activé, un **timer systemd** installé par le rôle `poste_admin` lance `ansible-pull`
toutes les **10 minutes** sur `rasb`. Celui-ci clone `main` et applique le playbook **en local**,
sans SSH.

Conséquence directe : une clé SSH ajoutée à la main sur une machine, ou un fichier modifié hors
du dépôt, est **annulé au passage suivant**. Le dépôt est la seule source de vérité, en
permanence.

| Variable | Valeur sur `rasb` | Rôle |
|---|---|---|
| `admin_pull_enabled` | `false` (désactivé) | active ou désactive le timer |
| `admin_pull_playbook` | `playbooks/admins.yml` | ce qui est réappliqué automatiquement |
| `admin_pull_interval` | `10min` | fréquence |

Le pull est volontairement limité à `playbooks/admins.yml` : les **accès** convergent seuls,
tandis que le reste de la configuration reste sous contrôle manuel pendant la phase de
développement.

```bash
systemctl list-timers ansible-pull.timer --no-pager   # prochaine exécution
sudo systemctl start ansible-pull.service             # déclencher maintenant
journalctl -u ansible-pull.service -n 30 --no-pager   # ce qu'a fait le dernier passage
```

**Suspendre** : temporairement, `sudo systemctl stop ansible-pull.timer` (rétabli au prochain
`site.yml`). Durablement, `admin_pull_enabled: false` dans `host_vars/rasb/main.yml`, puis
`ansible-playbook site.yml --limit rasb`.

**Le piège** : tant qu'une branche n'est pas fusionnée, ce que tu appliques à la main et ce que
le timer applique divergent, puisque le timer clone `main`. Une modification testée depuis une
branche est donc annulée au passage suivant. Pour tester une modification des accès depuis une
branche, suspendre le timer le temps du test (`sudo systemctl stop ansible-pull.timer`), ou
fusionner d'abord et laisser le timer appliquer.

Points de conception : `RandomizedDelaySec` évite que toutes les machines clonent GitHub à la
même seconde ; `Persistent=true` rattrape un passage manqué si `rasb` était éteint ; le service
s'appuie sur le `sudo` sans mot de passe du groupe `admins`, ce qui est inhérent au modèle pull.
