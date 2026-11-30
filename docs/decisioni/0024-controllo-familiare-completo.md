---
title: "ADR-0024: Controllo familiare completo sul telefono del figlio"
parent: Decisioni (ADR)
nav_order: 24
---

# ADR-0024: Controllo familiare completo sul telefono del figlio

- **Stato:** Accettata (prototipo con soli dati fittizi). Prima dell'uso reale servono DPIA e parere legale sul titolare del trattamento.
- **Data:** 2026-11-29

## Contesto

L'[ADR-0014](0014-family-control-facoltativo-multipiattaforma.md) prevede un Family Control facoltativo, scelto dal genitore. Michele Salerno, responsabile del progetto, ha chiesto la versione «completa», tipo Family Link o Qustodio, anche sul **telefono personale del figlio**: controllo delle app, tempo e orari di utilizzo, blocco temporaneo e **posizione in tempo reale** che il figlio non può disattivare. L'ADR-0014 escludeva la geolocalizzazione continua (RC-005): questo ADR la ammette con garanzie precise.

## Decisione

1. **Facoltativo e solo per scelta del genitore**, come nell'ADR-0014. La scuola non lo attiva, non lo impone e non ne vede i dati.
2. **Telefono Android del figlio, senza azzeramento.** Si installa l'app `eduwisp-family-android` e la si collega all'account del genitore con un codice. Nessun ripristino di fabbrica, nessuna modalità *device owner*.
3. **Rimozione solo con il genitore.** Senza *device owner* Android non consente di vietare del tutto la disinstallazione; si usa quanto Android permette:
   - l'app è **amministratore del dispositivo**: per disinstallarla bisogna prima toglierle quel ruolo;
   - il **servizio di accessibilità** dell'app riconosce le schermate di disinstallazione, di rimozione dell'amministratore e dei permessi dell'app, e le copre con la richiesta del **PIN del genitore** o di una conferma dall'app del genitore;
   - se l'app viene tolta o disattivata comunque (per esempio in modalità provvisoria), il telefono smette di comunicare e il genitore riceve subito un **avviso**;
   - **dai 18 anni** le protezioni si tolgono: il ragazzo può disinstallare l'app, e tutto continua solo con il suo consenso.
4. **Funzioni:**
   - app consentite e bloccate; **limite di tempo** giornaliero, per app e totale; **fasce orarie** (per esempio niente telefono dopo le 22);
   - **blocco temporaneo** immediato del telefono, sempre con le chiamate d'emergenza e le app indicate dal genitore;
   - **riepilogo d'uso** (tempo per app e per giorno), visibile **anche al figlio**;
   - richiesta di **tempo extra** dal figlio, approvata dal genitore;
   - **posizione attuale** sulla mappa (OpenStreetMap), aggiornata ogni pochi minuti.
5. **Garanzie sulla posizione:**
   - **mai nascosta:** sul telefono del figlio resta una notifica permanente «La tua famiglia vede dove ti trovi», e il figlio vede nell'app le stesse informazioni del genitore;
   - **nessuno storico:** sul server resta **solo l'ultima posizione**, sovrascritta a ogni aggiornamento;
   - **dai 18 anni** solo con il consenso del ragazzo, revocabile;
   - la vedono solo i familiari collegati al figlio nel Family Control.
6. **Restano escluse** (RC-005): lettura di messaggi, chat ed email, keylogging, screenshot e registrazione dello schermo, registrazione delle chiamate, cronologia dei siti visitati.
7. **Server separato da quello della scuola.** Il server `eduwisp-family` è un'istanza a sé, con un proprio database: la scuola non ne è custode e non ne vede nulla. Il genitore usa l'app EduWISP Famiglia, che può collegarsi sia al server della scuola sia a quello del Family Control. Fa eccezione la **demo**, che ha **soli dati fittizi**: per semplicità il Family Control gira nella stessa installazione della demo, con tabelle proprie a cui i ruoli della scuola non accedono (scelta di Michele).
8. **La scuola non vede mai posizione e mappe.** GPS, mappe e uso del telefono sono uno strumento di sicurezza dei genitori. Nessun ruolo della scuola li vede, nemmeno chi amministra la piattaforma; il «vedi come» non vale per questi dati. In pratica:
   - i dati non compaiono nell'amministrazione di Django;
   - nginx non registra le tessere della mappa né le richieste dei telefoni dei figli;
   - il ruolo Ansible rifiuta di installare il modulo sul server della scuola, salvo gli ambienti di prova con dati fittizi.
8. **Distribuzione:** le funzioni di accessibilità e di amministratore del dispositivo sono soggette a regole severe su Google Play. L'app del figlio si distribuisce prima di tutto **fuori da Google Play** (sito del progetto, F-Droid); la pubblicazione su Play si valuterà a parte.

## Alternative considerate

- **Configurazione con azzeramento e *device owner*:** protezione completa, ma richiede di azzerare il telefono del figlio. Scartata da Michele.
- **App normale con soli avvisi:** troppo facile da togliere. Scartata.
- **Storico delle posizioni (24 ore o 7 giorni):** più dati di un minore da conservare. Scartato: solo la posizione attuale.
- **Dati sul server della scuola:** la scuola diventerebbe custode di dati familiari. Scartato.

## Conseguenze

- Il requisito RC-005 si precisa: niente sorveglianza **occulta**; la posizione del Family Control è ammessa solo visibile al figlio, senza storico, e dai 18 anni solo con il suo consenso.
- Nuovi componenti: server `eduwisp-family` (Django, istanza separata), app `eduwisp-family-android` per il telefono del figlio, sezione Family Control nell'app EduWISP Famiglia.
- Prima dell'uso reale: DPIA dedicata, parere legale sul titolare (fornitore scelto dalla famiglia o self-hosting) e sui genitori separati, informativa per il figlio adatta all'età.
