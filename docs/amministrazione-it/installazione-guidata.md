---
title: Installazione guidata
parent: Amministrazione IT
nav_order: 3
---

# Installazione guidata

Si avvia la macchina dalla ISO di EduWISP. Se non trova una
[chiavetta delle risposte](installazione-automatica.md), l'installatore fa le domande una pagina
alla volta. Si può fare tutto da tastiera: **Tab** passa al campo successivo, **Invio** va avanti.

## Le pagine

1. **Benvenuto:** la tastiera. Italiana, se non la cambi.
2. **Componenti:** cosa diventa questa macchina. Scuola e Famiglia possono stare insieme, mentre
   Proxy e Backup vanno da soli.
3. **Disco:** il disco da usare, che verrà cancellato.
4. **Rete:** indirizzo IP con la maschera, gateway, DNS. L'IPv6 è facoltativo. Per il proxy c'è
   anche l'indirizzo pubblico (WAN).
5. **Server:** il nome della macchina e i domini dei siti. Poi come si raggiunge da Internet, se
   con un IP pubblico o dietro il proxy, e il certificato HTTPS. Per il proxy, l'elenco dei siti da
   pubblicare.
6. **Accesso:** la rete di amministrazione, l'unica da cui si entra in SSH e nel pannello, e la porta
   SSH. Poi come si aprono i dati cifrati all'avvio.
7. **Amministratore:** email, nome utente e password EduWISP, e la password di root. Tutte e due
   almeno di 12 caratteri, e diverse tra loro.
8. **Riepilogo:** controlla tutto, conferma che il disco si può cancellare e parte l'installazione.
9. **Codice dei dati:** vedi sotto.

## Il codice dei dati

Alla fine l'installatore mostra il **codice dei dati**, cinque gruppi di cinque caratteri.
**Scrivilo e conservalo fuori dal server:** serve ad aprire i dati quando l'apertura automatica non
funziona, e se lo perdi perdi i dati. Per controllo, l'installatore chiede di scriverne le ultime
cinque lettere. Poi si toglie la ISO e si riavvia.

## L'apertura dei dati all'avvio

Il sistema non è cifrato e si avvia sempre da solo. I dati delle famiglie (database, chiavi,
certificato, log) stanno invece in una parte cifrata, che si apre in uno di questi modi:

| Modo | Come | Limiti |
|---|---|---|
| **TPM** | La chiave è legata al TPM di questo server | Protegge il disco portato via da solo, non il server intero |
| **Tang** | Un servizio Tang su un'altra macchina della rete interna | Serve un'altra macchina accesa, mai esposta a Internet |
| **A mano** | `eduwisp-data` con il codice dei dati, anche via SSH | Un intervento a ogni avvio |

Se l'apertura automatica non riesce, i servizi di EduWISP non partono finché non scrivi
`eduwisp-data` con il codice.

## Il primo avvio

Al primo avvio il server installa da solo i suoi componenti, in circa 10 minuti. Sulla console si
vede l'avanzamento. Alla fine compaiono l'indirizzo del server, l'impronta della chiave SSH e
l'indirizzo del pannello di gestione.

## Il primo accesso

Hai **24 ore**. Dal tuo PC, nella rete di amministrazione:

```
ssh -p PORTA root@IP
```

1. Confronta l'impronta del server con quella sulla console.
2. Entra con la password di root scelta nell'installatore. Resta quella: non c'è un cambio
   obbligatorio.
3. Incolla la tua chiave SSH pubblica, oppure scrivi `github:UTENTE`.
4. Prova la chiave da una seconda finestra.

Da quel momento SSH accetta solo la chiave. Se le 24 ore sono passate, dalla console scrivi
`eduwisp-start-config riapri`.

## Le credenziali

Codice dei dati e passphrase dei backup stanno in `/root/EDUWISP-CREDENZIALI-<tipo>.txt`, per
esempio `EDUWISP-CREDENZIALI-scuola-famiglia.txt`. Il file è dentro la parte cifrata. Copialo fuori
dal server, conservalo al sicuro, poi cancellalo:

```
shred -u /root/EDUWISP-CREDENZIALI-*.txt
```

## Il pannello di gestione

Il pannello è su `https://IP:9443`, raggiungibile solo dalla rete di amministrazione. Si entra con
l'utente `admin` e la password di root. Mostra lo stato del server: dati cifrati, dischi, backup,
certificato, aggiornamenti e servizi. La verifica in due passaggi è facoltativa e si attiva dalla
scheda **Sicurezza**.

## Il certificato

All'inizio il certificato dei siti è autofirmato: il browser avvisa e **le app non si collegano**.
Bisogna mettere un certificato valido in `/etc/ssl/eduwisp/`, con i file `sito.pem` e `sito.key`.
Oppure scegliere Let's Encrypt già nell'installatore.
