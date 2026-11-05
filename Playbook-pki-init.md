# Playbook pki-init.yml

`playbooks/pki-init.yml` crée la **PKI interne** du SI : une autorité racine et une
autorité intermédiaire, qui signera les certificats des services (Keycloak, sup). Il tourne
**sur rasb seule**, dans ton clone, et ne touche aucune autre machine. On le lance une fois,
puis seulement pour renouveler.

```bash
ansible-playbook playbooks/pki-init.yml                          # créer ce qui manque
ansible-playbook playbooks/pki-init.yml -e regenerer=intermediaire
ansible-playbook playbooks/pki-init.yml -e regenerer=tout
```

Retour à la liste : [Les playbooks](Playbooks). Le pourquoi de la PKI : [PKI](PKI).

## L'en-tête et les variables

```yaml
- name: Créer la PKI du SI
  hosts: admin
  connection: local
  gather_facts: false
  become: false

  vars:
    ansible_python_interpreter: "{{ ansible_playbook_python }}"
    regenerer: ""
    pki_racine_cle: "{{ lookup('ansible.builtin.env', 'HOME') }}/pki-racine/racine.key"
    pki_contrainte_noms:
      - "DNS:{{ pki_domaine }}"
      - "IP:{{ pki_reseau_ip }}"
```

| Ligne | Ce qu'elle veut dire |
|---|---|
| `hosts: admin` + `connection: local` | Sur rasb, sans SSH. |
| `become: false` | Pas de root : les fichiers sont écrits dans ton clone, à ton nom. |
| `ansible_python_interpreter: …` | Le Python qui fait tourner Ansible (il a la bibliothèque `cryptography`). |
| `regenerer: ""` | Rien à régénérer par défaut ; `-e regenerer=…` le change. |
| `pki_racine_cle` | Où ranger la clé de la racine : `~/pki-racine/racine.key`, **hors du dépôt**. `lookup('env', 'HOME')` lit ton dossier personnel. |
| `pki_contrainte_noms` | Les seuls noms que ces autorités pourront certifier : le domaine interne et le réseau interne. Une machine qui fait confiance à la racine n'acceptera jamais d'elle un certificat pour un autre site. |

Les autres valeurs (`pki_dir`, noms, durées : 10 ans pour la racine, 5 pour
l'intermédiaire) viennent de `group_vars/all/pki.yml`.

## Étape 1 : décider quoi créer

```yaml
    - name: Valeur de regenerer
      ansible.builtin.assert:
        that: regenerer in ['', 'intermediaire', 'tout']
```

Refuse une faute de frappe dans `-e regenerer=…`.

```yaml
    - name: Certificats déjà présents dans pki/
      ansible.builtin.stat:
        path: "{{ pki_dir }}/{{ item }}.crt"
      loop: [racine, intermediaire]
      register: pki_existant
```

`stat` regarde si un fichier existe ; `register` garde la réponse dans `pki_existant`. Même
chose pour la clé de la racine (`pki_cle_racine`).

```yaml
    - name: Ce qu'il reste à créer
      ansible.builtin.set_fact:
        creer_racine: "{{ not pki_existant.results[0].stat.exists or regenerer == 'tout' }}"
        creer_intermediaire: >-
          {{ not pki_existant.results[0].stat.exists or regenerer in ['tout', 'intermediaire']
             or not pki_existant.results[1].stat.exists }}
```

`set_fact` calcule deux variables vrai/faux :

- racine à créer si elle n'existe pas, ou si `regenerer=tout` ;
- intermédiaire à créer si la racine est nouvelle, s'il manque, ou si on le demande.

```yaml
    - name: Rien à faire
      ansible.builtin.meta: end_play
      when: not creer_racine and not creer_intermediaire
```

`meta: end_play` arrête le playbook proprement : une PKI existante n'est jamais écrasée
sans qu'on le demande.

## Étape 2 : garde-fous

- Si on garde la racine mais qu'on refait l'intermédiaire, la clé de la racine doit être
  présente dans `~/pki-racine/` pour signer (sinon : la renvoyer depuis son poste).
- Si on crée une racine alors qu'une clé de racine traîne déjà : refus, sauf
  `regenerer=tout`.

## Étape 3 : création, dans un dossier temporaire

```yaml
    - name: Dossier temporaire pour les clés en clair
      ansible.builtin.tempfile:
        state: directory
        prefix: pki-
      register: tmp
```

Les clés en clair ne vivent que dans ce dossier. Tout le reste est dans un
`block:` … `always:` : le bloc `always` **supprime le dossier même si une tâche échoue**.

Dans le bloc :

1. **Racine existante** (si on la garde) : `lookup('unvault', …)` la déchiffre dans le
   dossier temporaire, `no_log: true` empêche qu'elle s'affiche dans le terminal.
2. **Nouvelle racine** : clé ECC P-384 (`openssl_privatekey`), demande avec
   `CA:TRUE`, usages `keyCertSign, cRLSign`, contrainte de noms (`openssl_csr_pipe`), puis
   certificat autosigné écrit dans `pki/racine.crt` (`x509_certificate`, `provider: selfsigned`).
3. **Intermédiaire** : même chose, avec `pathlen:0` (il peut signer des services, jamais
   une autre autorité), signé par la racine (`provider: ownca`), écrit dans
   `pki/intermediaire.crt`.
4. **Chiffrement** : `ansible-vault encrypt` chiffre la clé de l'intermédiaire dans
   `pki/intermediaire.key` (versionnée, chiffrée) et celle de la racine dans
   `~/pki-racine/racine.key` (hors du dépôt). Le mot de passe du vault vient de
   `ansible.cfg`.

## Étape 4 : finitions

- Supprime `pki/racine.key` s'il existait (héritage d'une ancienne version).
- Lit l'empreinte SHA-256 de la racine.
- Affiche la suite à faire :

```bash
openssl verify -CAfile pki/racine.crt pki/intermediaire.crt
scp rasb:pki-racine/racine.key .        # depuis ton poste
shred -u ~/pki-racine/racine.key        # puis sur rasb
git add -A pki/ && git commit
ansible-playbook site.yml --tags pki,keycloak
```

## Les deux régénérations

| Option | Effet | Conséquence |
|---|---|---|
| `-e regenerer=intermediaire` | Nouvel intermédiaire, même racine | Les machines font toujours confiance ; il faut réémettre les certificats des services (`--tags pki,keycloak`, `--tags supervision`). La clé de la racine doit être renvoyée sur rasb. |
| `-e regenerer=tout` | Tout repart de zéro | Tous les certificats deviennent invalides ; la nouvelle racine doit être réinstallée partout (`site.yml --tags pki`) et sur les postes. |
