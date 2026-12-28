---
title: "ADR-0045: SOS a scuola con la zona sulla pianta"
parent: Decisioni (ADR)
nav_order: 45
---

# ADR-0045: SOS a scuola con la zona sulla pianta

- **Stato:** Accettata (28 dicembre 2026)
- **Data:** 2026-12-28

## Contesto

Chi subisce bullismo spesso è solo in un posto poco sorvegliato (bagno, scala di servizio, spogliatoio) e non riesce a telefonare. Michele ha chiesto un tasto «SOS» che mandi la posizione precisa ai docenti e ai genitori. Planimetrie, zone e beacon esistono già nel modulo `eduwisp-school` ([SOS a scuola: planimetrie e beacon](../sicurezza-privacy/sos-planimetrie-beacon.md)); mancano il tasto, l'invio e la ricezione. Il GPS dentro un edificio sbaglia di decine di metri: serve la **zona** sulla pianta.

## Decisione

1. **Da dove parte.** Dal tablet personale dello studente, nell'app Studente: un pulsante SOS che si attiva **tenendolo premuto 2 secondi** (difficile da premere per sbaglio, discreto). Nessuna conferma in più: parte subito. Per 10 secondi lo studente può annullarlo («era un errore»), poi resta. Dai tablet condivisi l'SOS non parte (non si sa chi è).
2. **Come si trova la posizione.** Solo al momento dell'SOS l'app di gestione del tablet ascolta i beacon per circa 4 secondi e manda al server le letture (identificativo e potenza). Il server calcola punto e zona sulla pianta (media pesata dei 3 beacon più vicini). Senza beacon l'SOS parte lo stesso, con «posizione non disponibile». Nessun tracciamento continuo; le letture non si conservano, solo il risultato.
3. **Chi lo riceve.** Subito, sulla pagina SOS attiva delle app e del portale:
   - tutti i **docenti** dell'istituto e la **dirigenza** (dirigente e vicepresidi), perché chi è più vicino possa andare;
   - i **genitori** dello studente.
   Vedono nome dello studente, classe, zona e il punto sulla pianta. Non lo vedono l'amministratore IT (se non è anche docente) né le altre famiglie.
4. **Gestione.** Il primo che risponde preme «Sto andando», così gli altri sanno che qualcuno si muove; chi arriva lo chiude con una riga di esito. Un SOS non chiuso resta in cima per tutti finché non si chiude.
5. **Dati.** SOS cifrato come le segnalazioni (testo dell'esito), ogni apertura nel registro delle azioni, cancellazione un anno dopo la chiusura. La posizione resta dentro la scuola: è una zona della pianta, non GPS, e la famiglia la vede solo per il proprio figlio.
6. **Consegna immediata.** Le app oggi controllano le novità al massimo ogni 15 minuti (ADR-0022, nessun servizio di notifica di Google o Apple): **non basta per un SOS**. Nella prima versione le app aperte controllano ogni 15 secondi e mostrano l'SOS a tutto schermo con suono; per la consegna anche ad app chiusa si propone un servizio di notifica **ospitato sulla scuola** (UnifiedPush con un server ntfy sul server della scuola), da decidere a parte.

### Versione nei negozi di app

L'ascolto dei beacon è nell'app di gestione del tablet, che non va nei negozi. Una futura app Studente da negozio potrebbe ascoltarli da sola con il permesso Bluetooth chiesto allo studente; l'invio e la ricezione restano uguali.

## Conseguenze

- `eduwisp-protocol`: messaggio `sos` (letture dei beacon).
- `eduwisp-wellbeing`: SOS, destinatari, calcolo della zona, API per tablet e app.
- `eduwisp-android-dpc`: ascolto dei beacon solo al momento dell'SOS.
- App **Studente** (pulsante), **Scuola** e **Genitore** (ricezione), portale.
- I beacon vanno comprati e installati dalla scuola; senza, l'SOS arriva ma senza zona.

## Scelte confermate

1. Destinatari: tutti i docenti dell'istituto (in un SOS conta chi è più vicino, e non si sa chi sia in quale plesso in quel momento).
2. Il gesto: pressione lunga di 2 secondi.
3. Consegna ad app chiusa: server ntfy sulla scuola (UnifiedPush), da preparare in un secondo momento.


## Modifiche del 29 dicembre 2026

- L'SOS è un **allarme di pericolo**: la notifica d'allarme sul telefono di docenti, dirigenza e
  genitori mostra **subito la zona** sulla pianta. La zona arriva dal server con le credenziali
  dell'app, mai nel messaggio push ([ADR-0046](0046-notifiche-push-ntfy.md)).
- **Archiviazione, mai cancellazione.** Un SOS non si cancella: chi lo chiude lo **archivia**
  scegliendo l'esito (pericolo reale, falso allarme, infondato, errore dello studente, altro) e
  spiegando **perché** (per falso e infondato almeno 20 caratteri). Anche l'SOS annullato dallo
  studente resta archiviato come errore.
- **Firma di chi archivia.** Chi archivia conferma con la propria password; il server sigilla
  autore, data, esito e motivazione (HMAC-SHA256), così ogni modifica successiva si riconosce.
  È una firma elettronica semplice; la firma digitale qualificata (CNS o firma remota) si
  potrà aggiungere in seguito.
- **Sempre recuperabile dalle autorità** con l'estrazione dell'amministratore IT (sotto).
- **In futuro**: inoltro dell'allarme alle autorità (per esempio il 112), da decidere con un ADR
  a parte insieme a loro.

## Estrazione per le autorità (29 dicembre 2026)

- L'amministratore IT estrae segnalazioni e SOS dal server con il comando
  `estrai_per_autorita`, **solo su richiesta scritta** di un'autorità o del dirigente: il
  riferimento della richiesta è obbligatorio.
- Il file (JSON, leggibile solo da root) contiene testi, note interne, esiti e firme; se ne
  stampa l'impronta SHA-256 da riportare nel verbale di consegna.
- Ogni estrazione resta nel **registro degli accessi** e **blocca la cancellazione** di quanto
  estratto finché il blocco non viene tolto (`--sblocca`).
- **Dirigente e vicepresidi ricevono un'email** con riferimento, numero di elementi e impronta,
  mai il contenuto.
- **Conservazione:** tenere gli SOS senza limite di tempo è una scelta da motivare nel registro
  dei trattamenti e nella DPIA (principio di limitazione della conservazione del GDPR): va
  sottoposta al DPO.
