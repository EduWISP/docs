---
title: "ADR-0029: Chiamate consentite nel controllo familiare"
parent: Decisioni (ADR)
nav_order: 29
---

# ADR-0029: Chiamate consentite nel controllo familiare

- **Stato:** Accettata (approvata da Michele Salerno il 2026-12-03; codice in pull request aperte, provato solo nell'emulatore)
- **Data:** 2026-12-03

## Contesto

Michele Salerno ha chiesto che il genitore possa bloccare le chiamate del figlio, ma che il ragazzo possa **sempre** chiamare i numeri di emergenza e le persone scelte dal genitore (genitori, fratelli, sorelle, nonni, zii), inserite in una rubrica nell'app Genitore.

## Decisione

1. **Chiamate in uscita:** con il blocco acceso partono solo le emergenze e la rubrica. Il blocco non si accende con la rubrica vuota, e l'ultimo numero non si toglie finché è acceso.
2. **Emergenze sempre libere**, con un elenco fisso nell'app (112, 113, 115, 117, 118, 114, 19696, 1522 e altri) più quelli che il telefono riconosce. Il server non può toglierli.
3. **Nel dubbio la chiamata parte:** errore dell'app, o telefono acceso e non ancora sbloccato la prima volta.
4. **Solo Android 10 o più**, con il ruolo di sistema «reindirizzamento chiamate», che chi usa il telefono conferma. Nessun permesso su contatti o registro chiamate. Dove non si può, il genitore lo legge nella sua app.
5. **Nessun registro:** non si salvano né si inviano i numeri chiamati o i tentativi bloccati.
6. **Rubrica cifrata** sul server, al massimo 50 voci: sono dati di altre persone. Il figlio la vede.
7. **Il messaggio sulle emergenze** compare al figlio solo quando il blocco delle chiamate è acceso.
8. Dai 18 anni il blocco non vale.
9. **Chiamate in arrivo sempre libere:** dopo una chiamata al 112 i soccorsi possono richiamare, anche con numero nascosto, e un'app non lo riconosce con certezza.

## Limiti

- **Chiamate in arrivo:** il genitore non può fermare chi chiama il figlio (punto 9).
- **Chiamate dentro altre app** (WhatsApp e simili): si gestiscono bloccando l'app.
- Il figlio può togliere il ruolo dalle impostazioni: il genitore riceve un avviso.

## Prove

Emulatore Android 15 con modem finto: numero non consentito annullato; 112, 118, 19696 e numero in rubrica partiti. **Manca la prova su un telefono vero con SIM**, necessaria prima del rilascio; le emergenze non si provano mai con chiamate vere.
