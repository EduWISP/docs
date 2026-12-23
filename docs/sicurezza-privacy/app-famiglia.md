---
title: Informativa dell'app EduWISP Famiglia
parent: Sicurezza e privacy
nav_order: 6
---

# Informativa privacy dell'app «EduWISP Famiglia»

*Ultimo aggiornamento: 30 novembre 2026.* 🇬🇧 [English](/docs/en/security-privacy/app-family/)

L'app **EduWISP Famiglia** (`org.eduwisp.famiglia`) è un software libero (licenza AGPL-3.0-or-later) del progetto EduWISP per genitori e tutori degli studenti. Codice sorgente: <https://github.com/EduWISP/eduwisp-app-famiglia>.

## Chi tratta i dati

L'app si collega **al server EduWISP della scuola**, che indichi al primo accesso. I dati che vedi sui tuoi figli (classe, tablet della scuola, app consentite, richieste di app) sono trattati dall'**istituto scolastico**, che ne è titolare: per l'informativa completa e per esercitare i tuoi diritti rivolgiti all'istituto. Il progetto EduWISP non riceve questi dati.

L'ambiente di prova `demo-school.eduwisp.org` contiene **solo dati inventati**.

## Cosa vedi

- **Solo i tuoi figli**, con gli stessi permessi del portale web della scuola.
- Dalla **maggiore età** vedi i dati di tuo figlio solo se lo consente dal suo tablet; altrimenti vedi soltanto che è maggiorenne ([ADR-0018](../decisioni/0018-interfaccia-per-ruoli.md)).

## Quali dati usa l'app

| Dato | Dove | Perché |
|---|---|---|
| Indirizzo del server della scuola | sul telefono | per collegarsi |
| Nome utente e password | inviati solo al server della scuola, via HTTPS, al momento dell'accesso; **la password non viene salvata** | per accedere |
| Token di accesso | sul telefono, **cifrato** con il Keystore di Android; sul server solo la sua impronta | per restare collegati (30 giorni, revocabile) |
| Nome del modello del telefono | inviato al server della scuola | per riconoscere il telefono nell'elenco degli accessi |
| Parere sulle richieste di app, con la motivazione | inviato al server della scuola | per il parere della famiglia: resta registrato ed è visibile a docenti, coordinatore e dirigente ([ADR-0021](../decisioni/0021-richieste-di-app.md)) |
| Ruolo scelto, numero di richieste che aspettano un parere | sul telefono | per il menu e per le notifiche |

L'app **non salva dati dei figli** sul telefono: li chiede al server ogni volta. Le notifiche indicano solo **quante** richieste aspettano il tuo parere, senza nomi.

## Controllo familiare (facoltativo)

Se lo scegli, l'app segue anche il **telefono personale di tuo figlio minorenne**, su cui va installata l'app «EduWISP Controllo familiare» ([ADR-0024](../decisioni/0024-controllo-familiare-completo.md)). È uno strumento per **genitori e tutori di figli minorenni**: non va usato per controllare altre persone.

**Chi tratta i dati.** Questi dati **non sono della scuola**: stanno su un server del controllo familiare separato da quello dell'istituto, e la scuola non vede mai posizione, mappe o uso del telefono personale. Li trattano i genitori, che hanno scelto il controllo per la cura del figlio. Nell'ambiente di prova `demo-school.eduwisp.org` il controllo familiare sta sulla stessa installazione, con **soli dati inventati**.

| Dato | Dove | Perché |
|---|---|---|
| Nome del figlio e, se vuoi, data di nascita | inviati al server del controllo familiare | riconoscere il figlio; la data serve solo per i 18 anni |
| Regole, pause, risposte alle richieste di tempo extra, permesso di togliere l'app | inviati al server | applicarle sul telefono del figlio |
| Codici di collegamento e di invito | creati dal server, mostrati sul tuo telefono | collegare il telefono del figlio, aggiungere l'altro genitore |
| Ultima posizione, uso delle app, avvisi, richieste del figlio | **mostrati, non salvati** sul tuo telefono | seguire il figlio |

- **La posizione non è nascosta al figlio**: sul suo telefono una notifica sempre visibile dice che il controllo è attivo e chi vede la posizione. Si vede solo **l'ultima** posizione, nessuno storico. Dai 18 anni il ragazzo decide se condividerla.
- Le tessere della **mappa** (OpenStreetMap) arrivano dal server del controllo familiare, non da servizi esterni: nessun altro sa quale zona stai guardando. «Apri in un'app di mappe» passa la posizione all'app che scegli tu sul tuo telefono.
- I due genitori vedono le stesse cose; il secondo si aggiunge con un codice di invito, e gli altri familiari ricevono un avviso.
- **Cancellazione**: «Togli dall'elenco» cancella i dati di un telefono; «Smetti di seguire» toglie te; se eri l'ultimo familiare, si cancellano il figlio e tutti i suoi dati.

## Sicurezza dell'account e del telefono ([ADR-0025](../decisioni/0025-sicurezza-dati-minori.md))

- **Verifica in due passaggi**: oltre alla password, un codice dell'app di autenticazione che scegli tu (per esempio Aegis o FreeOTP). È **obbligatoria per il controllo familiare**. Il segreto sta nella tua app di autenticazione e, cifrato, sul server; i 10 codici di recupero servono se perdi il telefono.
- Il controllo familiare si apre solo con **impronta, volto o PIN del telefono**, e solo se il telefono ha un blocco schermo.
- Le schermate con posizione, codici e segreti **non finiscono in screenshot** né nell'anteprima delle app recenti.
- L'app usa solo le autorità di certificazione di sistema; per i server del progetto le chiavi delle radici sono fissate.

## Cosa l'app non fa

- Non usa la posizione, la fotocamera, il microfono, i contatti o i file del **tuo** telefono.
- Non contiene pubblicità, statistiche, tracciamento o servizi di terzi (niente Firebase né Google Play Services).
- Non condivide dati con nessuno oltre al server della scuola.
- Non fa backup nel cloud né trasferimenti ad altri dispositivi.
- Non controlla nulla di nascosto: il controllo familiare è facoltativo, separato dalla scuola e sempre visibile al figlio.

## Sicurezza e conservazione

Tutte le comunicazioni usano HTTPS. Uscendo dall'app il token viene **revocato** sul server; disinstallando l'app i dati sul telefono vengono cancellati. Sul server, la conservazione segue le regole dell'istituto ([quadro normativo](quadro-normativo.md)).

## Cancellazione dei dati

L'app **EduWISP Famiglia** non crea account: l'account lo crea e lo gestisce la **scuola**.

1. **Dati sul telefono**: premi **Esci** nell'app (il token viene revocato anche sul server) oppure disinstalla l'app. Indirizzo del server, token e preferenze vengono cancellati subito.
2. **Dati sul server della scuola** (account, elenco degli accessi, pareri sulle richieste di app): chiedi la cancellazione alla scuola, cioè alla segreteria o al responsabile della protezione dei dati (art. 17 GDPR).
3. La scuola cancella l'account e gli accessi. I pareri sulle richieste di app restano conservati per il tempo previsto dalle sue regole sui registri scolastici, poi vengono cancellati.

Il progetto EduWISP non conserva dati degli utenti dell'app e non può cancellarli al posto della scuola.

## Contatti

Progetto EduWISP: <https://eduwisp.org> · [gruppo di discussione](https://groups.google.com/g/eduwisp-sviluppo). Per i dati trattati dalla scuola: la scuola e il suo responsabile della protezione dei dati.
