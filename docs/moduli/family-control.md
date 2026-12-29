---
title: Family Control
parent: Moduli
nav_order: 5
---

# Family Control

Un parental control **open source e gratuito**, integrato con le regole della scuola. È **facoltativo**: lo attiva solo il genitore o tutore ([ADR-0014](../decisioni/0014-family-control-facoltativo-multipiattaforma.md)).

## Due ambiti coordinati

Decisione registrata in [ADR-0002](../decisioni/0002-modello-scuola-famiglia.md).

- **Ambito scolastico:** la scuola governa la gestione istituzionale, le baseline di sicurezza e le attività didattiche sul tablet della scuola.
- **Ambito familiare:** il genitore/tutore può aggiungere regole per l'uso domestico e il tempo extrascolastico.

Le regole familiari non possono annullare la sicurezza né impedire la didattica obbligatoria.

## Dispositivi

| Dispositivo | Come | Stato |
|---|---|---|
| Tablet della scuola | Regole familiari aggiuntive applicate dal DPC EduWISP | Previsto |
| Telefoni e tablet Android della famiglia | App [`eduwisp-family-android`](https://github.com/EduWISP/eduwisp-family-android), **senza ripristino di fabbrica** ([ADR-0024](../decisioni/0024-controllo-familiare-completo.md)) | Prototipo 0.1.0 |
| PC Windows | `eduwisp-desktop-agent` | Previsto (firma: SignPath Foundation da richiedere) |
| PC macOS | `eduwisp-desktop-agent` | **In programma** (fase successiva) |
| PC Linux | `eduwisp-desktop-agent` | Previsto |
| iPhone e iPad | — | **In programma** (fase successiva: autorizzazione Apple e programma sviluppatori) |

## Funzioni

**Previste:** limiti di tempo giornalieri, fasce orarie, filtro dei contenuti web per categorie, app consentite e bloccate, riepiloghi d'uso aggregati visibili anche al figlio, richiesta di tempo extra, pausa immediata; sul telefono del figlio, posizione attuale **visibile al figlio**, senza storico e dai 18 anni solo con il suo consenso ([ADR-0024](../decisioni/0024-controllo-familiare-completo.md)). **I due genitori** seguono il figlio insieme: uno invita l'altro con un codice valido 24 ore; ognuno può smettere di seguire, nessuno può escludere l'altro, e il figlio vede sempre chi lo segue.

**La scuola non vede mai posizione, mappe e uso del telefono personale**: sono uno strumento di sicurezza dei genitori. Non compaiono nel portale, nell'amministrazione o nel «vedi come», e non restano nei registri del server. In produzione il controllo familiare gira su un'istanza separata.

**Escluse:** lettura di messaggi, chat ed email; keylogging; screenshot o registrazione dello schermo; registrazione delle chiamate; storico degli spostamenti; localizzazione nascosta al figlio.

## Pannello web del genitore

Oltre all'app Genitore c'è un pannello web, all'indirizzo `/genitore/` del server della famiglia (per esempio `https://family.eduwisp.org/genitore/`). È organizzato ad albero ([ADR-0044](../decisioni/0044-interfaccia-ad-albero.md)):

- **a sinistra** i figli e, sotto ciascuno, Dispositivi, Regole, App, Siti, Posizione e Richieste;
- **al centro** le schede del figlio scelto: riepilogo, pausa immediata (15, 30, 60 o 120 minuti), richieste di tempo da concedere o rifiutare;
- **in basso** le attività recenti di tutti i figli.

Regole di sicurezza:

- serve la **verifica in due passaggi**: senza, il pannello non si apre;
- ognuno vede **solo i propri figli**;
- la **posizione** si legge solo nella sua scheda e ogni lettura resta registrata, come nell'app;
- i tentativi di accesso sono limitati dal server web.

Nella scheda **Regole** si cambiano tempo al giorno, notte, approvazione delle app nuove e chiamate solo verso i numeri consentiti, con gli stessi controlli dell'app. Nella scheda **App** si bloccano le app e si mettono i minuti al giorno per ciascuna, dispositivo per dispositivo; nella scheda **Siti** si scelgono le categorie bloccate e i siti sempre consentiti o sempre bloccati ([ADR-0042](../decisioni/0042-filtri-web-per-eta.md)). Da maggiorenne il filtro dei siti lo decide il ragazzo.

Dal pannello si fanno anche: il **codice per collegare un nuovo dispositivo** (scheda Dispositivi, valido 15 minuti e mostrato una volta sola), i **numeri sempre consentiti** (scheda Regole: valgono per tutti i figli della famiglia, il 112 è sempre possibile) e le **richieste di aprire un sito** (scheda Siti).

![Pannello web del genitore, riepilogo di un figlio con dati di prova]({{ '/assets/images/gui/pannello-genitore.png' | relative_url }})

![Scheda App del pannello, con dati di prova]({{ '/assets/images/gui/pannello-genitore-app.png' | relative_url }})

![Scheda Siti del pannello, con dati di prova]({{ '/assets/images/gui/pannello-genitore-siti.png' | relative_url }})

## Principi

- **Scelta del genitore:** attivazione esplicita, disattivazione in ogni momento; la scuola non può imporlo.
- **Dati separati:** la scuola non vede nulla dei dispositivi della famiglia; sul tablet della scuola vede solo l'esistenza di regole familiari, non i dati d'uso.
- **Trasparenza verso il figlio:** agente visibile, regole e dati consultabili in linguaggio adatto all'età, impostazioni predefinite che crescono con l'età.
- **Nessuna copia di servizi esistenti:** EduWISP non usa nomi, marchi o interfacce di prodotti commerciali.

## Verifica della relazione

La relazione genitore/tutore-studente va verificata con una procedura definita dall'istituto (in futuro anche con SPID o CIE). Vanno gestiti deleghe, affidamento, variazioni e revoche senza esporre informazioni familiari non necessarie. Per i dispositivi solo familiari la verifica scolastica non è necessaria.

## Conflitti

Le regole non si risolvono con una semplice sovrascrittura. Ogni policy dichiara ambito, priorità, periodo, origine e motivazione. I conflitti sul tablet della scuola vengono mostrati e risolti secondo criteri documentati ([Policy Engine](../architettura/policy-engine.md)).

## Punti aperti

Titolarità dei dati, genitori separati, coinvolgimento dei figli dai 14 anni; supporto Apple in programma: vedi [ADR-0014](../decisioni/0014-family-control-facoltativo-multipiattaforma.md).
