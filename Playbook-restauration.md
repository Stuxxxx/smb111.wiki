# Playbook restauration.yml

`playbooks/restauration.yml` remplace la base de Keycloak sur idp par une **sauvegarde
stockée sur rasb**. Il ne tourne qu'à la main, en cas de problème. Keycloak est coupé une
à deux minutes, et les comptes créés après la date de la sauvegarde sont perdus.

```bash
ansible-playbook playbooks/restauration.yml                       # liste les sauvegardes
ansible-playbook playbooks/restauration.yml -e fichier=keycloak_2026-10-03_020112_26.4.0.dump
ansible-playbook playbooks/restauration.yml -e fichier=… -e confirmer=oui   # sans question
ansible-playbook playbooks/restauration.yml -e fichier=… -e forcer=true     # autre version, à tes risques
```

Retour à la liste : [Les playbooks](Playbooks). Voir aussi [Sauvegarde](Sauvegarde).

## L'en-tête et les variables

```yaml
- name: Restauration de Keycloak
  hosts: idp
  become: true
  gather_facts: false

  vars:
    fichier: ""
    confirmer: ""
    forcer: false
    export_dossier_vm: /var/backups/keycloak
    dossier_rasb: "{{ sauvegarde_dir }}/{{ inventory_hostname }}"
```

`fichier`, `confirmer` et `forcer` sont vides ou faux par défaut : on les donne avec `-e`.
Les deux dossiers sont les mêmes que dans [sauvegarde.yml](Playbook-sauvegarde).

## Étape 1 : choisir la sauvegarde

```yaml
    - name: Sauvegardes disponibles sur rasb
      ansible.builtin.find:
        paths: "{{ dossier_rasb }}"
        patterns: "keycloak_*.dump"
      register: disponibles
      delegate_to: localhost
      become: false

    - name: Choisir une sauvegarde
      when: fichier | length == 0
      block:
        - name: Les 15 plus récentes
          ansible.builtin.debug:
            msg: "{{ disponibles.files | sort(attribute='mtime', reverse=true) | map(attribute='path') | map('basename') | list | batch(15) | first | default([]) }}"
        - name: Relancer avec la sauvegarde choisie
          ansible.builtin.debug:
            msg: "ansible-playbook playbooks/restauration.yml -e fichier=<nom>"
        - name: Fin
          ansible.builtin.meta: end_play
```

- `find` sur rasb (`delegate_to: localhost`) liste les sauvegardes.
- Si `fichier` est vide (`length == 0`), le bloc affiche les 15 plus récentes (tri par date,
  du plus récent au plus ancien, `basename` garde le nom seul) et la commande à relancer,
  puis `end_play` arrête tout. **Lancé sans option, le playbook ne touche donc à rien.**

## Étape 2 : vérifications

1. **Le fichier existe** : `assert` que le nom donné est dans la liste, sinon arrêt.
2. **Même version de Keycloak** :

```yaml
      vars:
        version_sauvegarde: "{{ fichier | regex_replace('^keycloak_[0-9-]+_[0-9]+_(.+?)(_[a-z-]+)?\\.dump$', '\\1') }}"
        version_en_service: "{{ kc_lien.stdout | basename | replace('keycloak-', '') }}"
```

`regex_replace` extrait la version du nom du fichier (`26.4.0` dans
`keycloak_2026-10-03_020112_26.4.0.dump`) ; `readlink -f /opt/keycloak` donne la version en
service. Si elles diffèrent, refus, sauf `-e forcer=true` : Keycloak migre la base au
démarrage, sans retour possible.

3. **Confirmation** :

```yaml
    - name: Confirmation
      ansible.builtin.pause:
        prompt: "Restaurer … ? … Taper « oui »"
      register: reponse
      when: confirmer != 'oui'
```

`pause` avec `prompt` attend que tu tapes une réponse. Tout autre chose que « oui » arrête
le playbook (« Restauration annulée »). `-e confirmer=oui` saute la question.

## Étape 3 : le filet de sécurité

```yaml
    - name: Sauvegarde de sécurité de l'état actuel
      ansible.builtin.import_tasks: taches/export-keycloak.yml
      vars:
        export_suffixe: _avant-restauration
```

Avant d'écraser quoi que ce soit, l'état actuel est exporté et rapatrié sur rasb, avec le
suffixe `_avant-restauration`. On peut donc revenir en arrière avec ce fichier.

## Étape 4 : la restauration

```yaml
    - name: Envoi de la sauvegarde choisie sur la VM
      ansible.builtin.copy:
        src: "{{ dossier_rasb }}/{{ fichier }}"
        dest: "{{ export_dossier_vm }}/restauration.dump"

    - name: Restauration
      block:
        - name: Arrêt de Keycloak
          ansible.builtin.systemd_service: { name: keycloak, state: stopped }
        - name: Restauration de la base
          ansible.builtin.command:
            argv: [pg_restore, --clean, --if-exists, --single-transaction, --exit-on-error,
                   --dbname=keycloak, "{{ export_dossier_vm }}/restauration.dump"]
          become_user: postgres
      always:
        - name: Redémarrage de Keycloak
          ansible.builtin.systemd_service: { name: keycloak, state: started }
        - name: Fichier de restauration retiré
          ansible.builtin.file: { path: "…/restauration.dump", state: absent }
```

- `copy` envoie le fichier de rasb vers idp.
- Keycloak est arrêté pendant l'opération.
- `pg_restore` : `--clean --if-exists` supprime les tables avant de les recréer ;
  `--single-transaction` fait tout en une seule transaction, donc **en cas d'erreur la
  base reste exactement comme avant** ; `--exit-on-error` s'arrête à la première erreur.
- `always` : Keycloak redémarre et le fichier temporaire est supprimé, **que la
  restauration ait réussi ou non**.

## Étape 5 : contrôle et notification

- `uri` appelle `https://localhost:9000/health/ready` toutes les 10 secondes, jusqu'à 30
  fois (5 minutes), jusqu'à obtenir 200.
- `smb111-notifier` envoie un e-mail aux administrateurs : quel fichier a été restauré et où
  est l'état précédent. `ignore_errors: true` : un e-mail qui ne part pas n'annule rien.
- Le résumé affiche le fichier restauré et le fichier de sécurité.
