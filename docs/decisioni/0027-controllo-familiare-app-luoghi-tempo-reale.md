---
title: "ADR-0027: App, luoghi e posizione in tempo reale nel controllo familiare"
parent: Decisioni (ADR)
nav_order: 27
---

# ADR-0027: App, luoghi e posizione in tempo reale nel controllo familiare

- **Stato:** Accettata (codice in pull request aperte, provato con dati fittizi)
- **Data:** 2026-12-03

## Contesto

Dopo le prove su dispositivi veri Michele Salerno ha chiesto un controllo familiare più completo e più semplice, su marche e versioni diverse. Alcune funzioni aggiungono dati di minori rispetto all'[ADR-0024](0024-controllo-familiare-completo.md).

## Decisione

1. **App installate:** il server tiene solo l'elenco attuale (nome e pacchetto), **cifrato** e sovrascritto. Il genitore sceglie app per app: libera, bloccata o a tempo, oppure «tutte tranne quelle scelte».
2. **App nuove da approvare**, acceso in partenza. Le app presenti al collegamento restano libere; le successive restano chiuse finché il genitore non decide. L'installazione in sé non si può impedire senza *device owner*.
3. **Posizione in tempo reale** su richiesta, per 5 minuti, scritta nella notifica del figlio. Nessuno storico; la richiesta finisce nel registro degli accessi.
4. **Luoghi salvati** («casa», «nonni»), cifrati, al massimo 20. Nessun registro delle visite; il figlio vede i nomi.
5. **Tempo d'uso** contato dal servizio di accessibilità: si toglie il permesso «dati di utilizzo».
6. **PIN del genitore** scelto nella sua app: al server arriva solo l'impronta PBKDF2, conservata cifrata.
7. **Collegamento con QR.** La fotocamera si chiede solo per inquadrarlo.
8. **Emergenze:** nessuna regola blocca le app di sistema per telefonare, su nessuna marca.
9. **Android 7** e successivi. Sui sistemi senza aggiornamenti il rischio residuo va spiegato alla famiglia.

## Alternative considerate

- **Analisi dei messaggi** per parole allarmanti e **LLM sul server:** accantonate da Michele il 2 dicembre 2026.
- **Una sola app per lo studente** (scuola e famiglia): provata e scartata, le app restano separate.

## Conseguenze

- Vanno aggiornate la [DPIA](../sicurezza-privacy/dpia-controllo-familiare.md) e l'informativa per il figlio prima di qualsiasi uso reale.
- Il telefono chiede le novità ogni 20–60 secondi, perché non si usano push proprietarie: da misurare batteria e carico del server.
- Per il blocco delle chiamate vedi l'[ADR-0029](0029-controllo-familiare-chiamate.md). Restano da decidere gli avvisi di arrivo e partenza dai luoghi.
