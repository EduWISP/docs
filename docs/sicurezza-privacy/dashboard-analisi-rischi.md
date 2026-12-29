---
title: Dashboard dei server, analisi dei rischi
parent: Sicurezza e privacy
nav_order: 12
---

# Dashboard dei server: analisi dei rischi

La dashboard ([ADR-0044](../decisioni/0044-interfaccia-ad-albero.md), punto 4) vede e gestisce
tutti i server EduWISP di una rete e può anche reinstallarli. È il punto con più privilegi di
tutto il progetto: chi la controlla controlla la scuola. Questa analisi viene **prima** del
codice e fissa le regole che il codice deve rispettare.

## Cosa si protegge

| Bene | Perché conta |
|---|---|
| Dati di studenti e famiglie sui server | Dati di minori: il danno di una fuga è il più grave |
| Disponibilità dei server | Senza server, niente SOS, niente controllo dei tablet |
| Archivi di backup | L'ultima difesa: se si perdono insieme ai server, si perde tutto |
| Registro degli accessi (a catena) | Prova di chi ha fatto cosa, anche per le autorità |
| Chiavi della dashboard | Aprono tutti i server |

## Chi potrebbe attaccare e da dove

1. **Dall'esterno, via Internet.** La dashboard non deve essere raggiungibile: è la difesa principale.
2. **Dalla rete della scuola.** Studenti con un PC o un tablet nella stessa rete: la dashboard
   ascolta solo sulla rete di amministrazione, separata.
3. **Un amministratore distratto o con la password rubata.** Verifica in due passaggi,
   conferme scritte a mano, ritardo annullabile per le azioni gravi.
4. **Un server già compromesso** che prova a risalire alla dashboard o agli altri server.
5. **Un aggiornamento manomesso** (ISO o playbook).

## Rischi e contromisure

| # | Rischio | Contromisura (obbligatoria) |
|---|---|---|
| R1 | Dashboard raggiunta da Internet o dalla rete degli studenti | Ascolta solo sull'indirizzo della rete di amministrazione; nftables accetta la porta solo da quella rete; mai installabile sul proxy; il controllo all'avvio si rifiuta di partire se l'indirizzo è pubblico |
| R2 | Password dell'amministratore rubata | Verifica in due passaggi obbligatoria; blocco dopo 5 tentativi; sessione breve (30 minuti di inattività) |
| R3 | Comandi arbitrari sui server | La dashboard non ha una shell: ogni chiave SSH sul server è legata a **un solo comando** (`command=` in `authorized_keys`, con `restrict`), e ogni azione è un playbook o uno script già esistente, scelto da un elenco fisso |
| R4 | Un server compromesso attacca la dashboard | La dashboard si collega ai server, mai il contrario; legge solo JSON con dimensione e campi limitati, scartando il resto; nessun dato del server finisce in un comando |
| R5 | Furto delle chiavi della dashboard | Chiavi separate per «stato» (sola lettura) e per ogni azione; chiave di reinstallazione cifrata e usabile solo dopo la seconda verifica; disco della dashboard cifrato come gli altri server |
| R6 | Reinstallazione per errore o con un account rubato | Seconda verifica in due passaggi, nome del server scritto a mano, partenza dopo 10 minuti annullabile, email all'amministratore, voce copiata subito sul backup |
| R7 | Perdita dei backup | Il server di backup non si reinstalla dalla dashboard e gli archivi non si cancellano mai da lì; la dashboard non ha chiavi di scrittura sugli archivi |
| R8 | ISO o playbook manomessi | La dashboard usa solo ISO firmate (firma verificata anche dal server prima di riavviare) e playbook a versione fissata, gli stessi delle release pubbliche |
| R9 | Azioni senza traccia | Ogni azione e ogni accesso vanno nel registro a catena della dashboard e, subito, nei log di sicurezza sul backup (ADR-0047) |
| R10 | Dashboard spenta o rotta | Non è necessaria per il funzionamento: i server vanno avanti da soli, si gestiscono anche a mano come oggi |

## Dati personali

La dashboard **non legge dati di studenti o famiglie**: vede solo lo stato tecnico (servizi,
spazio, backup, certificati, aggiornamenti, punteggio Lynis). Per questo non serve una nuova
valutazione d'impatto, ma va citata nel registro dei trattamenti come strumento di
amministrazione.

## Ordine di costruzione

1. **Sola lettura**: stato dei server con la chiave «stato». Nessuna azione.
2. **Azioni** con conferma: aggiorna, backup ora, rinnova certificato.
3. **Reinstallazione**, solo dopo che 1 e 2 sono provate.

Ogni passo ha i suoi test, compresi quelli che provano a usare una chiave per un comando
diverso dal suo.
