---
title: "ADR-0042: Filtri web per età sui dispositivi dei figli"
parent: Decisioni (ADR)
nav_order: 42
---

# ADR-0042: Filtri web per età sui dispositivi dei figli

- **Stato:** Accettata
- **Data:** 2026-12-22

## Contesto

Il controllo familiare ([ADR-0014](0014-family-control-facoltativo-multipiattaforma.md),
[ADR-0024](0024-controllo-familiare-completo.md)) prevede un **filtro dei contenuti web** per
categorie, con liste aperte, ma non è ancora fatto. Michele lo vuole **in base all'età del figlio**
e con un **avviso al genitore** quando il figlio prova ad aprire un sito non adatto.

Con l'app del figlio come device owner ([ADR-0039](0039-app-figlio-device-owner.md)) il figlio non
può più configurare una VPN né un DNS privato: il filtro non si aggira dalle impostazioni.

## Decisione

### Dove si filtra

Il filtro lavora sui **nomi dei siti** (DNS), **sul dispositivo del figlio**:

- su Android, l'app del figlio apre una **VPN locale** che intercetta solo le richieste DNS. Il
  resto del traffico non passa dalla VPN e non viene letto. Con il device owner la VPN è
  **sempre attiva e bloccata** (`setAlwaysOnVpnPackage` con *lockdown*). Senza device owner il
  figlio può spegnerla: l'app se ne accorge e **avvisa il genitore**, come per gli altri tentativi
  di aggirare le regole;
- su Windows, Linux e Mac, lo stesso filtro nel servizio di sistema dell'app, in una fase
  successiva.

Il server **non vede la navigazione**: le richieste DNS si risolvono dal dispositivo e non si
registrano. Al server arrivano solo i **tentativi bloccati** (vedi «Avviso al genitore»).

Non si filtra il contenuto delle pagine: con HTTPS non si può senza intercettare il traffico,
cosa che non facciamo.

### Categorie e liste

- **Liste aperte per categoria**, per esempio quelle dell'Università di Tolosa (UT1: adulti,
  gioco d'azzardo, violenza, droghe, armi, incontri…). Licenza e aggiornamento sono
  **da verificare** prima dell'uso ([ADR-0009](0009-solo-software-libero.md)).
- Il **server della famiglia** scarica le liste, le prepara e le passa ai dispositivi. I dispositivi
  non contattano servizi esterni.
- **Ricerca sicura forzata** per via DNS sui motori e sui video che la supportano (per esempio la
  modalità con restrizioni di YouTube). È attiva finché il figlio è minorenne.
- Si bloccano anche i nomi dei servizi **DNS cifrato** (DoH) più diffusi, e si disattiva il DoH
  automatico dei browser che lo prevedono. Senza questo il browser potrebbe aggirare il filtro.

### Regole per età

L'età si calcola dalla **data di nascita** del figlio, mai dalla classe
([ADR-0024](0024-controllo-familiare-completo.md)).

| Età | Categorie bloccate di base |
|---|---|
| Fino a 13 anni | Tutte quelle per adulti, più social, incontri, chat anonime, giochi d'azzardo, armi, droghe, violenza |
| Da 14 a 15 anni | Adulti, giochi d'azzardo, incontri, armi, droghe, violenza |
| 16 e 17 anni | Adulti, giochi d'azzardo |
| Da 18 anni | Nessuna, il filtro si spegne. Resta solo se il ragazzo lo chiede |

La tabella dà le regole di partenza, che il genitore può cambiare:

- **accendere o spegnere una categoria**;
- **consentire o bloccare un sito** preciso.

Allo scadere di una fascia d'età le regole di base cambiano da sole. Il genitore riceve un avviso,
e le sue eccezioni restano.

Le soglie seguono quelle già usate nel progetto (14, 16 e 18 anni). L'esclusione dei social sotto
i 14 anni è una **scelta educativa** modificabile, non un obbligo di legge: le proposte di legge
sui social sono ancora **da verificare**.

### Il figlio vede cosa succede

Il filtro non è mai nascosto. Quando un sito è bloccato:

- il figlio riceve una **notifica**, per esempio «Sito bloccato: esempio.com (gioco d'azzardo)»;
- dalla notifica può **chiedere di aprirlo** al genitore, come già succede per le app e per il
  tempo extra;
- nell'app vede le categorie bloccate per lui.

### Avviso al genitore

- A ogni tentativo bloccato il dispositivo manda al server il **nome del sito**, la categoria e
  l'ora. Non manda l'indirizzo completo della pagina né altro della navigazione.
- Il genitore riceve un **avviso nell'app** e un **riepilogo giornaliero**. Per lo stesso sito
  l'avviso arriva al massimo una volta all'ora.
- I tentativi si cancellano dopo **30 giorni**.
- La **scuola non vede** né le regole né i tentativi ([ADR-0024](0024-controllo-familiare-completo.md),
  punto 8): stessi controlli degli altri dati del controllo familiare (nessun modello nell'admin,
  filtro per familiare nell'API, cifratura a riposo).

### Limiti dichiarati

- Un filtro DNS non è perfetto: siti nuovi non ancora in lista, contenuti per adulti dentro siti
  generalisti, connessioni a indirizzi IP diretti. Il genitore lo legge nell'app.
- Sui dispositivi **senza device owner** il figlio può spegnere la VPN, ma il genitore lo viene a
  sapere.
- Il filtro **non tocca le chiamate**, quindi le chiamate d'emergenza restano sempre possibili.

## Conseguenze

- Nuovi dati nel modulo famiglia: regole per figlio (categorie ed eccezioni), tentativi bloccati
  (30 giorni), richieste di sblocco di un sito.
- Il server della famiglia scarica le liste periodicamente, con traffico e spazio da stimare.
- L'app del figlio cresce: VPN locale, risolutore DNS, notifiche. Va provata su Android 7 e sulle
  marche usate dalle famiglie, non solo sull'emulatore.
- Il quadro normativo va aggiornato con il filtro web e il trattamento dei tentativi bloccati. La
  valutazione d'impatto (DPIA) del controllo familiare va rivista.
- Ordine di lavoro proposto:
  1. server (liste, regole, tentativi, API);
  2. app del figlio Android;
  3. app del genitore;
  4. PC (Windows, Linux, Mac).

## Note di attuazione (23 dicembre 2026)

- **Fatto:** server ([eduwisp-family#24](https://github.com/EduWISP/eduwisp-family/pull/24), piattaforma 1.0.2 su demo e family), app del figlio Android ([eduwisp-family-android#29](https://github.com/EduWISP/eduwisp-family-android/pull/29)), app del genitore ([eduwisp-app-famiglia#37](https://github.com/EduWISP/eduwisp-app-famiglia/pull/37)). Computer Windows, Linux e Mac: [eduwisp-family-desktop#11](https://github.com/EduWISP/eduwisp-family-desktop/pull/11), provato dal vivo solo su Linux.
- **Proposta di modifica, da approvare:** con il device owner la VPN è sempre attiva **senza** *lockdown*. La VPN porta solo il DNS: con il lockdown, se si fermasse, il telefono resterebbe senza rete. Il figlio non la spegne comunque, perché le impostazioni VPN sono bloccate (ADR-0039), e se il filtro si spegne il genitore riceve l'avviso.
- **Liste UT1:** licenza CC BY-SA 4.0 secondo il mirror pubblico su GitHub; la pagina dell'Università di Tolosa non era raggiungibile per confermarlo. Alcune categorie sono piccole (armi: 35 nomi; chat, social, droghe e violenza: poche centinaia): bloccano i siti principali, non tutti.
- **Da aggiungere:** un elenco di siti di aiuto (Telefono Azzurro, 114, 1522…) mai bloccati, come i numeri di emergenza per le chiamate (vedi la [DPIA](../sicurezza-privacy/dpia-controllo-familiare.md)).

## Modifica: pubblicità e tracciamento (23 dicembre 2026)

- **Stato della modifica:** Accettata (23 dicembre 2026).

### Contesto

Molte app gratuite e molti siti mostrano ai figli **pubblicità invasive**: banner, video a tutto
schermo nei giochi, annunci non adatti all'età. Dietro gli annunci ci sono **tracciatori** che
profilano il minore, cosa che il GDPR (considerando 38, art. 8) chiede di limitare. Il filtro DNS
sul dispositivo vede già i nomi dei server che le app contattano, quindi può bloccare anche quelli
della pubblicità.

### Decisione

- Una nuova categoria **«Pubblicità e tracciamento»**, gestita come le altre dal server della
  famiglia e dalla VPN locale del figlio (Android) o dal servizio di sistema (PC).
- **Accesa di base per tutte le età minorenni.** Il genitore la può spegnere. Da 18 anni segue la
  regola generale: il filtro si spegne, a meno che il ragazzo non lo chieda.
- **Silenziosa**, a differenza delle altre categorie:
  - nessuna notifica al figlio;
  - nessun tentativo mandato al server, nessun avviso né riepilogo al genitore.
  Le richieste bloccate sarebbero centinaia al giorno: avvisi inutili e dati raccolti senza motivo.
- Il genitore può **consentire un singolo sito** se un'app smette di funzionare, con le eccezioni
  che esistono già. Nell'app del figlio la categoria compare nell'elenco delle regole, così il
  figlio sa che c'è.
- **Liste aperte**, scaricate dal server della famiglia come le altre. Si preferisce una lista
  prudente, che blocca meno ma rompe meno app.
  - **Scelta (26 dicembre 2026): HaGeZi Multi LIGHT** (`wildcard/light-onlydomains.txt`,
    **GPL-3.0**, circa 100 mila nomi, aggiornata più volte al giorno). È pensata per chi non ha un
    amministratore che sblocchi i siti; Google, YouTube, Wikipedia e WhatsApp non sono bloccati.
    Come filtro di Bloom occupa circa 365 KiB.
  - **Scartata: StevenBlack.** Il progetto è MIT, ma la lista unificata contiene fonti con
    licenza «solo uso non commerciale» (MVPS, someonewhocares), non libere
    ([ADR-0009](0009-solo-software-libero.md)).
  - La categoria `publicite` di UT1 ha solo circa 4 mila nomi: troppo pochi.
- Una categoria silenziosa non avvisa il figlio, che quindi non può chiedere di aprire un sito
  bloccato per sbaglio: per questa lista i **falsi positivi** del filtro di Bloom sono circa **uno
  su un milione** (uno su mille per le altre categorie).
- Il dispositivo dichiara al server le **funzioni** che applica (`funzioni: ["pubblicita"]`). Le
  app vecchie e le versioni per i negozi non ricevono la categoria: una lista silenziosa trattata
  come normale farebbe centinaia di notifiche.
- I **siti di aiuto** e i nomi che servono alle chiamate e ai servizi di sistema non si bloccano
  mai, come per le altre categorie.

### Limiti dichiarati

- Non si bloccano le pubblicità servite dagli **stessi server dei contenuti**, per esempio quelle
  di YouTube o di Instagram: bloccarle vorrebbe dire bloccare il servizio.
- Alcune app gratuite possono **non funzionare** o non dare le ricompense legate ai video
  pubblicitari.
- La lista può bloccare per sbaglio un sito normale: il genitore lo consente con un'eccezione.

### Conseguenze

- Una categoria in più nel server, con un'opzione «silenziosa» che le app rispettano.
- **Negozi di app.** Oggi l'app del figlio è distribuita fuori dai negozi, ma un giorno potrebbe
  andare su **Google Play** e sull'**App Store**. Google Play vieta le app che bloccano o
  disturbano la pubblicità di altre app; le regole Apple vanno **verificate**. Per questo:
  - il blocco della pubblicità è una **funzione separata** dell'app del figlio, che si può
    togliere in fase di compilazione (per esempio una variante «negozio» senza la categoria);
  - il dispositivo dice al server se la supporta, e l'**app Genitore mostra la categoria solo ai
    figli i cui dispositivi la supportano**. Sugli altri il genitore legge perché non c'è;
  - la versione distribuita fuori dai negozi (APK firmato dal server della famiglia, PC) la
    mantiene.
  L'app Genitore non blocca niente, quindi non ha questo problema.
- Il quadro normativo e la DPIA del controllo familiare vanno aggiornati: meno dati raccolti dai
  terzi, nessun dato in più raccolto da EduWISP.
