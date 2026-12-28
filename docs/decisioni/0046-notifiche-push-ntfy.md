---
title: "ADR-0046: notifiche immediate con ntfy sul server"
parent: Decisioni (ADR)
nav_order: 46
---

# ADR-0046: notifiche immediate con ntfy sul server

- **Stato:** Accettata (28 dicembre 2026, via libera di Michele alla proposta di ADR-0045 punto 3)
- **Data:** 2026-12-28

## Contesto

Le app controllano le novità al massimo ogni 15 minuti ([ADR-0022](0022-app-mobili.md)); per l'SOS ([ADR-0045](0045-sos-a-scuola.md)) le app aperte controllano ogni 15 secondi, ma **ad app chiusa l'SOS non arriva**. I servizi di notifica di Google e Apple sono esclusi ([ADR-0009](0009-solo-software-libero.md)); [ADR-0013](0013-stack-tecnologico.md) prevede già UnifiedPush come opzione.

## Decisione

1. **Un server ntfy su ogni server EduWISP**, dal pacchetto Debian `ntfy` (nessun repository esterno), installato dal ruolo Ansible. Ascolta solo su `127.0.0.1` ed è raggiungibile da fuori solo attraverso nginx, all'indirizzo `https://<sito>/push/`, con lo stesso certificato del sito. Interfaccia web di ntfy spenta.
2. **Protocollo UnifiedPush.** Sul telefono serve un'app «distributore» (ntfy, software libero, da F-Droid o Google Play) configurata con l'indirizzo `https://<sito>/push`. Le app EduWISP le chiedono un indirizzo di consegna e lo registrano sul server.
3. **Messaggi vuoti.** La notifica non contiene dati: dice solo «ci sono novità». L'app, svegliata, chiede le novità al server con le sue credenziali, come già fa. Su ntfy non passano mai nomi, testi, zone o posizioni.
4. **Accessi su ntfy:** nessun accesso anonimo per scrivere; solo il server EduWISP scrive, con un utente e una password propri, generati all'installazione. Gli argomenti hanno nomi casuali e lunghi (`up…`) e si possono solo leggere.
5. **Solo il nostro ntfy.** Il server accetta indirizzi di consegna solo del proprio `https://<sito>/push/up…`: nessun indirizzo esterno (niente richieste verso server altrui, niente ntfy.sh). Il server consegna parlando con ntfy in locale.
6. **Quando si avvisa:** SOS a scuola (docenti, dirigenza, genitori dello studente), poi segnalazioni e richieste di aiuto. Chi non ha il distributore resta con il controllo periodico e, ad app aperta, ogni 15 secondi.
7. **Indirizzo cancellato** quando l'app lo toglie (uscita, distributore disinstallato) o quando la credenziale dell'app viene cancellata; con la credenziale revocata o scaduta non si manda più nulla.

## Versione nei negozi di app

- **Google Play:** UnifiedPush e l'app ntfy sono ammessi; nulla cambia.
- **App Store (iPhone):** UnifiedPush non esiste. Una futura versione per iPhone resterebbe al controllo periodico, oppure userebbe il servizio di notifica di Apple solo con messaggi vuoti: andrà deciso con un ADR a parte.

## Conseguenze

- L'SOS arriva in pochi secondi anche ad app chiusa, a chi ha installato e configurato il distributore.
- Chi installa il telefono deve aggiungere l'app ntfy e scrivere l'indirizzo del sito: le app EduWISP mostrano se le notifiche immediate sono attive e cosa fare.
- Un servizio in più su ogni server (ntfy, poche decine di MB di memoria), con il suo database in `/var/lib/ntfy`.
- I tablet della scuola: l'app di gestione potrà installare e configurare il distributore da sola (passo successivo).
