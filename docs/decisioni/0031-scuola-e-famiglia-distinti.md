---
title: "ADR-0031: Scuola e controllo familiare, due progetti distinti"
parent: Decisioni (ADR)
nav_order: 31
---

# ADR-0031: Scuola e controllo familiare, due progetti distinti

- **Stato:** Accettata (punti 1–3 e 6 in vigore: server, database, ISO e istanze separati, family.eduwisp.org solo famiglia). I punti 4 e 5 restano condizioni: niente server della famiglia ospitato a scuola finché non ci sono l’[ADR-0032](0032-cifratura-da-capo-a-capo.md), una verifica esterna e i ruoli privacy per iscritto.
- **Data:** 2026-12-03

## Contesto

La gestione dei tablet della scuola e il controllo familiare hanno finalità, titolari e dati diversi. L'[ADR-0024](0024-controllo-familiare-completo.md) separa già i server. Michele Salerno vuole due progetti distinti, con la scuola che può promuovere il controllo familiare ed eventualmente ospitarne il server.

## Decisione

1. **Separati:** server, database, account, ISO, informative, DPIA e versioni. Le librerie comuni restano condivise.
2. **La scuola può promuovere:** guide, incontri, ISO. L'adesione è libera, senza vantaggi o svantaggi per lo studente.
3. **La scuola non sa quali famiglie lo usano** e non riceve dati, nemmeno aggregati.
4. **La scuola può ospitare il server solo se non può leggerne i dati:** dopo la cifratura da capo a capo dell'[ADR-0032](0032-cifratura-da-capo-a-capo.md) e una verifica esterna. Fino ad allora l'hosting a scuola è vietato.
5. Anche con dati cifrati chi ospita vede i **metadati** (account, orari, indirizzi IP). Servono quindi ruoli privacy definiti per iscritto e una valutazione prima di cominciare.
6. L'abbinamento tra studente e figlio resta solo sul telefono del genitore ([ADR-0026](0026-tutti-i-dispositivi-del-figlio.md)).

## Alternative considerate

- **Un solo progetto:** meno lavoro, ma mescola titolari e finalità diverse.
- **Hosting a scuola con i dati leggibili dal server:** contrasta con l'ADR-0024, perché chi amministra il server può arrivarci.

## Da verificare con un legale e un DPO

Ruoli di titolare e responsabile, base giuridica, promozione da parte della scuola e conservazione dei metadati.
