# Ansible — Struttura base di playbook e ruoli

## Struttura minima

```
inventory.ini
playbook.yml
roles/
└── nginx/
    ├── tasks/
    │   └── main.yml
    ├── files/
    ├── templates/
    └── vars/
        └── main.yml
```

Playbook con ruoli:

```yaml
---
- name: Configura webserver
  hosts: webservers
  become: true

  roles:
    - nginx
```

Playbook senza ruoli (task inline):

```yaml
---
- hosts: webservers
  become: true

  tasks:
    - name: Installa nginx
      ansible.builtin.apt:
        name: nginx
        state: present
```

## become

```yaml
become: true
become_user: root
become_method: sudo   # su Linux è già il default
```

## Moduli: usare sempre il FQCN

Il Fully Qualified Collection Name evita ambiguità tra moduli con nomi simili di collection diverse.

- `ansible.builtin.copy`
- `ansible.builtin.template`
- `ansible.builtin.apt`
- `ansible.builtin.systemd_service`
- `community.docker.docker_container`
- `community.general.ufw`
- `kubernetes.core.k8s`

## defaults vs vars

Distinzione importante, spesso fonte di errori nei ruoli "moderni":

```
roles/
└── nginx/
    ├── defaults/
    │   └── main.yml
    └── vars/
        └── main.yml
```

**`defaults/main.yml`** — valori di default, pensati per essere sovrascritti facilmente dall'utente del ruolo (bassa precedenza).

```yaml
nginx_port: 80
```

**`vars/main.yml`** — valori "interni" del ruolo, difficili da sovrascrivere (alta precedenza), pensati per essere modificati raramente.

```yaml
nginx_package: nginx
nginx_service_name: nginx
```

Molti ruoli pubblici non hanno nemmeno la directory `vars/`.

## files

File copiati così come sono, senza elaborazione:

```
roles/
└── nginx/
    └── files/
        └── index.html
```

```yaml
- name: Copia index
  ansible.builtin.copy:
    src: index.html
    dest: /var/www/html/index.html
```

Nota: nel task si scrive solo `index.html`, non `files/index.html` — il path `files/` è implicito.

## templates

File Jinja2 (`.j2`), elaborati prima di essere scritti a destinazione:

```
templates/nginx.conf.j2
```

```yaml
- name: Template nginx
  ansible.builtin.template:
    src: nginx.conf.j2
    dest: /etc/nginx/nginx.conf
```

Nel template:

```
listen {{ nginx_port }};
```

## Struttura completa di un ruolo

```
roles/
└── nginx/
    ├── defaults/
    │   └── main.yml
    ├── files/
    ├── handlers/
    │   └── main.yml
    ├── meta/
    │   └── main.yml
    ├── tasks/
    │   └── main.yml
    ├── templates/
    ├── vars/
    │   └── main.yml
    └── README.md
```

### handlers

Task eseguiti solo quando notificati da un altro task che ha effettivamente cambiato qualcosa (idempotenza + efficienza):

```yaml
# handlers/main.yml
- name: Restart nginx
  ansible.builtin.systemd_service:
    name: nginx
    state: restarted
```

```yaml
# tasks/main.yml
- name: Copia configurazione
  ansible.builtin.template:
    src: nginx.conf.j2
    dest: /etc/nginx/nginx.conf
  notify:
    - Restart nginx
```

### meta

Dichiara dipendenze da altri ruoli e metadati (autore, piattaforme supportate), rilevante soprattutto per la pubblicazione su Ansible Galaxy.

## Struttura di un progetto completo

```
ansible/
├── inventory.ini
├── playbook.yml
├── group_vars/
│   ├── all.yml
│   ├── webservers.yml
│   └── dbservers.yml
├── host_vars/
│   ├── web01.yml
│   └── db01.yml
└── roles/
    ├── common/
    ├── nginx/
    ├── postgresql/
    └── docker/
```

`group_vars` e `host_vars` permettono di definire variabili rispettivamente per un intero gruppo o per un singolo host, senza inserirle nei ruoli — questo è ciò che rende un ruolo riutilizzabile.

## Punti chiave da ricordare

1. `defaults/main.yml` per i valori configurabili dall'utente del ruolo; `vars/main.yml` per le variabili interne, da modificare raramente.
2. `handlers/main.yml` per eseguire azioni (es. restart di un servizio) solo quando un task ha effettivamente modificato qualcosa.
