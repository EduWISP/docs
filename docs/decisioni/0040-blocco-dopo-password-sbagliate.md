---
title: "ADR-0040: Blocco dell'account dopo troppe password sbagliate"
parent: Decisioni (ADR)
nav_order: 40
---

# ADR-0040: Blocco dell'account dopo troppe password sbagliate

- **Stato:** Accettata
- **Data:** 2026-12-22

## Contesto

Il genitore accede al controllo familiare con email e password
([ADR-0038](0038-registrazione-dei-genitori.md)). La persona che ha più motivi e più
occasioni per indovinarla è spesso in casa: il figlio, che vuole togliere le regole dal
proprio telefono. La verifica in due passaggi ([ADR-0025](0025-sicurezza-dati-minori.md))
ferma chi conosce solo la password, ma la password indovinata va comunque considerata
compromessa, e il genitore deve saperlo.

Il limite di richieste di nginx e CrowdSec ([ADR-0037](0037-crowdsec-blocco-al-bordo-multi-lapi.md))
rallentano chi prova da Internet, non chi prova poche volte con calma dalla stessa casa.

## Decisione

Dopo **5 password sbagliate di seguito** l'account si **blocca**:

1. Nessun accesso, né dall'app né dal sito, **neanche con la password giusta**.
2. Al titolare arriva un'email con un **link per scegliere una nuova password**, valido
   24 ore. Il token si conserva solo come hash. Se il link scade, il primo tentativo di
   accesso successivo ne spedisce uno nuovo.
3. La nuova password deve essere diversa dalla precedente, di almeno 12 caratteri. Quando
   viene salvata l'account si sblocca e **tutti i telefoni collegati vengono scollegati**:
   si rientra con la nuova password e il codice di verifica.

Un accesso riuscito azzera il conteggio.

### Scelte

- **I telefoni già collegati continuano a funzionare durante il blocco.** Altrimenti
  basterebbe sbagliare apposta cinque volte per spegnere il controllo familiare sul telefono
  del genitore. Il blocco ferma i nuovi accessi, non le regole già in vigore.
- **La risposta all'accesso è sempre la stessa**: «Nome utente o password non corretti. Dopo
  troppi tentativi sbagliati l'account si blocca e arriva un'email per scegliere una nuova
  password.» Non rivela se l'account esiste, se è bloccato, né se la password provata era
  giusta.
- **Lo sblocco passa dall'email, non dal tempo.** Un blocco a tempo inviterebbe a riprovare
  il giorno dopo; l'email avvisa il genitore che qualcuno ci ha provato.
- **Senza email**, l'account bloccato lo sblocca l'amministratore dell'istanza, che riceve
  un avviso. Il pannello ha la voce «Blocchi per password sbagliate».
- La soglia è un'impostazione (`eduwisp_login_lock_attempts`). È accesa (5) sulle istanze con
  il controllo familiare, spenta (0) sulle altre.

Il blocco vive nel modulo di base `eduwisp-users`, insieme all'accesso delle app, e vale
per ogni account dell'istanza in cui è acceso.

## Conseguenze

- Chi conosce l'email di un genitore può bloccarne l'account sbagliando apposta. Il danno è
  limitato: i telefoni restano collegati e lo sblocco richiede solo l'email. È lo stesso
  compromesso dei servizi che bloccano dopo pochi tentativi.
- Il genitore viene a sapere dei tentativi, e il figlio non può continuare a provare.
- Il link della nuova password non finisce nei registri di nginx, come i link della
  registrazione.
