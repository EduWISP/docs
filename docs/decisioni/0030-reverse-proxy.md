---
title: "ADR-0030: Reverse proxy davanti ai server"
parent: Decisioni (ADR)
nav_order: 30
---

# ADR-0030: Reverse proxy davanti ai server

- **Stato:** Accettata (in produzione dal 3 dicembre 2026 sul proxy, oggi la VM 118 rifatta dalla ISO v1.2.1; esteso da [ADR-0037](0037-crowdsec-blocco-al-bordo-multi-lapi.md) per CrowdSec)
- **Data:** 2026-12-03

## Contesto

Il controllo familiare va su un server separato da quello della scuola ([ADR-0024](0024-controllo-familiare-completo.md)), ma c'è un solo indirizzo IPv4 pubblico. Serve un punto d'ingresso comune che non unisca di nuovo i dati.

## Decisione

1. **Un container dedicato** con Debian 13 tiene l'indirizzo pubblico, installato con il nuovo repository `ansible-eduwisp-proxy`.
2. **TLS passante:** il proxy legge solo il nome del sito (SNI) e inoltra la connessione cifrata. I certificati restano sui server: il proxy non può leggere posizione o uso dei telefoni.
3. **Nessun registro degli accessi** sul proxy: indirizzi IP e orari direbbero dove sono i figli.
4. **Protocollo PROXY** verso una porta riservata dei server (8443), aperta solo all'indirizzo del proxy: così restano validi i limiti sui tentativi.
5. **Il server di backup non è mai pubblicato:** resta sulla rete interna.
6. SSH solo dalle reti di amministrazione; il proxy non instrada verso la rete interna.

## Alternative considerate

- **TLS terminato sul proxy:** più controlli possibili, ma un solo punto leggerebbe i dati della scuola e delle famiglie.
- **Porte diverse sullo stesso IP:** spesso bloccate dalle reti di scuole e operatori.

## Conseguenze

- Se il proxy si ferma, si fermano tutti i siti: Monit avvisa.
- I blocchi di fail2ban per le richieste web non hanno effetto sul server, perché il firewall vede solo il proxy. Restano i limiti di nginx.
- I server perdono l'IP pubblico: per uscire usano il gateway interno.
