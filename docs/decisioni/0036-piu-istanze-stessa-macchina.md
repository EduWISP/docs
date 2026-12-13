---
title: "ADR-0036: Più istanze EduWISP sulla stessa macchina"
parent: Decisioni (ADR)
nav_order: 36
---

# ADR-0036: Più istanze EduWISP sulla stessa macchina

- **Stato:** Accettata (Michele Salerno, 2026-12-13)
- **Data:** 2026-12-13

## Contesto

Scuola e famiglia restano progetti distinti, con server, database e account separati
([ADR-0031](0031-scuola-e-famiglia-distinti.md)). Finora questo si traduceva in **macchine
separate** o in una demo che mescola tutto. Vogliamo però poter offrire anche un
**all-in-one**: scuola **e** famiglia sulla **stessa** VM, ma su **domini e database
separati**, così una scuola piccola (o una prova) non ha bisogno di due macchine, pur
restando due installazioni indipendenti.

Serve anche per la **ISO unica** (una sola immagine con selettore dei componenti —
Scuola, Famiglia, Proxy, Backup): la combinazione «Scuola + Famiglia» su una VM è
esattamente il caso di due istanze sulla stessa macchina.

Oggi il ruolo `ansible-eduwisp` dà per scontato un unico nome fisso `eduwisp` per utente,
cartelle, database, unità systemd, socket e file di nginx/monit. Due istanze si
calpesterebbero a vicenda.

## Decisione

### 1. Una variabile d'istanza

Il ruolo introduce `eduwisp_instance` (predefinita `eduwisp`). Da essa derivano tutte le
risorse, così due istanze non entrano mai in conflitto:

| Risorsa | Valore |
|---|---|
| Utente di sistema | `{{ eduwisp_instance }}` |
| Home / progetto / venv | `/opt/{{ eduwisp_instance }}` |
| Database | `{{ eduwisp_instance }}` |
| Config, stato, run | `/etc/{{ eduwisp_instance }}`, `/var/lib/{{ eduwisp_instance }}`, `/run/{{ eduwisp_instance }}` |
| Servizio applicativo | `{{ eduwisp_instance }}.service` (gunicorn) |
| Worker / beat Celery | `{{ eduwisp_instance }}-worker`, `{{ eduwisp_instance }}-beat` |
| Backup | `{{ eduwisp_instance }}-backup`, `-verify` |
| Sito nginx | `{{ eduwisp_instance }}.conf` |
| Controlli monit | `/etc/monit/conf.d/{{ eduwisp_instance }}` |

Con il valore predefinito `eduwisp` l'output reso è **identico a oggi**: l'installazione
singola non cambia.

### 2. Risorse per istanza e risorse per macchina

Non tutto va duplicato. Si distingue:

- **Per istanza** (una copia per ogni dominio/DB): progetto Django, servizio gunicorn,
  worker, beat, socket, server block nginx, controlli monit, migrazioni, job di backup del
  **suo** database e dei suoi dati.
- **Per macchina, una volta sola** (condivise): irrobustimento di base, installazione di
  nginx/valkey/monit, firewall (nftables), journald, Suricata/fail2ban/auditd,
  [CrowdSec](0025-sicurezza-dati-minori.md) e la catena di **avviso** (`eduwisp-alert@`,
  riepilogo di sicurezza). Queste restano a nome fisso `eduwisp` (sono del sistema, non di
  un'istanza) e sono idempotenti se eseguite più volte.

### 3. Modello a due play

L'all-in-one si installa con **un playbook a due play**, non includendo il ruolo due volte
nello stesso play (gli handler sono globali al play e si fonderebbero):

1. **play host** (una volta): le risorse per macchina qui sopra;
2. **play istanza**, ripetuto per ogni istanza (scuola, poi famiglia) con `eduwisp_instance`,
   dominio, moduli e database diversi: le risorse per istanza.

Una VM «solo scuola» o «solo famiglia» è semplicemente un play istanza con l'altra assente.

### 4. Dove stanno le cose (collocazione)

- **Proxy** ([reverse proxy, ADR-0030](0030-reverse-proxy.md)): sulla **stessa VM** di
  scuola e/o famiglia **oppure** su una VM dedicata. È una scelta di installazione, non un
  vincolo del ruolo.
- **Backup** ([ADR-0017](0017-server-di-backup.md)): su una
  **VM distinta**. Anche se arriva dalla stessa ISO, il Backup si installa **da solo** sulla
  sua macchina e **non è mai pubblico**. L'istanza applicativa spinge verso quell'archivio;
  l'all-in-one non ospita l'archivio sulla stessa VM esposta.

## Conseguenze

- L'installazione singola esistente (family, scuola, demo) **non cambia**: stesso utente,
  stesse unità, stessi percorsi.
- L'all-in-one diventa possibile con un playbook a due play (ne forniamo uno d'esempio), ed è
  la base della combinazione «Scuola + Famiglia» della ISO unica
  (vedi roadmap ISO, issue di consolidamento).
- Va **validato su una VM pulita** prima di finire in produzione o nella ISO: due istanze
  devono convivere senza toccarsi (utenti, DB, socket, nginx, monit, backup separati) e i
  servizi condivisi devono restare singoli.
- Il refactor del ruolo (nomi di unità e loop a dizionario per non confondere il nome del
  file template con il nome dell'unità) procede sul ramo `multi-istanza`.
