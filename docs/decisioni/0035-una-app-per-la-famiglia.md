---
title: "ADR-0035: Una sola app per la famiglia, pensata per la vita di tutti i giorni"
parent: Decisioni (ADR)
nav_order: 35
---

# ADR-0035: Una sola app per la famiglia, pensata per la vita di tutti i giorni

- **Stato:** Accettata (Michele Salerno, 2026-12-09)
- **Data:** 2026-12-09

## Contesto

Il genitore incontra EduWISP da due parti: la **scuola** (tablet della scuola, richieste di app, [ADR-0022](0022-app-mobili.md)) e il **controllo familiare** sui dispositivi personali del figlio ([ADR-0024](0024-controllo-familiare-completo.md)). Le due parti restano progetti distinti, con server, database e account separati ([ADR-0031](0031-scuola-e-famiglia-distinti.md)).

L'app **EduWISP Famiglia** contiene già entrambe le parti, ma una prova completa su dispositivi veri (9 dicembre 2026: tablet Android 7 tolto e ricollegato come farebbe una famiglia, PC Windows, telefono del genitore) ha mostrato che alcuni passaggi funzionano solo per chi conosce il progetto:

- l'app chiede **prima l'accesso alla scuola**: una famiglia la cui scuola non usa EduWISP, o che vuole solo il controllo familiare, non ha una strada naturale;
- servono **due account e indirizzi da scrivere a mano**;
- il **codice di collegamento** scritto a mano non porta con sé l'indirizzo del server: il dispositivo del figlio usa quello predefinito e il collegamento fallisce **senza nessun messaggio**;
- **togliere il controllo** da un dispositivo, o un dispositivo dall'elenco, non chiede impronta o PIN, mentre autorizzare un aggiornamento sì;
- restano scritte vecchie («si spegne alle 18:24», «aggiornamento autorizzato») giorni dopo;
- su Windows, Linux e Mac alcune operazioni passano ancora da comandi nel terminale;
- le prove con dispositivi installati in modo diverso da quello delle famiglie (per esempio con una chiave di prova) non dicono cosa succede davvero.

## Decisione

1. **Una sola app per i genitori:** EduWISP Famiglia, con due parti, **Scuola** e **Controllo familiare**. Il genitore non installa altro sul proprio telefono. Le app sui dispositivi del figlio e l'app del personale della scuola restano separate, perché le usano altre persone.
2. **Le due parti sono indipendenti.** Al primo avvio l'app chiede cosa usare: scuola, controllo familiare o entrambi, in qualsiasi ordine. Una parte si aggiunge o si toglie dalle impostazioni senza toccare l'altra. Se un server non risponde, l'altra parte funziona lo stesso.
3. **Account senza indirizzi da scrivere.** «Attiva il controllo familiare» crea l'account sul server della famiglia dall'app. Se la scuola mette a disposizione un server della famiglia, il server della scuola pubblica **solo il suo indirizzo**, un'informazione pubblica e uguale per tutti; l'app lo propone da sola. La scuola **non sa** chi lo attiva (ADR-0031, punto 3).
4. **L'intreccio tra studente e figlio lo fa il genitore, sul suo telefono** (ADR-0031, punto 6). Per esempio «Miky a scuola è Miky a casa»: il controllo familiare riceve l'orario delle lezioni **della classe**, chiesto per l'intera scuola e mai per un singolo studente, e può applicare regole proprie in quelle ore. Dalla famiglia alla scuola non passa nulla, mai posizione, mappe o uso dei dispositivi (ADR-0024, punto 8).
5. **Collegare un dispositivo senza errori possibili.** Il QR e il codice portano anche l'indirizzo del server: il codice scritto a mano funziona come il QR. Se il collegamento non riesce, il dispositivo del figlio dice perché, con parole semplici.
6. **Le azioni che tolgono protezione chiedono impronta o PIN del genitore:** consentire di togliere l'app, togliere un dispositivo dall'elenco, smettere di seguire un figlio, autorizzare un aggiornamento.
7. **Lo stato mostrato è sempre vero.** Richieste e avvisi scaduti o già eseguiti spariscono: uno spegnimento non avvenuto scade, un aggiornamento installato non resta come «autorizzato».
8. **Tutto si fa dalle app, mai da comandi.** Installare, collegare, aggiornare e togliere il controllo su telefono, tablet, Windows, Linux e Mac si fa con le app e i pulsanti, guidati dall'app del genitore («Aggiungi un dispositivo»). I comandi restano solo per chi sviluppa.
9. **Le prove si fanno come una famiglia vera:** app scaricate dalle release firmate, collegamento con QR o codice, nessuna scorciatoia di sviluppo sui dispositivi di prova. Un difetto trovato così vale più di un test superato in laboratorio.

## Conseguenze

- Server della scuola: un campo pubblico con l'indirizzo del server della famiglia, se c'è, e un'API dell'orario per classe, senza dati personali.
- Server della famiglia: creazione dell'account dall'app, con verifica in due passaggi come oggi ([ADR-0025](0025-sicurezza-e-protezione-dei-dati.md)).
- App Famiglia: primo avvio con la scelta delle parti, conferma con impronta o PIN sulle azioni del punto 6, pulizia dello stato, «Aggiungi un dispositivo» per tutti i sistemi.
- App del figlio (Android, Windows, Linux, Mac): codice che contiene il server, errori spiegati, installazione e collegamento senza terminale.
- La scoperta automatica tra server sulla stessa rete di gestione e l'ospitare a scuola il server della famiglia restano legati alla cifratura da capo a capo ([ADR-0032](0032-cifratura-da-capo-a-capo.md)) e si decideranno a parte.
- Anche l'interfaccia della scuola va resa adatta a chi non è esperto: sarà un'ADR a sé.

## Alternative considerate

- **Due app per i genitori**, una per la scuola e una per il controllo familiare: scartata, è quello che il genitore non vuole.
- **Sincronizzazione automatica tra il server della scuola e quello della famiglia:** scartata per ora. Farebbe sapere alla scuola quali famiglie usano il controllo familiare, contro l'ADR-0031.
