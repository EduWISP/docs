---
title: Deployment e hosting
parent: Architettura
nav_order: 3
---

# Deployment e hosting — visione concettuale

## Requisito

Vedi [ADR-0004](../decisioni/0004-debian-13-server.md) e [ADR-0005](../decisioni/0005-cloud-first-self-hostable.md).

Debian GNU/Linux 13 (Trixie) è il sistema operativo di riferimento per il server.

## Modelli

### Cloud hosted
Un'organizzazione o un fornitore ospita il servizio su infrastruttura cloud. Devono essere definiti responsabilità, localizzazione dei dati (UE), backup, disponibilità e accordi privacy. Le offerte per le scuole statali devono rispettare i requisiti di qualificazione cloud per la PA.

### Self-hosted
Un istituto, una rete di scuole o un soggetto incaricato gestisce autonomamente l'infrastruttura. La documentazione futura dovrà descrivere dimensionamento, aggiornamenti, backup, monitoraggio e ripristino.

## Architettura del server

Componenti, backup, aggiornamenti, monitoraggio e dimensionamento sono descritti in [Architettura del server](server.md) ([ADR-0016](../decisioni/0016-architettura-del-server.md)).

## Scelte non ancora definite

- runtime e framework;
- database;
- code e processi asincroni;
- reverse proxy;
- containerizzazione o installazione nativa;
- alta affidabilità;
- backup e disaster recovery;
- metriche e logging.

## Ordine di installazione

I componenti EduWISP (server applicativi di scuola e famiglia, proxy di bordo, server di backup) si installano dalla ISO unica scegliendoli all'avvio. Ogni macchina è autonoma: il filtro anti-attacchi (CrowdSec) ha la propria API locale su ogni server applicativo e il bouncer sul proxy preleva le decisioni da quelle API.

### Una sola macchina (all-in-one)

Se tutti i componenti stanno sulla stessa macchina (per esempio la demo), non c'è un ordine: si scelgono i componenti nell'installatore e il primo avvio li configura insieme.

### Più macchine (distribuito)

Quando i componenti stanno su macchine diverse, l'ordine conta perché dipendono l'uno dall'altro:

1. **DNS e indirizzo pubblico** (prerequisito). I domini dei siti devono già risolvere verso l'indirizzo pubblico del proxy. La zona `eduwisp.org` è dinamica con DNSSEC (si aggiornano i record via `nsupdate`, vedi [Architettura del server](server.md)).
2. **Backup.** Non ha dipendenze in ingresso: installarlo per primo lo rende pronto a ricevere gli archivi Borg in sola aggiunta quando i server applicativi partiranno. Mai esposto a Internet.
3. **Server applicativi** (prima la scuola, poi la famiglia). Avviano l'API locale di CrowdSec in `enforce`, si configurano per inviare i backup al server di backup e partono con un **certificato autofirmato** provvisorio. Il pannello di gestione è su `https://IP:9443`, raggiungibile solo dalla rete di amministrazione.
4. **Proxy** (bordo). Pubblica i server via SNI in passthrough (il TLS termina sui server applicativi, non sul proxy — vedi ADR-0030), quindi deve conoscere i server applicativi già attivi; il bouncer si registra sulle loro API di CrowdSec. Da qui l'indirizzo pubblico instrada il traffico.
5. **Certificati pubblici.** Con proxy e DNS attivi, dal pannello di gestione ogni server applicativo passa dal certificato autofirmato a **Let's Encrypt**: verifica HTTP-01 (attraverso il proxy) oppure DNS-01 (via la zona `eduwisp.org`).

In sintesi: **DNS → Backup → Applicativi → Proxy → Certificati.**

Verifiche rapide a fine sequenza:

- ogni server applicativo risponde in HTTPS con certificato valido sul proprio dominio;
- il pannello `https://IP:9443` è raggiungibile solo dalla rete di amministrazione;
- sul proxy il bouncer di CrowdSec è attivo e collegato alle API dei server applicativi;
- il primo backup Borg verso il server di backup è andato a buon fine.

## Principio

Cloud-first descrive una priorità progettuale e un'esperienza di gestione; non significa dipendenza obbligatoria da un cloud proprietario. L'architettura deve restare portabile e documentata.
