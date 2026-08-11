# Ansible

## Cos'è

Ansible è uno strumento di **automazione IT**: permette di configurare server, installare software, distribuire applicazioni e gestire infrastrutture, descrivendo lo stato desiderato in file di testo (YAML) invece di eseguire comandi manualmente uno per uno su ogni macchina.

Caratteristiche principali:

- **Agentless**: non serve installare nulla sui server gestiti. Basta una connessione SSH (o WinRM per Windows) e Python installato sul nodo remoto.
- **Idempotente**: eseguire lo stesso playbook più volte produce lo stesso risultato. Se un pacchetto è già installato, Ansible non lo reinstalla; se una configurazione è già corretta, non la tocca.
- **Dichiarativo**: si descrive *cosa* si vuole ottenere (es. "nginx installato e attivo"), non la sequenza di comandi per arrivarci.

## Per cosa si usa

- Provisioning di server (installazione pacchetti, utenti, configurazioni di base)
- Deploy di applicazioni
- Gestione della configurazione di flotte di server (decine, centinaia, migliaia di host)
- Orchestrazione di rolling update senza downtime
- Gestione di infrastrutture cloud (AWS, Azure, VMware, Proxmox...) tramite inventory dinamici
- Hardening e compliance (SSH, firewall, patch di sicurezza)

## Concetti chiave

| Termine | Significato |
|---|---|
| **Inventory** | Elenco degli host su cui Ansible opera, organizzati in gruppi |
| **Playbook** | File YAML che descrive quali task eseguire su quali host |
| **Task** | Una singola azione (installare un pacchetto, copiare un file...) |
| **Module** | Il "comando" eseguito da un task (`apt`, `copy`, `template`, `service`...) |
| **Role** | Struttura standard per organizzare task, file, template e variabili in unità riutilizzabili |
| **Handler** | Task eseguito solo quando notificato da un altro task (es. riavviare un servizio dopo una modifica) |

## Requisiti

- Ansible installato sulla macchina di controllo (`pip install ansible` o pacchetto di distro)
- Accesso SSH agli host da gestire
- Python presente sugli host gestiti (quasi sempre già presente su Linux)

## Esempio 1 — Playbook semplice (senza ruoli)

Installa e avvia Nginx su un gruppo di host.

**inventory.ini**

```ini
[webservers]
web01 ansible_host=192.168.1.10
web02 ansible_host=192.168.1.11

[webservers:vars]
ansible_user=luca
ansible_become=true
```

**playbook.yml**

```yaml
---
- name: Installa e avvia Nginx
  hosts: webservers
  become: true

  tasks:
    - name: Installa nginx
      ansible.builtin.apt:
        name: nginx
        state: present
        update_cache: true

    - name: Avvia e abilita il servizio
      ansible.builtin.systemd_service:
        name: nginx
        state: started
        enabled: true
```

**Esecuzione**

```bash
ansible-playbook -i inventory.ini playbook.yml
```

## Esempio 2 — Playbook con ruolo, template e handler

Stessa cosa dell'esempio 1, ma organizzata come ruolo riutilizzabile, con un virtual host generato da template e riavvio automatico solo quando la configurazione cambia.

**Struttura**

```
ansible/
├── inventory.ini
├── playbook.yml
├── group_vars/
│   └── webservers.yml
└── roles/
    └── nginx/
        ├── tasks/
        │   └── main.yml
        ├── templates/
        │   └── virtualhost.conf.j2
        └── handlers/
            └── main.yml
```

**group_vars/webservers.yml**

```yaml
nginx_virtualhosts:
  - server_name: www.example.com
    document_root: /srv/www/example
```

**roles/nginx/templates/virtualhost.conf.j2**

```jinja
server {
    listen 80;
    server_name {{ server_name }};
    root {{ document_root }};

    location / {
        try_files $uri $uri/ =404;
    }
}
```

**roles/nginx/tasks/main.yml**

```yaml
- name: Installa nginx
  ansible.builtin.apt:
    name: nginx
    state: present

- name: Crea virtual host
  ansible.builtin.template:
    src: virtualhost.conf.j2
    dest: "/etc/nginx/sites-available/{{ item.server_name }}.conf"
  loop: "{{ nginx_virtualhosts }}"
  notify: Restart nginx
```

**roles/nginx/handlers/main.yml**

```yaml
- name: Restart nginx
  ansible.builtin.systemd_service:
    name: nginx
    state: restarted
```

**playbook.yml**

```yaml
---
- name: Configura i web server
  hosts: webservers
  become: true

  roles:
    - nginx
```

**Esecuzione**

```bash
ansible-playbook -i inventory.ini playbook.yml
```

Il riavvio di Nginx avviene una sola volta, e solo se la configurazione del virtual host è effettivamente cambiata — grazie all'handler.

## Approfondimenti in questa directory

- `01-struttura-ruoli-ansible.md` — struttura dettagliata di un ruolo (defaults, vars, files, templates, handlers, meta)
- `02-nginx-virtualhost-template.md` — gestione di più virtual host con template e separazione ruolo/dati
- `03-ansible-tecniche-avanzate.md` — tecniche avanzate (block, tags, vault, strategy, AWX...) e percorso di apprendimento
