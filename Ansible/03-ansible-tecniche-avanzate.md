# Ansible — Tecniche e pratiche avanzate

Quanto segue è Ansible a livello enterprise/senior, oltre le basi di playbook/ruoli/inventory.

## 1. Organizzare gli inventory per ambiente

```
inventories/
├── development/
│   ├── hosts.ini
│   └── group_vars/
├── staging/
│   ├── hosts.ini
│   └── group_vars/
└── production/
    ├── hosts.ini
    └── group_vars/
```

```bash
ansible-playbook -i inventories/production/hosts.ini site.yml
ansible-playbook -i inventories/staging/hosts.ini site.yml
```

## 2. Pre e post tasks

```yaml
pre_tasks:
  - name: Aggiorna cache apt
    ansible.builtin.apt:
      update_cache: true

roles:
  - nginx

post_tasks:
  - name: Verifica nginx
    ansible.builtin.command:
      cmd: nginx -t
```

## 3. Block (try/rescue/always)

```yaml
tasks:
  - block:
      - name: installa nginx
        ...
      - name: copia configurazione
        ...
    rescue:
      - name: ripristina configurazione
        ...
    always:
      - name: pulizia
        ...
```

Equivalente concettuale di try/except/finally.

## 4. Tags

```yaml
tasks:
  - name: install nginx
    tags:
      - install

  - name: configura nginx
    tags:
      - config
```

```bash
ansible-playbook site.yml --tags install
ansible-playbook site.yml --skip-tags config
```

## 5. Condition (when)

```yaml
when: ansible_os_family == "Debian"
when: inventory_hostname == "web01"
when: nginx_enabled
```

## 6. Facts

Raccolti automaticamente da Ansible su ogni host: `ansible_distribution`, `ansible_hostname`, `ansible_memory_mb`, `ansible_mounts`, `ansible_processor`, `ansible_interfaces`.

```yaml
when:
  - ansible_distribution == "Ubuntu"
  - ansible_distribution_major_version == "24"
```

## 7. register

```yaml
- name: verifica nginx
  ansible.builtin.command:
    cmd: nginx -v
  register: nginx_version

- debug:
    var: nginx_version.stdout
```

## 8. Loop avanzati

```yaml
loop:
  - name: nginx
    port: 80
  - name: ssh
    port: 22
```

## 9. include_tasks — dividere un ruolo in file

```
tasks/
├── main.yml
├── install.yml
├── configure.yml
├── certbot.yml
└── users.yml
```

```yaml
# tasks/main.yml
- include_tasks: install.yml
- include_tasks: configure.yml
- include_tasks: certbot.yml
```

## 10. Dipendenze tra ruoli

```yaml
# meta/main.yml
dependencies:
  - role: common
  - role: firewall
```

Installando `nginx` vengono eseguiti automaticamente anche i ruoli da cui dipende.

## 11. Handlers (ripasso)

Una delle caratteristiche più utili: se 15 file di configurazione vengono modificati, il servizio notificato viene riavviato una sola volta, non 15.

```yaml
notify:
  - restart nginx
```

## 12. Vault — gestione dei segreti

Mai scrivere password in chiaro:

```yaml
db_password: pippo   # NO
```

```bash
ansible-vault encrypt secrets.yml
ansible-playbook --ask-vault-pass
# oppure
ansible-playbook --vault-password-file <path>
```

## 13. Collections

Gran parte delle funzionalità moderne passa dalle collection:

- `community.general`
- `community.docker`
- `kubernetes.core`
- `amazon.aws`
- `azure.azcollection`

```bash
ansible-galaxy collection install <nome>
```

## 14. Filtri Jinja2

```jinja
{{ users | length }}
{{ ports | join(",") }}
{{ mylist | sort }}
{{ hostname | upper }}
{{ ip | default("127.0.0.1") }}
```

## 15. Lookup — leggere dati esterni

```jinja
lookup('file', 'config.txt')
lookup('env', 'HOME')
lookup('password', ...)
```

## 16. Dynamic inventory

Invece di un file `.ini` statico, Ansible interroga direttamente l'API della piattaforma: AWS, VMware, Azure, OpenStack, Proxmox, Docker, Kubernetes.

## 17. Strategie di esecuzione

Default: `linear` (tutti gli host procedono in sincrono, task per task).

```yaml
strategy: free
```

Ogni host procede indipendentemente dagli altri.

> **Nota**: `strategy: free` rompe la sincronizzazione tra host che la strategia `linear` garantisce di default. Se un ruolo si aspetta un ordine preciso tra gli host (es. patch del nodo primario di un cluster prima dei replica), o se combini `serial` con handler che presumono che tutti gli host abbiano completato un task prima del successivo, `free` può produrre stati intermedi inconsistenti e difficili da diagnosticare. Da usare solo quando gli host sono effettivamente indipendenti tra loro.

## 18. Rolling update

```yaml
serial: 10
```

Aggiorna 10 server alla volta invece di tutti insieme. Indispensabile in ambienti enterprise.

## 19. Delegation

```yaml
delegate_to: localhost
```

Esegue un task su un host diverso da quello del ciclo corrente — es. scaricare un certificato sul controller per poi distribuirlo.

## 20. run_once

```yaml
run_once: true
```

Il task viene eseguito una sola volta anche se il play coinvolge centinaia di host.

## 21. Async — task lunghi

```yaml
async: 600
poll: 0
```

Utile per operazioni come l'aggiornamento del kernel, che non devono bloccare l'esecuzione.

## 22. Molecule — testing dei ruoli

```bash
molecule test
```

Crea container Docker, esegue il ruolo, verifica il risultato. Standard de facto per chi sviluppa ruoli.

## 23. AWX / Ansible Automation Platform

Livello enterprise sopra Ansible core:

- Web UI
- RBAC
- Schedulazione
- Workflow
- Credential Store
- Audit
- API REST
- Inventory dinamici
- Job Template
- Notifiche (Slack, Teams, mail...)

## 24. CI/CD per i ruoli

Pipeline tipica:

```
GitHub
  ↓
ansible-lint
  ↓
yamllint
  ↓
Molecule
  ↓
Deploy su staging
  ↓
Deploy su produzione
```

## Percorso di apprendimento "Senior Ansible"

1. Playbook, inventory e moduli (le basi).
2. Ruoli: `defaults`, `vars`, `templates`, `handlers`.
3. `group_vars`, `host_vars` e precedenza delle variabili (argomento fondamentale, spesso fonte di errori).
4. Condition, loop, `register` e facts.
5. Jinja2 avanzato: template, filtri, test, lookup.
6. `include`/`import`, block, tags, `delegate_to`.
7. Ansible Vault per la gestione sicura dei segreti.
8. Collection e sviluppo di ruoli riutilizzabili.
9. Testing con `ansible-lint` e Molecule.
10. AWX (o Ansible Automation Platform): workflow, scheduling, API.

**Nota sul livello attuale**: dato il background sistemistico già presente (Docker, PostgreSQL, Nginx, Keycloak, VMware, monitoring), il salto di valore maggiore ora è imparare a progettare ruoli generici e parametrizzabili, con una comprensione solida della gerarchia delle variabili e della struttura di progetti Ansible di grandi dimensioni. È il passaggio che distingue un uso "funzionale" di Ansible da un'infrastruttura realmente manutenibile.
