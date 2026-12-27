---
title: "ADR-0025: Sicurezza massima per i dati dei minori"
parent: Decisioni (ADR)
nav_order: 25
---

# ADR-0025: Sicurezza massima per i dati dei minori

- **Stato:** Accettata (prototipo con soli dati fittizi)
- **Data:** 2026-11-30

## Contesto

Con il controllo familiare completo ([ADR-0024](0024-controllo-familiare-completo.md)) EduWISP tratta la **posizione attuale** e l'uso del telefono di minori. Michele Salerno ha chiesto che server e app siano «al massimo della sicurezza». Una revisione del 30 novembre 2026 ha trovato questi punti deboli:

- accesso dei genitori con la sola password;
- app Famiglia apribile da chiunque avesse in mano il telefono sbloccato;
- posizione in chiaro nel database;
- nessuna traccia di chi l'ha vista;
- PIN del genitore a 4 cifre sul telefono del figlio;
- nessun controllo automatico delle dipendenze e del codice.

## Decisione

1. **Verifica in due passaggi (TOTP, RFC 6238)** per tutti gli account, **obbligatoria per il controllo familiare**. Funziona con qualsiasi app di autenticazione (per esempio Aegis o FreeOTP, libere), senza SMS e senza servizi di terzi.
   - Il segreto è cifrato nel database; 10 codici di recupero monouso, salvati solo come impronte.
   - Lo stesso codice non vale due volte; dopo 5 errori la verifica si blocca per 15 minuti.
   - Vale nelle app, nel portale e nell'amministrazione, che passa dall'accesso del portale.
   - Attivandola, gli altri telefoni che avevano solo la password devono rifare l'accesso.
   - Chi amministra la piattaforma può solo azzerarla, per un telefono perso; il segreto non lo vede mai.
   - Esenti solo gli account in sola lettura degli ambienti di prova, che contengono solo dati fittizi.
2. **Cifratura dei campi sensibili** con AES-256-GCM. Le chiavi stanno in un file del server, fuori dal database, e sono incluse nel backup cifrato; se ne tiene anche una copia fuori dal server.
   - Ogni valore cifrato è legato al suo campo.
   - Le chiavi ruotano senza perdere i dati.
   - Si cifrano la posizione e i segreti TOTP.
3. **Registro degli accessi alla posizione**: chi l'ha vista e quando, senza coordinate. Lo vedono i familiari, si cancella dopo 90 giorni.
4. **App EduWISP Famiglia**:
   - il controllo familiare si apre solo dopo impronta, volto o PIN del telefono, e solo se il telefono ha un blocco schermo;
   - si blocca di nuovo dopo un minuto in sottofondo;
   - niente screenshot, registrazioni o anteprime nelle schermate riservate;
   - gli appunti con i segreti sono marcati come riservati.
5. **Rete delle app**: solo HTTPS e solo autorità di certificazione di sistema, così un certificato aggiunto sul telefono non basta a intercettare.
   - Per i server del progetto (`eduwisp.org`) le chiavi delle radici ISRG di Let's Encrypt sono fissate.
   - Il vincolo scade a metà 2028, così un cambio di catena non blocca mai le app.
   - I server delle scuole, con domini loro, usano le autorità di sistema.
6. **PIN del genitore** sul telefono del figlio:
   - almeno 6 cifre, non banali;
   - PBKDF2-SHA256 con 600.000 giri (OWASP), calcolato fuori dal thread dell'interfaccia;
   - i PIN vecchi restano validi e si ricalcolano al primo uso.
7. **Controlli automatici** nei repository che trattano dati di minori:
   - CodeQL (`security-extended`);
   - pip-audit sulle dipendenze Python;
   - regole di sicurezza di ruff (`S`, derivate da Bandit);
   - Dependabot per dipendenze e GitHub Actions.
8. **Trasparenza:** il punto 8 dell'ADR-0024 resta valido, perché la scuola non vede mai posizione e mappe. Si aggiunge una bozza di [DPIA](../sicurezza-privacy/dpia-controllo-familiare.md) da completare con un esperto prima di qualsiasi uso reale.

## Conseguenze

- I genitori devono installare un'app di autenticazione: la guida nell'app lo spiega in due passi, con il pulsante che apre direttamente l'app.
- Chi perde telefono e codici di recupero deve chiedere l'azzeramento all'amministratore.
- Fatto dopo la stesura:
  - CSP sul portale (dicembre 2026, su tutti i server del progetto);
  - [revisione esterna della sicurezza (test di penetrazione)](../sicurezza-privacy/test-di-penetrazione.md): eseguita il 2026-12-10, postura buona, nessun rilievo grave o critico;
  - verifica della cifratura del disco (27 dicembre 2026, server installati dalla ISO): database,
    configurazione, certificati, log e backup locali stanno nella partizione cifrata (LUKS2,
    AES-XTS 512 bit, argon2id, apertura con Tang o TPM); la swap è cifrata con una chiave nuova a
    ogni avvio. Sul sistema in chiaro restano il sistema operativo, i log di audit e la cache di Borg;
  - Lynis a 80/100 su demo e family (27 dicembre 2026; prima 76 e 75);
  - verifica in due passaggi dal browser (piattaforma 1.0.5): pagina «Sicurezza» con il QR e codice
    chiesto anche dalle amministrazioni `/school/` e `/family/`, che senza portale prima
    chiedevano solo la password.

## Alternative considerate

- **SMS:** costoso e meno sicuro (SIM swap); richiede un fornitore terzo. Scartato.
- **Passkey/WebAuthn:** ottime, ma più complesse da offrire su server delle scuole con domini diversi e nelle app senza servizi Google. Da valutare in futuro.
- **Pinning del certificato del server:** con Let's Encrypt la chiave cambia a ogni rinnovo. Si fissano le radici, con scadenza.
