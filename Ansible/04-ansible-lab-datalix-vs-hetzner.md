# Laboratorio Ansible — Datalix vs Hetzner

## Contesto

Profilo: sviluppatore Django/PostgreSQL, sistemista Linux, VMware, Docker, monitoraggio. Obiettivo: laboratorio per imparare Ansible in profondità, non solo eseguire playbook già fatti.

Criterio di scelta: non il costo della fattura, ma il tipo di laboratorio che si vuole costruire.

## Confronto opzioni

### Opzione A — 3 VPS su Datalix (laboratorio puro)

Scelta più razionale per imparare Ansible da zero.

```
ansible-controller
        |
        |
  +-----+-----+-----+
  |           |     |
web01       db01  monitor01
```

Ruoli:

```
roles/
├── common/
├── docker/
├── nginx/
├── postgresql/
├── node_exporter/
├── prometheus/
└── grafana/
```

Esercizi possibili:
- installazione pacchetti
- utenti e gruppi
- SSH hardening
- firewall
- Docker Engine
- docker compose
- Nginx reverse proxy
- certificati Let's Encrypt
- PostgreSQL streaming replication
- backup
- monitoring
- aggiornamenti rolling

Dimensionamento VPS sufficiente per questo scopo:
- 1-2 CPU
- 2-4 GB RAM
- 20-40 GB disco

### Opzione B — 3 VPS Hetzner

Scelta ottima tecnicamente, non solo per il prezzo. Hetzner è molto usato in ambito DevOps per API, provisioning rapido, buon rapporto prezzo/prestazioni. La serie CX è pensata per sviluppo, testing, piccoli servizi web, ambienti di laboratorio.

Vantaggi oltre al costo:
- snapshot
- firewall cloud
- API
- reti private
- floating IP
- integrazione Terraform/Ansible

Svantaggio: per un laboratorio che si distrugge e ricrea più volte al giorno, si paga capacità non sfruttata.

## Architettura scelta: controller locale + nodi cloud

Non creare una VPS dedicata solo al controller Ansible. Usare il PC Linux locale come controller.

```
Ubuntu Studio
      |
      |
 ansible-playbook
      |
      +---- Datalix web01
      |
      +---- Datalix db01
      |
      +---- Datalix monitor01
```

Il controller non deve restare sempre acceso:

```bash
ansible-playbook -i inventory.ini site.yml
```

## Struttura del laboratorio (3 nodi)

### Nodo 1 — web01

```
nginx
docker
django
certbot
node_exporter
```

### Nodo 2 — db01

```
postgresql
timescaledb
pgbackrest
node_exporter
```

### Nodo 3 — monitor01

```
prometheus
grafana
alertmanager
cadvisor
loki
```

Questa struttura replica in modo realistico quanto già studiato in precedenza (Docker, monitoring, PostgreSQL).

## Roadmap: dove inserire AWX

Non subito. Prima consolidare le basi Ansible:

```
ansible-playbook
inventory
roles
templates
handlers
vault
tags
```

Solo dopo, aggiungere AWX:

```
AWX
 |
 +-- Job Template
 +-- Credentials
 +-- Surveys
 +-- Workflow
 +-- Scheduling
```

Installazione possibile su monitor01 oppure in Docker sul PC locale.
