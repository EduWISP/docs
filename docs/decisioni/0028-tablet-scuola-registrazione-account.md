---
title: "ADR-0028: Registrazione semplice, account e fotocamera sui tablet della scuola"
parent: Decisioni (ADR)
nav_order: 28
---

# ADR-0028: Registrazione semplice, account e fotocamera sui tablet della scuola

- **Stato:** Accettata (codice in pull request aperte, provato con dati fittizi)
- **Data:** 2026-12-03

## Contesto

Le prove su un tablet vero hanno mostrato passaggi manuali inutili e tre lacune: account aggiungibili dallo studente, foto non visibili dopo lo scatto, durata dello sblocco già preselezionata.

## Decisione

1. **Assegnazione dal tablet:** dopo il QR si scrive la matricola (o nome e cognome) e **sempre** la data di nascita. Finestra di 24 ore, 5 tentativi, errore sempre uguale, assegnazioni riconoscibili dal reparto IT. Il QR di registrazione resta riservato.
2. **Account bloccati** in partenza (`accounts_config_disabled`). L'approvazione della famiglia per un account specifico è richiesta ma **non ancora realizzata**.
3. **Fotocamera e galleria** preinstallate consentite in partenza. La scuola può spegnere la fotocamera; l'amministratore può vietarle. Va motivata rispetto a RC-003 (impostazioni più protettive).
4. **Sblocco del docente** per tutta la classe, con durata da scegliere ogni volta (da 15 minuti a 4 ore); alla scadenza si richiude sul tablet.
5. **Vicepreside:** stesso ruolo e stessi permessi del dirigente, cambia solo il titolo.
6. **Telefono mai sospeso** sui tablet con SIM, per i numeri di emergenza.

## Alternative considerate

- **Solo matricola:** si indovina cambiando un numero. Scartata.
- **QR di registrazione su una pagina pubblica:** chiunque potrebbe iscrivere dispositivi. Scartata.

## Conseguenze

- Al rilascio si aggiorna **prima il server, poi il DPC**: un server vecchio rifiuta la nuova capacità `assignment:student`.
- Il blocco degli account va provato con Teams e con i servizi Google.
- A schermo acceso il tablet chiede ogni 30 secondi la sola versione della policy, così lo sblocco arriva subito. Da misurare il carico con centinaia di tablet.
