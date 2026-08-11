# Ansible — Nginx: virtual host multipli e separazione ruolo/dati

## Problema

Pubblicare 3 virtual host diversi con Nginx: file statici con `server_name` hardcoded, oppure template?

Tre approcci possibili, in ordine crescente di riusabilità.

## 1. File statici (`files/`) — adatto a configurazioni fisse

Utile solo se i virtual host non cambieranno mai (es. infrastruttura personale statica).

```
roles/
└── nginx/
    ├── files/
    │   ├── sito1.conf
    │   ├── sito2.conf
    │   └── sito3.conf
    └── tasks/
        └── main.yml
```

```yaml
- name: Copia virtual host
  ansible.builtin.copy:
    src: "{{ item }}"
    dest: "/etc/nginx/sites-available/{{ item }}"
    owner: root
    group: root
    mode: "0644"
  loop:
    - sito1.conf
    - sito2.conf
    - sito3.conf
```

Semplice ma poco riutilizzabile.

## 2. Un template per ogni virtual host

Approccio consigliato quando la struttura dei siti è simile.

```
templates/
    virtualhost.conf.j2
```

```jinja
server {
    listen 80;

    server_name {{ server_name }};

    root {{ document_root }};

    access_log /var/log/nginx/{{ server_name }}.access.log;
    error_log  /var/log/nginx/{{ server_name }}.error.log;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

```yaml
- name: Crea virtual host
  ansible.builtin.template:
    src: virtualhost.conf.j2
    dest: "/etc/nginx/sites-available/{{ item.server_name }}.conf"
  loop: "{{ nginx_virtualhosts }}"
```

## 3. Dove mettere i `server_name`

In `defaults/main.yml` (o meglio, in `group_vars`/`host_vars` — vedi sotto):

```yaml
nginx_virtualhosts:
  - server_name: sito1.example.com
    document_root: /var/www/sito1

  - server_name: sito2.example.com
    document_root: /var/www/sito2

  - server_name: sito3.example.com
    document_root: /var/www/sito3
```

Il task itera sulla lista. È l'approccio usato nella maggior parte dei ruoli pubblicati su Ansible Galaxy.

## Approccio consigliato: dati fuori dal ruolo

Se il ruolo deve essere riutilizzabile, i virtual host non vanno definiti nel ruolo stesso. Il ruolo deve sapere solo **come** creare un virtual host, non **quali** creare.

```
inventories/
    production/
        group_vars/
            webservers.yml
```

```yaml
nginx_virtualhosts:
  - server_name: www.example.com
    document_root: /srv/www/example

  - server_name: api.example.com
    document_root: /srv/api

  - server_name: admin.example.com
    document_root: /srv/admin
```

### Filosofia

Una buona role dovrebbe poter essere pubblicata su Ansible Galaxy senza conoscere nulla dell'ambiente specifico:

- **role** → contiene la logica ("come creare un virtual host")
- **inventory / group_vars / host_vars** → contengono i dati ("quali virtual host creare")

Stessa separazione che si trova tra codice e file di configurazione in un programma.

## Esempio completo

### Struttura del progetto

```
ansible/
├── inventory.ini
├── playbook.yml
├── group_vars/
│   └── webservers.yml
└── roles/
    └── nginx/
        ├── defaults/
        ├── tasks/
        │   └── main.yml
        ├── templates/
        │   └── virtualhost.conf.j2
        └── handlers/
            └── main.yml
```

### inventory.ini

Con IP:

```ini
[webservers]
web01 ansible_host=192.168.1.10
web02 ansible_host=192.168.1.11

[webservers:vars]
ansible_user=luca
ansible_become=true
ansible_python_interpreter=/usr/bin/python3
```

Con hostname DNS:

```ini
[webservers]
web01.example.com
web02.example.com

[webservers:vars]
ansible_user=luca
ansible_become=true
```

### playbook.yml

```yaml
---
- name: Configura i web server
  hosts: webservers

  roles:
    - nginx
```

### group_vars/webservers.yml

```yaml
nginx_virtualhosts:
  - server_name: www.example.com
    document_root: /srv/www/example

  - server_name: api.example.com
    document_root: /srv/www/api

  - server_name: admin.example.com
    document_root: /srv/www/admin
```

A questo punto la role `nginx` non contiene alcun riferimento a domini specifici: legge `nginx_virtualhosts` e crea un virtual host per ogni elemento della lista.

## Variante: virtual host diversi per ogni server

Invece di `group_vars`, usare `host_vars`:

```
host_vars/
├── web01.yml
└── web02.yml
```

**host_vars/web01.yml**

```yaml
nginx_virtualhosts:
  - server_name: www.example.com
    document_root: /srv/www/example
```

**host_vars/web02.yml**

```yaml
nginx_virtualhosts:
  - server_name: api.example.com
    document_root: /srv/www/api

  - server_name: admin.example.com
    document_root: /srv/www/admin
```

Stesso playbook, stessa role — macchine diverse configurate in modo diverso, semplicemente perché Ansible carica le variabili specifiche dell'host. Punto di forza del modello inventory + group_vars/host_vars + roles.
