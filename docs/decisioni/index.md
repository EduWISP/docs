---
title: Decisioni (ADR)
nav_order: 7
has_children: true
description: "Registro delle decisioni architetturali (ADR) di EduWISP: scelte di progetto motivate e tracciate."

---

# Registro delle decisioni

Le decisioni progettuali rilevanti sono registrate come **Architecture Decision Record (ADR)**: documenti brevi, numerati e immutabili. Una decisione superata non si cancella: si crea un nuovo ADR che la sostituisce e si aggiorna lo stato del precedente.

| ADR | Titolo | Stato |
|---|---|---|
| [0001](0001-uso-degli-adr.md) | Registrare le decisioni con ADR | Accettata |
| [0002](0002-modello-scuola-famiglia.md) | Modello scuola-famiglia a due ambiti coordinati | Accettata |
| [0003](0003-target-android.md) | Target Android e strada tecnica: DPC EduWISP open source | Proposta |
| [0004](0004-debian-13-server.md) | Debian GNU/Linux 13 come piattaforma server di riferimento | Accettata |
| [0005](0005-cloud-first-self-hostable.md) | Modello di distribuzione cloud-first ma self-hostable | Accettata |
| [0006](0006-licenza.md) | Licenze: AGPL-3.0-or-later con attribuzione per il codice, CC BY-SA 4.0 per i testi, marchio escluso | Accettata |
| [0007](0007-lingue-documentazione.md) | Documentazione bilingue, italiano predefinito | Accettata |
| [0008](0008-conformita-normativa.md) | Conformità normativa come vincolo bloccante | Accettata |
| [0009](0009-solo-software-libero.md) | Solo componenti open source e gratuiti | Accettata |
| [0010](0010-un-repository-per-modulo.md) | Un repository per ogni modulo | Accettata |
| [0011](0011-multipiattaforma.md) | Architettura indipendente dalla piattaforma dei dispositivi | Accettata |
| [0012](0012-responsabile-del-progetto.md) | Responsabile del progetto | Accettata |
| [0013](0013-stack-tecnologico.md) | Stack tecnologico: Django 5.2 LTS, PostgreSQL, Kotlin senza servizi Google | Accettata |
| [0014](0014-family-control-facoltativo-multipiattaforma.md) | Family Control facoltativo e multipiattaforma (Android, Windows, Linux; Apple in programma) | Accettata (principi) |
| [0015](0015-ambienti-del-progetto.md) | Ambienti: server.eduwisp.org, demo con dati fittizi, pilota solo dopo i requisiti legali | Accettata |
| [0016](0016-architettura-del-server.md) | Architettura del server: componenti, dati separati, backup, aggiornamenti, monitoraggio | Accettata |
| [0017](0017-server-di-backup.md) | Server di backup dedicato su Debian stable: Borg in sola aggiunta, cifratura sul client, ruolo Ansible e poi ISO | Accettata |
| [0018](0018-interfaccia-per-ruoli.md) | Interfaccia divisa per ruoli: amministratore di sistema con tutti gli istituti e le impostazioni, dirigente, docente, famiglia; permessi controllati sul server, famiglia con un referente e un secondo facoltativo, selettore di vista in sola lettura; studenti maggiorenni: accesso dei familiari solo con il loro consenso dal tablet | Accettata |
| [0019](0019-app-consentite.md) | App consentite: catalogo della piattaforma e dell'istituto, app vietate ovunque (social, VPN, Tor), app obbligatorie scelte dall'istituto, sblocco temporaneo del docente registrato, VPN e DNS privato bloccati | Accettata |
| [0020](0020-app-obbligatorie.md) | App obbligatorie con una spunta nell'elenco unico, logo delle app, installazione silenziosa da APK caricati dalla scuola (niente Google Play gestito) | Accettata |
| [0021](0021-richieste-di-app.md) | Richieste di app dal tablet: parere favorevole motivato della famiglia, decisione motivata di un docente della classe, visibile a coordinatore e dirigente; app consentite per il singolo studente (strumenti del PDP) | Accettata |
| [0022](0022-app-mobili.md) | App mobili per personale (menu per docente, coordinatore, dirigente), famiglie e studenti: Android nativo prima, API JSON con gli stessi permessi del portale, nessun servizio proprietario | Accettata |
| [0023](0023-app-studente.md) | App per lo studente solo sul tablet della scuola: senza account né Internet, parla solo con il DPC; le mie app, esito delle richieste con la motivazione del docente, scelta del maggiorenne, regole e privacy | Accettata |
| [0024](0024-controllo-familiare-completo.md) | Controllo familiare completo sul telefono del figlio, senza azzeramento: app, tempi, fasce orarie, blocco, posizione attuale mai nascosta e senza storico; rimozione solo con il genitore (o dai 18 anni); server separato dalla scuola, che non vede mai posizione e mappe | Accettata (prototipo) |
| [0025](0025-sicurezza-dati-minori.md) | Sicurezza massima per i dati dei minori: verifica in due passaggi (TOTP) obbligatoria per il controllo familiare, campi cifrati, registro di chi vede la posizione, sblocco dell'app con impronta o PIN, niente screenshot, radici fissate, PIN robusto, controlli automatici del codice | Accettata (prototipo) |
| [0026](0026-tutti-i-dispositivi-del-figlio.md) | Tutti i dispositivi del figlio in un'unica app per il genitore: tablet della scuola con regole per la casa applicate dal DPC, dispositivi personali con il controllo familiare, dati separati | Accettata |
| [0027](0027-controllo-familiare-app-luoghi-tempo-reale.md) | Controllo familiare: app installate e nuove app da approvare, luoghi salvati, posizione in tempo reale su richiesta, PIN e QR dal genitore, Android 7, emergenze mai bloccate | Accettata |
| [0028](0028-tablet-scuola-registrazione-account.md) | Tablet della scuola: assegnazione con matricola e data di nascita, account bloccati, fotocamera e galleria in partenza, sblocco a tempo, vicepreside | Accettata |
| [0029](0029-controllo-familiare-chiamate.md) | Controllo familiare: chiamate in uscita solo verso emergenze e rubrica scelta dal genitore, in arrivo libere, nessun registro | Accettata |
| [0030](0030-reverse-proxy.md) | Reverse proxy davanti ai server: un solo IP pubblico, TLS passante, nessun registro degli accessi | Accettata |
| [0031](0031-scuola-e-famiglia-distinti.md) | Scuola e controllo familiare come progetti distinti; hosting a scuola solo se non può leggere i dati | Accettata |
| [0032](0032-cifratura-da-capo-a-capo.md) | Cifratura da capo a capo nel controllo familiare: chiavi solo sui dispositivi | Proposta |
| [0033](0033-pannello-web-di-gestione.md) | Pannello web di gestione del server: solo dalla rete di gestione, azioni previste senza terminale, secondo fattore, privilegi separati | Accettata |
| [0034](0034-aggiornamenti-automatici.md) | Aggiornamenti automatici firmati delle app fuori da Play, autorizzati dal genitore | Accettata |
| [0035](0035-una-app-per-la-famiglia.md) | Una sola app per la famiglia, con scuola e controllo familiare indipendenti; tutto dalle app, mai da comandi | Accettata |
| [0036](0036-piu-istanze-stessa-macchina.md) | Più istanze EduWISP sulla stessa macchina | Accettata |
| [0037](0037-crowdsec-blocco-al-bordo-multi-lapi.md) | CrowdSec, blocco al bordo con più LAPI | Accettata |
| [0038](0038-registrazione-dei-genitori.md) | Registrazione dei genitori dal sito: conferma dell'email e approvazione di un amministratore | Accettata |
| [0039](0039-app-figlio-device-owner.md) | App del figlio come device owner: VPN e DNS privato bloccati, posizione senza finestre per i minorenni | Accettata |
| [0040](0040-blocco-dopo-password-sbagliate.md) | Blocco dell'account dopo 5 password sbagliate: sblocco con una nuova password dal link per email | Accettata |
| [0041](0041-installazione-automatica.md) | Installazione automatica dalla ISO: risposte su un volume CIDATA, chiavi SSH, nessuna password in chiaro | Accettata |
| [0042](0042-filtri-web-per-eta.md) | Filtri web per età sui dispositivi dei figli: filtro DNS sul dispositivo, liste aperte, avviso al genitore (con pubblicità e tracciamento) | Accettata |
| [0043](0043-segnalazioni-bullismo-e-docenti.md) | Segnalazioni di bullismo e di comportamenti scorretti dei docenti: «Chiedi aiuto» nell'app del figlio, segnalazioni alla scuola senza che il segnalato veda | Accettata |
| [0044](0044-interfaccia-ad-albero.md) | Interfaccia di amministrazione ad albero e dashboard dei server solo in rete locale | Accettata |
| [0045](0045-sos-a-scuola.md) | SOS a scuola con la zona sulla pianta | Accettata |
| [0046](0046-notifiche-push-ntfy.md) | Notifiche immediate con ntfy sul server | Accettata |
| [0047](0047-firma-di-ogni-azione.md) | Firma di ogni azione e registro a catena | Accettata |
| [0048](0048-mappa-dei-dispositivi.md) | Mappa dei dispositivi della scuola sulla planimetria | Accettata |
| [0049](0049-lingue-delle-interfacce.md) | Lingue delle interfacce in un repository di traduzioni | Accettata |

**Stati:** Proposta · Accettata · Respinta · Sostituita da ADR-XXXX

## Come proporre una decisione

1. Copia il [modello](0000-modello.md) con il numero successivo.
2. Apri una pull request con stato *Proposta* e collega la discussione.
3. Dopo la discussione i maintainer aggiornano lo stato.
