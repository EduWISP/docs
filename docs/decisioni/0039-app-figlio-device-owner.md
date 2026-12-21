---
title: "ADR-0039: App del figlio come device owner"
parent: Decisioni (ADR)
nav_order: 39
---

# ADR-0039: App del figlio come device owner

- **Stato:** Accettata
- **Data:** 2026-12-20

## Contesto

Sul telefono del figlio l'app del controllo familiare ([ADR-0024](0024-controllo-familiare-completo.md))
oggi è **amministratore del dispositivo** (blocca la disinstallazione diretta) e usa un
**servizio di accessibilità** per far rispettare le regole. Con questi soli strumenti restano
tre buchi:

1. la **posizione** di un minorenne richiede comunque la finestra di sistema di Android
   («Consenti a … di accedere alla posizione?»), che il figlio può rifiutare;
2. il figlio può configurare una **VPN**;
3. può impostare un **DNS privato**, aggirando ogni filtro basato sul DNS (anche i filtri web
   per età che verranno).

Android risolve tutti e tre solo per l'app **device owner**, la stessa modalità che usa Family
Link e che usa già il DPC della scuola sui tablet dell'istituto.

## Decisione

L'app del figlio può essere installata come **device owner**. Quando lo è:

- per un figlio **minorenne** e **protetto** (cioè senza la rimozione consentita dal familiare):
  - restrizioni `DISALLOW_CONFIG_VPN` e `DISALLOW_CONFIG_PRIVATE_DNS`, con il DNS privato
    riportato su «automatico»;
  - disinstallazione bloccata;
  - l'app si concede da sé posizione (anche in sottofondo) e notifiche, senza finestre;
- **dai 18 anni**, o con la rimozione consentita dal familiare, tutto torna libero: niente
  restrizioni e i permessi li decide il ragazzo, come già previsto dall'ADR-0024 (posizione
  solo con il suo consenso);
- alla disinstallazione consentita l'app **lascia il ruolo** prima di togliersi.

Restano fermi i principi di sempre: l'app **non è mai nascosta** (icona e notifica sempre
visibili), le **chiamate d'emergenza** non si toccano, la scuola non vede nulla di tutto questo
([ADR-0024](0024-controllo-familiare-completo.md), punto 8).

Senza device owner l'app continua a funzionare come oggi (amministratore e accessibilità).

### Come si installa

Android concede il ruolo solo su un telefono **appena ripristinato**, prima di aggiungere
account:

- **QR** alla prima accensione (sei tocchi sulla schermata di benvenuto). Il QR, preparato
  dall'app del genitore, contiene l'indirizzo dell'APK firmato e la sua impronta, e può portare
  anche il collegamento al figlio (`eduwisp_collega`): alla prima apertura il telefono si collega
  da solo;
- in alternativa, con un computer: `adb shell dpm set-device-owner
  org.eduwisp.family/.servizio.Amministratore`. È la strada per i dispositivi senza servizi
  Google, dove il provisioning con il QR può mancare.

## Conseguenze

- Per passare a device owner un telefono già in uso va **ripristinato**: si fa con il genitore
  presente, mai da remoto.
- La generazione del QR nell'app del genitore è un lavoro a parte, da fare dopo questo ADR.
- Diventa possibile il blocco dei siti per età con avviso al genitore (da progettare in un ADR a
  sé): con la VPN e il DNS privato bloccati, il filtro non si aggira.
- Il ruolo di device owner dà all'app un potere ampio sul telefono: per questo le restrizioni si
  limitano a quelle elencate qui, e ogni restrizione nuova richiede un ADR.
