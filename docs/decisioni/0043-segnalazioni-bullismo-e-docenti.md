---
title: "ADR-0043: Segnalazioni di bullismo e di comportamenti scorretti dei docenti"
parent: Decisioni (ADR)
nav_order: 43
---

# ADR-0043: Segnalazioni di bullismo e di comportamenti scorretti dei docenti

- **Stato:** Accettata (28 dicembre 2026)
- **Data:** 2026-12-27

## Contesto

Il modulo [Cyberbullismo](../moduli/cyberbullismo.md) descrive la segnalazione, ma nessuna app la
offre ancora. Michele vuole:

1. nell'**app del figlio** un modo semplice per **segnalare bullismo**, anche online;
2. una **segnalazione di comportamenti scorretti di un docente**, che arrivi a **coordinatore di
   classe, dirigente e genitori**.

Vincoli già decisi:

- la scuola non vede mai i dati del controllo familiare ([ADR-0024](0024-controllo-familiare-completo.md),
  punto 8), e l'app del figlio parla solo con il server della famiglia;
- l'app Studente parla solo con il DPC e il server della scuola ([ADR-0023](0023-app-studente.md));
- L. 71/2017, modificata dalla L. 70/2024: ogni scuola ha un **referente per il bullismo e il
  cyberbullismo**, e il dirigente informa le famiglie degli studenti coinvolti. *Da verificare con un
  legale: obblighi precisi e tempi.*
- le comunicazioni su bullismo e sanzioni vanno **solo** ai destinatari interessati, mai in elenchi
  generali (Garante, FAQ sulla scuola).

## Decisione proposta

### 1. «Chiedi aiuto» nell'app del figlio (server della famiglia)

- Un pulsante sempre visibile, **anche quando il tempo è finito, di notte e in pausa**, come le
  emergenze ([ADR-0029](0029-controllo-familiare-chiamate.md)).
- Tre scelte, con parole adatte all'età:
  - **«Sono in pericolo adesso»:** chiamata al 112 e, se il figlio vuole, avviso immediato ai
    genitori con la posizione attuale;
  - **«Qualcuno mi fa del male o mi prende in giro»** (bullismo, anche online): breve testo
    facoltativo, chi, dove (scuola, online, fuori), da quando;
  - **«Voglio parlare con qualcuno»:** numeri gratuiti per i ragazzi (Telefono Azzurro 19696,
    114 Emergenza Infanzia), che si chiamano anche quando le chiamate sono limitate.
- La segnalazione va **solo ai genitori** collegati, con una notifica prioritaria. **Non** finisce
  nel registro dei tentativi né negli avvisi del filtro, e non è mai visibile alla scuola.
- **Dalla famiglia alla scuola:** nell'app Genitore, se la famiglia è collegata anche al server
  della scuola, un pulsante «Inoltra alla scuola» crea la segnalazione del punto 2, **con il testo
  rivisto dal genitore**. Senza questo passo la scuola non riceve nulla.
- Si allega solo testo. Niente foto o registrazioni dallo schermo nella prima versione: per il
  cyberbullismo si spiega come salvare le prove e come chiedere la rimozione dei contenuti (dai
  14 anni anche da soli, L. 71/2017).

### 2. Segnalazioni alla scuola (server della scuola)

Le possono fare lo **studente dall'app Studente** sul tablet della scuola e il **genitore dall'app
Genitore** o dal portale. Due tipi:

| Tipo | Riceve | Non vede mai |
|---|---|---|
| **Bullismo / cyberbullismo** | referente bullismo, coordinatore della classe, dirigente e vicepreside | gli altri docenti, gli altri studenti e famiglie |
| **Comportamento scorretto di un docente** | dirigente e vicepreside, coordinatore della classe (se non è lui il docente segnalato), genitori dello studente | **il docente segnalato**, gli altri docenti |

- **Chi segnala è noto a chi riceve**, non al segnalato e non ad altri. L'anonimato completo non si
  promette: la scuola deve poter ascoltare chi segnala e un'accusa anonima su una persona non si
  può verificare.
- I **genitori sono sempre informati** delle segnalazioni dello studente alla scuola, anche se
  è maggiorenne. Lo studente lo legge prima di inviare. Fa eccezione solo «Voglio parlare con
  qualcuno», che mostra i numeri di aiuto e non avvisa nessuno.
- Il **docente segnalato** è escluso dai destinatari **anche** se è coordinatore, referente o
  vicepreside; se è il dirigente, la segnalazione va ai vicepresidi e l'app indica di rivolgersi
  anche all'Ufficio scolastico regionale.
- Ogni segnalazione ha numero, stato (ricevuta, presa in carico, chiusa con motivo) e registro
  di ogni accesso (eduwisp-audit). Chi segnala vede lo stato, non le note interne.
- **Nessuna decisione automatica**: niente classifiche, punteggi o sanzioni generate dal sistema.
- Il «vedi come» dell'amministratore **non** apre le segnalazioni; l'amministratore di sistema le
  vede solo se ha anche un ruolo nella scuola.
- Conservazione: **bullismo e cyberbullismo** fino alla fine prevista della **quinta superiore**
  dello studente (calcolata dalla classe attuale o, senza classe, dall'età; mai meno di un anno
  dopo la chiusura; si rinvia se lo studente è ancora iscritto). Le segnalazioni **sui docenti**:
  chiusura più **1 anno**. Poi cancellazione. Testo cifrato a riposo con `eduwisp_users.cifratura`.

### 3. Dove sta il codice

- Modulo server **`eduwisp-wellbeing`** (scuola, il repository già previsto per il cyberbullismo) con le regole sui destinatari e i test
  di isolamento, come per le altre funzioni della famiglia.
- **eduwisp-family**: tipo di avviso «richiesta di aiuto», solo per i genitori.
- App: **figlio** (Android e computer), **Studente**, **Genitore**, **Scuola** (per chi riceve).

### 4. Versione nei negozi di app

Nessuna parte richiede permessi speciali: tutto resta uguale nelle versioni per Google Play e App
Store. La chiamata al 112 usa il compositore del telefono, senza permessi.

## Conseguenze

- Serve aggiornare la [DPIA](../sicurezza-privacy/dpia-controllo-familiare.md) e l'informativa
  delle scuole: le segnalazioni possono contenere dati delicati (GDPR art. 9).
- La scuola deve indicare il referente per il bullismo: nuovo campo nell'istituto e nel ruolo.
- Il rischio di **segnalazioni false** su un docente si gestisce con il nome di chi segnala noto
  al dirigente e la procedura della scuola, non con filtri automatici.

## Risposte di Michele (28 dicembre 2026)

1. Le segnalazioni dello studente alla scuola arrivano **sempre** anche ai genitori, anche se è
   maggiorenne.
2. «Voglio parlare con qualcuno» **non** avvisa i genitori e non lascia traccia.
3. Conservazione: **1 anno** dopo la chiusura, poi cancellazione.
4. Le segnalazioni sui docenti si fanno anche dal **portale web** dei genitori.

## Modifiche del 29 dicembre 2026 (scelte di Michele)

1. **Conservazione del bullismo** fino alla fine del percorso scolastico (quinta superiore): un
   episodio che si ripete negli anni deve restare riconoscibile. Le segnalazioni sui docenti
   restano un anno dopo la chiusura.
2. **Chi riguarda.** Lo studente sceglie se la segnalazione riguarda **sé stesso** o **uno o più
   compagni**: si può segnalare per chi non ha il coraggio di farlo, sia per bullismo sia per un
   docente che si comporta in modo scorretto con altri. Chi riceve la segnalazione vede la scelta.
3. **Conferma prima dell'invio.** L'app Studente spiega, prima di inviare, che la segnalazione
   **non è anonima**, chi la riceve (genitori, coordinatore, dirigente e vicepresidi, referente
   per il bullismo) e che una **segnalazione falsa fatta di proposito** è una mancanza grave che
   incide sul voto di comportamento.
