---
title: "ADR-0044: Interfaccia di amministrazione ad albero e console dei server"
parent: Decisioni (ADR)
nav_order: 44
---

# ADR-0044: Interfaccia di amministrazione ad albero e console dei server

- **Stato:** Accettata (28 dicembre 2026)
- **Data:** 2026-12-28

## Contesto

Oggi l'amministrazione è fatta di due parti: il **portale** (pagine semplici per dirigente, docenti e famiglie) e l'**amministrazione Django** (`/school/`, `/family/`), completa ma pensata per tecnici: elenchi di tabelle, un modello alla volta. Michele vuole un'interfaccia più intuitiva: un albero a sinistra con tutto quello che si gestisce, schede in alto per l'oggetto scelto, dettagli a destra e un registro delle attività in basso. Vale la regola già decisa: interfacce **semplici, per chi non è esperto**.

Michele ha proposto anche una **console** unica per gestire tutti i server EduWISP (scuola, famiglia, proxy, backup), raggiungibile **solo dalla rete locale**.

## Decisione proposta

### 1. Un'interfaccia sola, ad albero

![Bozza dell'interfaccia: albero a sinistra, schede in alto, riepilogo a destra, attività in basso]({{ '/assets/images/gui/bozza-interfaccia.png' | relative_url }})

- **Albero a sinistra**: Istituto → plessi → planimetrie, classi, dispositivi (divisi per stato: conformi, non conformi, senza contatto), app (consentite, richieste); poi persone e impostazioni. Ognuno vede solo i rami del suo ruolo (ADR-0018): il docente le sue classi, la famiglia i suoi figli.
- **Schede in alto** per l'oggetto scelto: per un plesso Riepilogo, Classi, Dispositivi, App, Planimetrie e SOS, Registro.
- **Azioni frequenti come pulsanti** in alto a destra («Sblocca app per una classe», «Nuova classe»), con finestre che chiedono solo il necessario e valori predefiniti sensati.
- **Attività recenti in basso**: chi ha fatto cosa e con che esito. È una vista del registro che c'è già (eduwisp-audit), non un registro nuovo.
- **Ricerca** in alto: studente, classe, dispositivo.
- Colori solo per lo stato (verde, rosso, arancio), sempre con il testo accanto, per chi non distingue i colori.

L'amministrazione Django resta, per il solo amministratore di sistema, come strumento di riserva.

### 2. Come si costruisce

- **Pagine fatte dal server** (Django, come il portale), con **htmx** per aprire rami e schede senza ricaricare tutto: niente framework JavaScript pesanti, niente dipendenze da CDN esterni, funziona anche su computer vecchi.
- Stessi permessi e stessi controlli di oggi: le viste nuove usano le funzioni di separazione per istituto e per ruolo già provate (eduwisp-users), con i test di isolamento estesi a ogni pagina.
- Accessibilità: navigazione da tastiera nell'albero e nelle schede, contrasto AA.

### 3. Migrazione a passi

Si parte dalla **famiglia**, più piccola, per provare lo stile su un caso reale.

1. Struttura (albero, schede, attività) nella famiglia: ramo «I miei figli» → figlio → dispositivi, regole, posizione, richieste. Accanto alle pagine di oggi.
2. Ogni pagina nuova della famiglia sostituisce la vecchia solo quando fa tutto quello che faceva.
3. Scuola: la stessa struttura con **Riepilogo del plesso**, classi e dispositivi, poi app e richieste.
4. Planimetrie e SOS (ADR-0043), direttamente nel nuovo stile.
5. Il portale vecchio si spegne quando non resta niente.

### 4. Console dei server (solo rete locale)

Un componente in più della ISO: **Console**, per vedere e gestire tutti i server EduWISP di una rete, con la stessa struttura ad albero (albero: server → servizi, backup, certificati, aggiornamenti).

- **Mai pubblica**: ascolta solo sulla rete di amministrazione (firewall e nginx lo impongono), accesso con verifica in due passaggi.
- Parla con i server via SSH con chiavi dedicate e permessi limitati, e lancia solo i playbook già esistenti: niente comandi liberi da una pagina web.
- Mostra lo stato (servizi, spazio, ultimo backup, scadenza dei certificati, punteggio Lynis, log di sicurezza ricevuti) e propone le azioni (aggiorna, rifai il backup ora, rinnova il certificato) con conferma.
- Va bene anche su una VM piccola o accanto al backup, mai sul proxy (che è esposto).
- È un componente della **stessa ISO**, da scegliere nell'installatore come backup e proxy.
- **Può anche reinstallare un server**, con protezioni in più perché è l'azione più pericolosa:
  - nuova verifica in due passaggi al momento dell'azione e nome del server da scrivere a mano;
  - partenza dopo 10 minuti, annullabile, con avviso per email all'amministratore;
  - registro dell'azione copiato subito sul server di backup (log di sicurezza);
  - su Proxmox usa un token API limitato alle VM di EduWISP;
  - su una **macchina fisica**, se il server è acceso e raggiungibile:
    1. la console manda via SSH, con una chiave che può lanciare solo questo comando, la ISO firmata e le risposte (solo impronte delle password, ADR-0041);
    2. il server verifica la firma della ISO, mette kernel e initrd dell'installatore in `/boot` con le risposte, e imposta un avvio **una volta sola** (`grub-reboot`) in modalità automatica;
    3. al riavvio parte l'installatore, che legge le risposte da `/boot` invece che dalla chiavetta e reinstalla da solo;
  - se il server è spento o non si avvia più, la console non può fare niente: serve la chiavetta sul posto, oppure la «virtual media» della scheda di gestione remota (iDRAC, iLO, AMT), se il server ce l'ha;
  - il server di backup non si reinstalla dalla console, e i suoi archivi non si cancellano mai da lì.

## Conseguenze

- Più lavoro iniziale, ma una sola interfaccia da imparare per dirigenti, docenti, famiglie e tecnici.
- I test di isolamento crescono con le pagine: nessuna pagina nuova senza il suo test.
- **Versione per i negozi di app**: nessun effetto, è un'interfaccia web.
- La console è un nuovo punto di accesso con privilegi alti, che può anche reinstallare: serve una propria analisi dei rischi prima di scriverla.

## Scelte di Michele (28 dicembre 2026)

1. Si parte dalla **famiglia**.
2. La console è un componente della **stessa ISO**.
3. La console può **anche reinstallare** un server, con le protezioni descritte sopra.

## Modifica: tutto dalla console (29 dicembre 2026)

- **Stato della modifica:** Accettata (richiesta di Michele, 29 dicembre 2026). Il resto dell'ADR resta com'è.
- **Regola:** l'amministrazione IT fa **tutto** dalla stessa interfaccia, la console. Le pagine sparse
  sulle singole macchine e i playbook lanciati dal PC diventano schede della console.
- **Cosa entra, in quest'ordine:**
  1. le funzioni del pannello di gestione di ogni macchina: accessi e codice di verifica, richiesta
     del certificato, siti pubblicati dal proxy, server autorizzati sul backup;
  2. il collegamento di un server appena installato: chiave del backup, log remoti, certificato,
     iscrizione nella console. Oggi sono i passi a mano di «Collegare i server»;
  3. l'aggiornamento della piattaforma (oggi un playbook), il riavvio e la lettura dei registri;
  4. la **gestione** di scuola e famiglia: utenti e gruppi (dirigenti, vicepresidi, coordinatori,
     docenti, genitori, studenti), caricamento delle planimetrie, configurazione dei dispositivi
     Bluetooth (ancore) e delle zone;
  5. alla fine il pannello 9443 resta solo come accesso di emergenza, insieme a SSH.
- **Accesso:** sempre con password e **codice di verifica di un'app di autenticazione** (TOTP, per
  esempio FreeOTP o Aegis). Senza codice attivo la console non mostra niente.
- **Due profili** (scelta di Michele, 29 dicembre 2026):
  - **tecnico:** server, aggiornamenti, backup, certificati, planimetrie e ancore Bluetooth;
  - **segreteria/dirigenza:** utenti, gruppi e classi.
  Una persona può averli entrambi (per esempio il dirigente). Chi aggiorna i server non può per
  questo creare un account da genitore.
- **Una sola logica:** il lavoro lo fa il server di scuola o famiglia con un'interfaccia firmata, che
  la console chiama e che la scuola ad albero può continuare a usare. I controlli restano in un posto solo.
- **Protezioni:** le stesse delle azioni di oggi. Conferma con il nome scritto a mano per le
  operazioni pericolose, codice di verifica nuovo, registro nella console e copia nei log di
  sicurezza sul backup. Ogni scheda usa una chiave SSH sua, legata sul server al solo comando che le serve.
- **Confine:** la console **gestisce** ma non **consulta**. Crea e modifica utenti, gruppi,
  planimetrie e ancore chiamando il server di scuola o famiglia, che fa il lavoro, lo registra nel suo
  registro a catena e tiene i dati. La console non ne conserva copia. Posizioni, uso dei telefoni,
  segnalazioni e SOS non passano mai dalla console: restano a chi li deve vedere (famiglia,
  dirigente). È la stessa regola per cui la scuola non vede i dati della famiglia.

## Modifica: il nome è «Dashboard dei server» (29 dicembre 2026)

- **Stato della modifica:** Accettata (29 dicembre 2026).
- La «console dei server» di questo ADR si chiama **Dashboard dei server**, in ogni testo e anche nei
  nomi tecnici: repository e pacchetto `eduwisp-dashboard`, modulo `eduwisp_dashboard`, variabili
  `eduwisp_dashboard_*`, istanza e servizi `dashboard`, indirizzi `/dashboard/`, componente
  `dashboard` della ISO (dalla v1.3.2), piattaforma 1.0.24.
- Il testo sopra resta com'era scritto; dove dice «console» si legge «dashboard».
- «Console» resta solo per lo schermo del server (la console di Proxmox o il monitor della macchina),
  per esempio nell'installazione guidata.

## Proposta: aggiornare la piattaforma dalla dashboard (31 dicembre 2026)

- **Stato della modifica:** Proposta, da decidere con Michele. Riavvio e registri (il resto del passo 3)
  sono già nella piattaforma 1.0.32.
- **Oggi:** la piattaforma si aggiorna dal PC con il playbook (`-e fase=upgrade`, poi `fase=tutto`).
  Il server ha già tutto quello che serve per aggiornarsi da solo: il ruolo in `/opt/eduwisp-install`,
  le risposte del primo avvio e l'aggiornamento con punto di ripristino e ritorno automatico se un
  passo fallisce (ADR-0016).
- **Proposta:**
  1. ogni rilascio della piattaforma diventa un **pacchetto firmato**: l'archivio del ruolo al tag del
     rilascio più la firma GPG con la stessa chiave della ISO (`chiave-rilasci.asc`);
  2. la dashboard carica il pacchetto sul server come oggi la ISO per la reinstallazione, e lo
     verifica; il server lo **verifica di nuovo** con la chiave pubblica che ha dalla ISO, e se la
     firma non torna non fa niente;
  3. un agente nuovo, `eduwisp-aggiorna-piattaforma`, con la sua chiave, legata a quel solo comando:
     backup, poi l'aggiornamento con il ruolo nuovo e le risposte del primo avvio, poi la verifica.
     Se un passo fallisce torna da solo alla versione di prima, come oggi;
  4. conferma con il nome del server scritto a mano e il codice di verifica; l'esito si legge nel
     riepilogo (versione della piattaforma) e nel registro.
- **Perché il pacchetto e non GitHub:** il server non deve fidarsi della rete. Accetta solo quello
  che è firmato con la chiave dei rilasci, come la ISO. Non serve neanche che il server raggiunga
  GitHub.
- **Domande per Michele:**
  1. pacchetto firmato caricato dalla dashboard (proposta) o il server lo scarica da GitHub e
     controlla la firma del tag?
  2. backup sempre prima dell'aggiornamento (proposta: sì, sul server di backup)?
  3. firma dei rilasci con la stessa chiave della ISO (proposta: sì, una sola chiave da custodire)?

*English summary: proposal to upgrade the platform from the dashboard with a signed release
package (role archive + GPG signature with the ISO key), verified by the dashboard and again by the
server, then backup, upgrade with automatic rollback and verification. Open questions for Michele.*
