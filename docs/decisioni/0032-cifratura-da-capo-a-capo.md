---
title: "ADR-0032: Cifratura da capo a capo nel controllo familiare"
parent: Decisioni (ADR)
nav_order: 32
---

# ADR-0032: Cifratura da capo a capo nel controllo familiare

- **Stato:** Proposta (direzione approvata da Michele Salerno il 2026-12-03; progetto da approvare, nessun codice scritto)
- **Progetto:** [bozza del 27 dicembre 2026](/docs/sicurezza-privacy/cifratura-da-capo-a-capo/), da sottoporre alla revisione esterna.
- **Data:** 2026-12-03

## Contesto

Oggi posizione ed elenco delle app sono cifrati nel database, ma la chiave sta sul server: chi lo amministra può leggerli. Per dati di minori serve che nemmeno chi ospita il server possa farlo.

## Decisione

1. **Le chiavi private restano sui dispositivi** (Android Keystore dove possibile). Il server conserva e inoltra dati che non sa aprire.
2. **Dal figlio ai genitori:** ogni dato è cifrato per ciascun telefono dei familiari autorizzati.
3. **Dai genitori al figlio:** regole cifrate e **firmate**. Il dispositivo del figlio rifiuta quelle senza una firma valida o più vecchie delle attuali.
4. **Fiducia senza il server:** il collegamento con il **QR** scambia le impronte delle chiavi da schermo a schermo, così un server compromesso non può inserirsi. Un telefono nuovo va approvato da un familiare già collegato o con il codice di recupero, e tutti lo vedono, anche il figlio.
5. **Nessuna crittografia inventata:** algoritmi e librerie libere note e mantenute, scelte con un prototipo. **Revisione crittografica esterna** prima di usare dati veri.
6. **Si comincia dalla posizione**, poi uso delle app, elenco delle app, luoghi, rubrica e richieste.
7. **Dati minimi e conservazione breve** anche se cifrati.

## Perdita dei telefoni

| Caso | Effetto |
|---|---|
| Un telefono perso, un altro familiare collegato | Nessuna perdita: approva il telefono nuovo |
| Telefono perso, codice di recupero disponibile | Nessuna perdita |
| Persi tutti i telefoni e il codice | Lo storico sul server non si legge più; si ricollega il dispositivo del figlio e si ricomincia |

I dati **sul** telefono del figlio non sono coinvolti. Finché non si ricollega restano le ultime regole, con le emergenze sempre libere. Il modo sicuro di ricollegarlo è da progettare.

## Limiti da risolvere o dichiarare

- **Metadati:** il server vede account, orari, indirizzi IP e dimensione dei messaggi.
- **Mappe:** oggi le tessere passano dal server, e le coordinate richieste rivelano la zona. Con questa cifratura serve un'altra soluzione, per esempio aree scaricate sul telefono.
- **Portale web e assistenza** non possono mostrare i dati.
- **Controlli fatti oggi dal server** (totali di tempo, avvisi): vanno spostati sui dispositivi.
- **Aggiornamenti delle app:** un'app modificata può leggere i dati. Servono firma protetta e build riproducibili.
- Chi ha in mano il telefono sbloccato di un genitore vede i dati.

## Alternative considerate

- **Cifratura con chiave sul server (oggi):** protegge dal furto del database, non da chi amministra il server.
- **Passphrase scelta dal genitore:** spesso debole o dimenticata.
