---
title: "ADR-0037: CrowdSec, blocco al bordo con più LAPI"
parent: Decisioni (ADR)
nav_order: 37
---

# ADR-0037: CrowdSec, blocco al bordo con più LAPI

- **Stato:** Accettata
- **Data:** 2026-12-16

## Contesto

CrowdSec è distribuito ([ADR-0025](0025-sicurezza-dati-minori.md)): **rileva** gli attacchi
leggendo i log vicino a chi li genera (gli application server) e **blocca** gli indirizzi
ostili al **bordo**, sul reverse proxy ([ADR-0024](0024-architettura-di-rete.md)).

Ogni application server — demo, scuola, famiglia — ha la propria **Local API (LAPI)** CrowdSec
in *enforce*: così blocca localmente anche ciò che non passa dal proxy (per esempio un accesso
dalla rete interna) e non dipende da un unico nodo centrale. Questa è la scelta già presa per
l'assetto senza la vecchia LAPI centralizzata.

Il problema: il `crowdsec-firewall-bouncer` sul proxy legge le decisioni da **una sola** LAPI
(`api_url`). Con più application server, ciascuno con la sua LAPI, il bouncer di bordo deve
applicare le decisioni di **tutte**. Oggi non lo fa: resta collegato a una sola LAPI (e, al
first-boot dell'ISO, se non gliene viene indicata nessuna, non deve partire — corretto in
`ansible-eduwisp-proxy`, così non va in *crash-loop*).

## Opzioni considerate

### A. Una LAPI condivisa, ospitata sul proxy
Il proxy ospita l'unica LAPI; gli agenti di demo/scuola/famiglia e del proxy le inviano gli
allarmi; tutti i bouncer (di bordo e locali sugli app server) leggono da lì.

- **Pro:** nativo, semplice, un solo punto da configurare; scala a molti server senza modifiche.
- **Contro:** **cambia** la decisione «LAPI locale su ogni server». Gli app server dipendono dalla
  LAPI del proxy per le *nuove* decisioni (lo stato già scaricato resta). Se il proxy è
  compromesso lo è anche la LAPI — ma il proxy è già il nodo più esposto e critico del percorso
  pubblico, quindi non introduce un *nuovo* singolo punto di rottura.

### B. Un bouncer per LAPI sul proxy (scelta raccomandata)
Gli app server mantengono la **LAPI locale in enforce**. Il proxy esegue **un'istanza di
`crowdsec-firewall-bouncer` per ogni LAPI** (una verso demo, una verso famiglia, …), ciascuna con
il proprio file di configurazione e il proprio *set* nftables. Le regole di blocco sono l'unione
dei *set*.

- **Pro:** **rispetta** il modello LAPI-locale già deciso; ogni pezzo è CrowdSec standard, nessun
  componente su misura; se una LAPI è irraggiungibile le altre continuano a bloccare.
- **Contro:** N servizi e N *set* nftables sul proxy (uno per app server); la configurazione è
  ripetuta. Per 2–4 server va benissimo; con molte decine diventerebbe oneroso (ma non è il nostro
  caso).

### C. Sincronizzazione delle decisioni (scartata)
Un processo periodico che copia le decisioni dalle LAPI locali a una LAPI del proxy
(`cscli decisions list/import`). Su misura, fragile, con ritardo di propagazione. Scartata.

## Decisione

Si adotta l'**opzione B**: sul proxy **un bouncer per ogni LAPI** degli application server,
ciascuno con configurazione e *set* nftables dedicati; il blocco al bordo è l'unione dei *set*.
Gli application server restano con la **LAPI locale in enforce**. Così il rilevamento resta vicino
ai log, il blocco resta al bordo e nessun nodo centrale aggiuntivo viene introdotto.

### Realizzazione nei ruoli

- `ansible-eduwisp-proxy`: una lista `eduwisp_rp_crowdsec_lapis` (per ciascuna: nome, `url`,
  `bouncer_key`). Il ruolo installa `crowdsec-firewall-bouncer` e genera un'istanza per voce
  (unit systemd *templated*, file di configurazione e *set* nftables distinti, nomi derivati dal
  nome della LAPI). Con lista vuota il bouncer non parte (comportamento attuale). La chiave di
  ciascuna LAPI si ottiene sull'app server con `cscli bouncers add` e si consegna al proxy
  (pannello di gestione o Ansible), mai in chiaro nei repository.
- `ansible-eduwisp`: con `eduwisp_crowdsec_lapi_edge` la LAPI locale ascolta anche sulla LAN e il
  firewall apre la porta 8080 **solo** agli indirizzi del reverse proxy (`eduwisp_proxy_addresses`),
  mai su Internet; la chiave del bouncer di bordo si registra con `eduwisp_crowdsec_register_bouncers`.
  L'agente locale continua a parlare con la LAPI su 127.0.0.1.
- Firewall di proxy e app server: niente `flush ruleset` e ricarica invece di riavvio, perché
  le tabelle dei bouncer (e di fail2ban) non devono sparire a ogni cambio di regole.
- Pannello di gestione (scheda Proxy): elenca le LAPI collegate e lo stato di ciascun bouncer
  (collegato / fermo), coerente con [ADR-0033](0033-pannello-web-di-gestione.md); nessun dato
  personale, solo URL e stato.

## Conseguenze

- Il blocco al bordo copre le minacce viste da **tutti** gli application server, non solo da uno.
- Se una LAPI è giù, le altre continuano a far bloccare il proxy; l'app server interessato resta
  comunque protetto dal proprio *enforce* locale e da nftables/fail2ban.
- La LAPI di ogni server non è mai esposta su Internet: è raggiungibile dal proxy solo sulla LAN.
- Resta valida la difesa in profondità: anche senza CrowdSec, proxy e server hanno nftables,
  fail2ban e Monit.
