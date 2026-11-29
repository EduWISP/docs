---
title: "ADR-0023: App per lo studente sul tablet della scuola"
parent: Decisioni (ADR)
nav_order: 23
---

# ADR-0023: App per lo studente sul tablet della scuola

- **Stato:** Accettata
- **Data:** 2026-11-29

## Contesto

L'[ADR-0022](0022-app-mobili.md) prevede un'app per gli studenti (`eduwisp-app-studente`). Gli studenti, in gran parte minorenni, **non hanno un account** in EduWISP: il server li riconosce solo attraverso il tablet personale che la scuola ha affidato a ciascuno ([ADR-0018](0018-interfaccia-per-ruoli.md)). Il DPC sul tablet ha già una schermata minima con le app sospese, «Chiedi alla scuola» ([ADR-0021](0021-richieste-di-app.md)), le app obbligatorie e la scelta dello studente maggiorenne sull'accesso dei familiari. Mancano una vista chiara delle proprie app, l'esito delle richieste e una spiegazione delle regole adatta all'età.

## Decisione

1. **Solo sul tablet della scuola.** L'app gira solo sui tablet personali gestiti da EduWISP. Non va sui telefoni personali e **non è pubblicata su Google Play**: la distribuisce il server EduWISP della scuola e la installa il DPC come le app obbligatorie ([ADR-0020](0020-app-obbligatorie.md)). Sui tablet condivisi le richieste di app non partono ([ADR-0021](0021-richieste-di-app.md)) e l'app lo spiega.
2. **Nessun account e nessuna password per lo studente.** L'identità è l'assegnazione del tablet. L'app **non ha accesso a Internet**: parla solo con il DPC sullo stesso tablet, che conserva la credenziale del dispositivo e comunica con il server ([protocollo v0](https://github.com/EduWISP/eduwisp-protocol)).
3. **Canale riservato con il DPC.** Il DPC espone i dati con un'interfaccia locale protetta da un permesso di livello `signature`. La possono usare solo le app firmate con **la stessa chiave del DPC**, cioè le app del progetto per il tablet.
4. **Cosa vede e fa lo studente:**
   - **le mie app:** consentite, obbligatorie e sbloccate in quel momento dal docente, con l'orario di fine dello sblocco; le app vietate con il motivo generale (social, VPN, Tor…);
   - **le mie richieste:** stato e data, **motivazione della decisione del docente**, e se la famiglia ha dato un **parere favorevole** (sì o no, **senza il testo** scritto dai familiari né il nome del docente); una nuova richiesta parte come da ADR-0021;
   - **la mia famiglia:** dai 18 anni, la scelta sull'accesso dei familiari, con conferma del blocco schermo (ADR-0018);
   - **regole e privacy:** cosa la scuola può fare sul tablet, cosa viene registrato e cosa no, in un linguaggio adatto all'età.
5. **Visibilità della motivazione.** La motivazione del docente diventa visibile anche allo studente a cui si riferisce. Il portale lo dice al docente quando decide. I pareri dei familiari restano visibili a docenti, coordinatore, dirigente e famiglia (ADR-0021).
6. **Minimizzazione.** L'app non salva dati propri: legge ogni volta quelli che il DPC ha già ricevuto con la policy. Niente statistiche, pubblicità, servizi di terzi, posizione o fotocamera.
7. **Lingue:** italiano, con l'inglese come seconda lingua.

## Alternative considerate

- **Account dello studente con password, anche sul telefono personale:** più dati personali, password da gestire per bambini e ragazzi, e la pubblicazione su Google Play con il programma per le app destinate ai minori. Scartata per ora.
- **Tutto dentro il DPC:** più semplice, ma mescola il motore delle regole con l'interfaccia e va contro il repository separato previsto dall'ADR-0022. Scartata; la schermata del DPC resta come riserva.

## Conseguenze

- Protocollo v0: nella policy, campi facoltativi delle richieste di app `decided_at`, `reason` e `family_support`.
- `eduwisp-apps`: la policy del tablet riporta questi campi; `eduwisp-portal`: avviso al docente che lo studente vedrà la motivazione.
- `eduwisp-android-dpc`: interfaccia locale per l'app dello studente, protetta dalla firma.
- Nuovo repository `eduwisp-app-studente`; un'unica chiave di firma per le app del tablet, conservata nel vault.
- Informativa dell'app per gli studenti, in italiano e in inglese.
- **Telefono personale dello studente:** non riguarda questa app. Se la famiglia lo sceglie, lo aggiunge al **controllo familiare completo** ([ADR-0014](0014-family-control-facoltativo-multipiattaforma.md)) dall'app Famiglia, con dati separati da quelli della scuola.
