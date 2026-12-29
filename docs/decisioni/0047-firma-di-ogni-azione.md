---
title: "ADR-0047: firma di ogni azione e registro a catena"
parent: Decisioni
---

# ADR-0047: firma di ogni azione e registro a catena

- **Stato:** Accettata (29 dicembre 2026, approvata da Michele)
- **Data:** 29 dicembre 2026

## Contesto

Docenti, coordinatori e dirigenti sono utenti registrati. Michele vuole che **ogni azione** su
segnalazioni e SOS (prendere in carico, scrivere una nota, «sto andando», chiudere, archiviare,
estrarre per le autorità) sia **firmata**, così da sapere con certezza chi ha fatto cosa e
quando, anche davanti alle autorità. Vincolo di Michele: **solo strumenti open source e gratuiti**,
nessun fornitore di firma qualificata a pagamento.

## Decisione

1. **Chiave di firma nel telefono.** Al primo accesso l'app Scuola crea una coppia
   di chiavi nel chip sicuro del telefono (Android Keystore, Secure Enclave su iPhone): la
   chiave privata non esce mai dal dispositivo e non si può copiare. La chiave pubblica viene
   registrata sul server insieme all'utente e al dispositivo.
2. **Ogni azione firmata.** L'app firma (ECDSA P-256) un riassunto dell'azione: chi, quale
   oggetto, cosa, quando, e l'impronta del testo. Prima della firma il telefono chiede impronta
   digitale, volto o PIN. Il server verifica la firma e rifiuta un'azione non firmata o firmata
   da una chiave revocata.
3. **Registro a catena.** Ogni voce del registro degli accessi (eduwisp-audit) contiene
   l'impronta SHA-256 della voce precedente. Togliere o cambiare una voce rompe la catena e si
   vede. Ogni giorno il server pubblica l'ultima impronta nel registro di sistema e la invia
   al server di backup, così nemmeno chi amministra il server può riscrivere la storia senza
   che si noti.
4. **Dal web.** Dal pannello web la firma usa la verifica in due passaggi già obbligatoria più
   la conferma della password per gli atti importanti (archiviazione, estrazione).
5. **Verifica indipendente.** Un comando (`verifica_registro`) controlla catena e firme e
   produce un rapporto da allegare a un'estrazione per le autorità.
6. **Chiave persa o telefono cambiato:** la vecchia chiave si revoca (resta valida per le
   azioni già firmate), la nuova si registra al nuovo accesso.

## Valore legale

È una **firma elettronica avanzata** (Regolamento eIDAS art. 26; CAD art. 20 e 21) se
l'identificazione dell'utente all'iscrizione è fatta di persona dalla segreteria: chiave
legata in modo univoco alla persona, sotto il suo solo controllo, con rilevazione di ogni
modifica. Non è una firma qualificata: scelta voluta, per restare open source e gratuiti.

## Versione nei negozi di app

Nessuna differenza: Android Keystore e Secure Enclave sono disponibili anche alle app pubblicate
su Google Play e App Store.

## Conseguenze

- L'app Scuola e i moduli wellbeing e audit cambiano; le azioni dei vecchi telefoni
  senza chiave vengono rifiutate dopo un periodo di passaggio.
- La DPIA va aggiornata: chiavi pubbliche e firme sono dati personali conservati come il
  registro.

## Stato dell'attuazione

- Registro a catena con controllo giornaliero: piattaforma 1.0.15.
- Chiave nel telefono, conferma con impronta o PIN, verifica sul server e firma nel registro:
  piattaforma 1.0.16 e app Scuola (prossima versione). Periodo di passaggio fino al
  28 gennaio 2027.
- Da fare: copia giornaliera dell'ultima impronta sul server di backup oltre ai log remoti;
  firma dal web (verifica in due passaggi più password).

## Risposte di Michele (29 dicembre 2026)

1. **Firma solo il personale della scuola** (docenti, coordinatori, referenti, dirigenza,
   amministratore IT). I genitori vengono solo informati; per approfondire si rivolgono al
   dirigente. Le loro segnalazioni restano protette dall'accesso con verifica in due passaggi.

2. **Periodo di passaggio: 30 giorni.** Dopo, le azioni dei telefoni senza chiave vengono
   rifiutate.
