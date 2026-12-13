---
title: Governance e contributi
parent: Progetto
nav_order: 3
---

# Governance e contributi

## Comunità

EduWISP aspira a essere un progetto comunitario, con decisioni documentate e processi trasparenti.

## Responsabile del progetto

Il responsabile del progetto è **Michele Salerno**, fondatore di EduWISP ([ADR-0012](../decisioni/0012-responsabile-del-progetto.md)). Ha l'ultima parola sulle decisioni, nomina i responsabili dei moduli ed è titolare del nome e del logo EduWISP.

## Ruoli

- Maintainer.
- Responsabili dei moduli (*module owner*): ogni modulo ha un proprio repository e può essere preso in carico in modo indipendente ([ADR-0010](../decisioni/0010-un-repository-per-modulo.md)).
- Revisori tecnici.
- Referenti documentazione.
- Referenti sicurezza e privacy.
- Community contributors.

## Processo decisionale

Le proposte dovrebbero essere discusse pubblicamente, motivate e registrate. Le decisioni architetturali rilevanti sono documentate con Architecture Decision Records (ADR) nel [registro delle decisioni](../decisioni/index.md).

## Uso dell'intelligenza artificiale

Gli strumenti di IA (per esempio assistenti alla scrittura di codice e di documentazione) sono **ammessi, ma solo se usati in modo responsabile**. Nello sviluppo di EduWISP l'IA è un **ausilio sotto stretto controllo umano**, mai un decisore. Le regole, nello spirito di progetti affini come OpenWISP:

- **Sempre controllo umano, solo su indicazione di una persona.** L'IA non agisce di propria iniziativa; **nessuna decisione è presa dall'IA.** Ogni scelta — tecnica, di progetto, di sicurezza e di privacy — è presa e verificata da persone, e l'ultima parola è del responsabile del progetto.
- **Chi contribuisce capisce, prova e sa spiegare ogni modifica che invia.** Se non sei in grado di spiegare, mantenere e verificare il codice che proponi, non aprire la pull request. La responsabilità è sempre della persona, a prescindere dagli strumenti usati.
- **L'IA non è autrice né co-autrice.** L'unico autore di ogni contributo è la persona che lo firma (DCO); commit, pull request, issue e rilasci **non riportano mai l'IA** come autore o co-autore.

L'abuso di questi strumenti può portare alla limitazione temporanea dei contributi e, se reiterato, al blocco permanente. Questa trasparenza è un impegno esplicito, a maggior ragione perché il software riguarda dispositivi usati da minori.

## Canali

- **[Discussions](https://github.com/EduWISP/docs/discussions):** idee, domande, confronto aperto.
- **[eduwisp-sviluppo](https://groups.google.com/g/eduwisp-sviluppo):** gruppo di discussione via email sullo sviluppo, aperto a tutti.
- **[eduwisp-tester](https://groups.google.com/g/eduwisp-tester):** tester delle app Android su Google Play; iscrizione su richiesta, solo dati fittizi.
- **[Issue](https://github.com/EduWISP/docs/issues):** proposte concrete (requisiti, verifiche Android, privacy, documentazione) tramite i modelli disponibili.
- **Pull request:** modifiche alla documentazione e nuovi ADR.

Le regole operative sono in [CONTRIBUTING](https://github.com/EduWISP/.github/blob/main/CONTRIBUTING.md) e il [Codice di condotta](https://github.com/EduWISP/.github/blob/main/CODE_OF_CONDUCT.md) vale per tutti gli spazi del progetto.

## Contributi nella fase attuale

Sono particolarmente utili:
- revisione dei requisiti;
- analisi di compatibilità Android Enterprise;
- casi d'uso scolastici;
- revisione privacy e sicurezza;
- miglioramenti alla documentazione.

## Licenza

Codice AGPL-3.0-or-later con termini aggiuntivi di attribuzione e tutela del nome; documentazione CC BY-SA 4.0; nome e logo esclusi ([ADR-0006](../decisioni/0006-licenza.md), [politica del marchio](marchio.md)). I contributi richiedono il DCO.
