---
title: DPIA del controllo familiare (bozza)
parent: Sicurezza e privacy
nav_order: 8
---

# Valutazione d'impatto (DPIA) del controllo familiare — bozza

*Bozza del 30 novembre 2026, da completare e validare con un esperto di protezione dei dati prima di qualsiasi uso con dati reali. Oggi il controllo familiare gira solo sulla demo, con dati fittizi.* 🇬🇧 *English summary at the end.*

## 1. Descrizione del trattamento

| Voce | Contenuto |
|---|---|
| Finalità | Aiutare i genitori a proteggere il figlio minorenne: posizione attuale, tempo d'uso, orari e limiti delle app ([ADR-0024](../decisioni/0024-controllo-familiare-completo.md)) |
| Interessati | Figli minorenni (dai 18 anni solo con il loro consenso); genitori e tutori |
| Dati | Ultima posizione (solo l'ultima, cifrata); minuti di uso per app (30 giorni); regole; avvisi; richieste del figlio; nome e data di nascita facoltativa del figlio; account dei familiari; registro di chi ha visto la posizione (90 giorni) |
| Esclusi (RC-005) | Messaggi, chat, foto, chiamate, siti, testo digitato, storico delle posizioni, sorveglianza nascosta |
| Chi decide | I genitori; il gestore del server del controllo familiare tratta i dati per loro conto (da definire nel contratto: responsabile del trattamento, art. 28 GDPR) |
| Dove | Server separato da quello della scuola, nell'Unione europea; la scuola non vede mai questi dati |

## 2. Necessità e proporzionalità

- Facoltativo, scelto dal genitore, **mai nascosto**: notifica sempre visibile al figlio, che vede regole e chi lo segue.
- Minimizzazione: solo l'ultima posizione; uso aggregato per app; cancellazioni automatiche.
- Dai 18 anni decide il ragazzo; il figlio può sempre chiedere tempo in più o di togliere l'app.
- Base giuridica da confermare con l'esperto: responsabilità genitoriale e cura del minore (artt. 315-bis, 316 c.c.), con il rispetto dell'art. 16 della Convenzione ONU sui diritti dell'infanzia.

## 3. Rischi e misure

| Rischio | Gravità | Misure (ADR-0025) | Residuo |
|---|---|---|---|
| Qualcuno ruba la password di un genitore e segue il figlio | Alta | TOTP obbligatorio, blocco dopo 5 errori, limiti di tentativi su nginx, avviso agli altri familiari se se ne aggiunge uno | Basso |
| Telefono del genitore sbloccato in mano ad altri | Alta | Sblocco con impronta, volto o PIN, nuovo blocco dopo 1 minuto in sottofondo, niente screenshot | Basso |
| Furto di una copia del database | Alta | Posizione e segreti cifrati (AES-256-GCM, chiave fuori dal database), backup cifrati in sola aggiunta | Basso |
| Intercettazione del traffico | Alta | Solo HTTPS, solo autorità di sistema, radici fissate per eduwisp.org | Basso |
| La scuola o il personale vedono la posizione | Alta | Server separato; niente dati nell'amministrazione, niente «vedi come», niente registri con coordinate; Ansible rifiuta l'installazione con la scuola | Basso |
| Uso per controllare un altro adulto (stalkerware) | Alta | Solo figli minorenni; notifica sempre visibile; dai 18 anni consenso del ragazzo; `isMonitoringTool`; avviso nella scheda Play | Medio (dipende dal comportamento di chi installa) |
| Il figlio toglie la protezione | Media | Device admin, PIN robusto, avviso al genitore se una protezione si spegne o il telefono tace | Medio (modalità provvisoria e ripristino di fabbrica restano possibili) |
| Errore di sviluppo o dipendenza vulnerabile | Media | Test, CodeQL, pip-audit, ruff `S`, Dependabot | Medio: serve una revisione esterna |
| Abuso tra genitori in conflitto | Media | Nessuno può escludere l'altro; registro degli accessi visibile a entrambi | Medio |

### Novità da valutare ([ADR-0027](../decisioni/0027-controllo-familiare-app-luoghi-tempo-reale.md))

| Rischio | Gravità | Misure previste | Residuo |
|---|---|---|---|
| L'elenco delle app rivela salute, fede o orientamento del figlio | Alta | Solo l'elenco attuale, cifrato, nessuno storico, visibile ai soli familiari, dichiarato al figlio | Medio: regole e tempo d'uso per app contengono ancora i nomi dei pacchetti in chiaro |
| La posizione in tempo reale diventa sorveglianza continua | Alta | 5 minuti su richiesta, notifica al figlio, registro degli accessi | Medio: la richiesta si può ripetere senza limite |
| I luoghi salvati rivelano casa e parenti | Alta | Cifrati, al massimo 20, nessun registro delle visite | Basso |
| Il servizio di accessibilità conta anche il tempo d'uso | Media | Solo il nome dell'app in primo piano, dati del giorno sul telefono | Basso |
| La rubrica contiene nomi e numeri di altre persone ([ADR-0029](../decisioni/0029-controllo-familiare-chiamate.md)) | Media | Cifrata, al massimo 50 voci, nessun registro delle chiamate, nessun accesso ai contatti del figlio | Basso |
| Il blocco delle chiamate ferma una richiesta di aiuto | Alta | Emergenze in un elenco fisso nell'app, rubrica obbligatoria, in caso di errore la chiamata parte, chiamate in arrivo libere | Da provare su un telefono vero con SIM |
| Un blocco impedisce di chiedere aiuto | Alta | App di sistema per telefonare mai bloccate, pulsante di emergenza | Da provare su più marche |

## 4. Da completare prima dell'uso reale

1. Parere legale su titolare, responsabile e base giuridica; contratto con il gestore del server.
2. Informativa per il figlio, con parole adatte all'età (bozza nell'app: «Chi vede questo telefono»).
3. Revisione esterna della sicurezza (penetration test) di server e app.
4. Procedura per le violazioni di dati (art. 33-34 GDPR) e per le richieste degli interessati.
5. Verifica della cifratura del disco del server e del luogo dei backup.

---

🇬🇧 *Draft DPIA for family control, to be completed and validated by a data-protection expert before any real use (today only the demo with fictitious data). It covers purpose, data (latest encrypted location only, 30-day usage, access log), proportionality (optional, never hidden, consent from 18), risks and measures (mandatory TOTP, device lock, encryption at rest, pinned roots, school never sees the data, anti-stalkerware safeguards), and what is still needed (legal opinion, child-friendly notice, external penetration test, breach procedure).*
