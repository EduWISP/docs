---
title: DPIA delle segnalazioni (bozza)
parent: Sicurezza e privacy
nav_order: 11
---

# Valutazione d'impatto (DPIA) delle segnalazioni di bullismo e sui docenti — bozza

*Bozza del 28 dicembre 2026, da completare e validare con il responsabile della protezione dei dati (RPD) dell'istituto prima di qualsiasi uso con dati reali. Il codice gira solo sulla demo, con dati fittizi.* 🇬🇧 *English summary at the end.*

Riferimenti: [ADR-0043](../decisioni/0043-segnalazioni-bullismo-e-docenti.md), [progetto del modulo](../moduli/cyberbullismo.md), L. 71/2017 come modificata dalla L. 70/2024.

## 1. Descrizione del trattamento

| Voce | Contenuto |
|---|---|
| Finalità | Permettere a studenti e genitori di segnalare alla scuola episodi di bullismo o cyberbullismo e comportamenti scorretti di un docente, e alla scuola di prenderli in carico (L. 71/2017, art. 4 e 5) |
| Interessati | Studenti (spesso minorenni), che segnalano o sono coinvolti; genitori; docenti segnalati; personale che riceve |
| Dati | Tipo di segnalazione; chi segnala (studente o genitore); chi riguarda (chi segnala o dei compagni); classe; testo libero facoltativo; dove (scuola, online, fuori) e da quando; per i docenti, il docente segnalato; stato, motivo di chiusura e note interne; registro di ogni apertura |
| Esclusi | Foto, audio, video, screenshot, contenuti di chat, posizione, classificazioni automatiche di vittime o autori, sanzioni automatiche |
| Titolare | L'istituto scolastico; il gestore del server tratta i dati per suo conto (art. 28 GDPR) |
| Chi riceve | Bullismo: referente per il bullismo, coordinatore di classe, dirigente e vicepresidi. Docente: dirigente e vicepresidi, coordinatore (se non è il segnalato). I **genitori** dello studente che segnala sono sempre informati |
| Chi non vede mai | Il docente segnalato, gli altri docenti, gli altri studenti e famiglie, l'amministratore IT in quanto tale, il «vedi come» |
| Conservazione | **Bullismo e cyberbullismo:** fino alla fine prevista della quinta superiore dello studente, mai meno di un anno dopo la chiusura. **Docenti:** chiusura più **1 anno**. Poi cancellazione automatica, salvo **blocco per le autorità**. Gli **SOS** non si cancellano: si archiviano con esito, motivazione e firma di chi archivia (ADR-0045) |
| Autorità | L'amministratore IT estrae segnalazioni e SOS solo su richiesta scritta, con riferimento obbligatorio; l'estrazione è registrata, blocca la cancellazione e viene comunicata per email a dirigente e vicepresidi |
| Integrità | Ogni azione del personale è firmata (ADR-0047) e il registro degli accessi è a catena: una modifica o una cancellazione si riconosce |

## 2. Necessità e proporzionalità

- **Base giuridica** da confermare con l'RPD: compito di interesse pubblico della scuola (art. 6.1.e GDPR) previsto dalla L. 71/2017; per i dati particolari eventualmente presenti nel testo, art. 9.2.g.
- **Minimizzazione:** solo testo, facoltativo; nessun allegato nella prima versione; il dettaglio resta tra chi deve agire.
- **Trasparenza:** chi segnala legge prima di inviare chi riceverà la segnalazione, che i genitori saranno informati e che non è anonima; vede lo stato, non le note interne.
- **Niente anonimato completo:** un'accusa anonima su una persona non è verificabile e la scuola deve poter ascoltare chi segnala. Chi segnala è noto solo a chi riceve.
- **Diritti del docente segnalato** (accesso, contraddittorio): li gestisce la scuola con le sue procedure, fuori dal sistema; il sistema non decide nulla.
- «Voglio parlare con qualcuno» nell'app del figlio mostra solo numeri di aiuto e **non crea alcun dato**.

## 3. Rischi e misure

| Rischio | Gravità | Misure | Residuo |
|---|---|---|---|
| Il docente segnalato legge la segnalazione | Alta | Escluso dai destinatari anche se coordinatore, referente o vicepreside; se è il dirigente vanno ai vicepresidi e si indica l'Ufficio scolastico regionale; test di isolamento | Basso |
| Ritorsioni su chi segnala | Alta | Identità visibile solo a chi riceve; nessuna notifica al segnalato dal sistema | Medio: dipende da come la scuola gestisce il caso |
| Accesso di chi non deve (curiosità, abuso di ruolo) | Alta | Elenco destinatari calcolato dal sistema; ogni apertura registrata (eduwisp-audit); niente «vedi come»; l'amministratore di sistema non le vede senza un ruolo nella scuola | Basso |
| Furto di una copia del database | Alta | Testo e note cifrati (AES-256-GCM, chiave fuori dal database), backup cifrati | Basso |
| Segnalazioni false o diffamatorie | Media | Non anonime; la scuola verifica; nessuna decisione automatica | Medio |
| Un caso grave resta nella coda | Alta | La segnalazione ricorda il 112 per i pericoli immediati; avviso immediato a tutti i destinatari; stato «presa in carico» visibile a chi segnala | Medio: dipende dai tempi della scuola |
| Conservazione oltre il necessario | Media | Cancellazione automatica 1 anno dopo la chiusura, comando programmato | Basso |
| Lo studente maggiorenne non vuole informare i genitori | Media | Scelta di Michele: i genitori sono sempre informati; lo studente lo legge prima di inviare e può usare «Voglio parlare con qualcuno» o rivolgersi di persona | Medio: da confermare con l'RPD |

## 4. Da completare prima dell'uso reale

1. Parere dell'RPD su base giuridica, informazione ai genitori degli studenti maggiorenni e conservazione (in particolare: bullismo fino alla quinta superiore e SOS senza limite di tempo).
2. Informativa per studenti, con parole adatte all'età, e per i docenti.
3. Regolamento d'istituto: chi è il referente, tempi di presa in carico, conflitti di interesse.
4. Revisione esterna della sicurezza del modulo e delle app.

---

🇬🇧 *Draft DPIA for bullying and teacher-misconduct reports (ADR-0043), to be validated by the school's DPO before any real use (today only the demo with fictitious data). Text only, no attachments; recipients computed by the system; the reported teacher never sees the report; every access is logged; text encrypted at rest; deleted 1 year after closing; parents of the reporting student are always informed; no automatic decisions.*
