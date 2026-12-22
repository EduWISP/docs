---
title: "ADR-0041: Installazione automatica dalla ISO"
parent: Decisioni (ADR)
nav_order: 41
---

# ADR-0041: Installazione automatica dalla ISO

- **Stato:** Accettata
- **Data:** 2026-12-22

## Contesto

La ISO unica ([ADR-0036](0036-piu-istanze-stessa-macchina.md)) installa Scuola, Famiglia, Proxy o
Backup con un installatore grafico guidato. Per rifare una macchina servono una persona alla
console, le password scritte a mano, il codice dei dati ricopiato dallo schermo e un primo
accesso SSH con la password. Rifare tutte le macchine di un istituto, o le macchine di prova
del progetto, diventa lungo e soggetto a errori di battitura.

L'installazione deve poter girare da sola **ovunque**: macchine fisiche, Proxmox e altri
hypervisor. Non può quindi dipendere da una funzione di un solo hypervisor.

## Decisione

**Il primo passo dell'installatore è cercare un file di risposte.** Se lo trova ed è valido,
installa senza fare domande; altrimenti mostra le pagine di sempre (con l'errore in evidenza e
i campi già compilati, se il file c'era ma non andava bene).

### Dove si trova il file

Su un volume con etichetta **`CIDATA`** (come il NoCloud di cloud-init) o **`EDUWISPAUTO`** (11 caratteri, il massimo per una chiavetta FAT),
collegato in qualsiasi modo:

- una chiavetta USB, sulle macchine fisiche;
- un secondo lettore CD con una piccola ISO, su qualunque hypervisor;
- il disco cloud-init di Proxmox, che ha già l'etichetta `cidata` (con `cicustom` il file
  diventa il suo `user-data`).

Il file è `eduwisp.json` (oppure `user-data`, se contiene JSON). È JSON, che è anche YAML
valido: va bene per cloud-init e non richiede librerie in più.

### Una sola chiavetta per tutte le macchine

Lo stesso file può descrivere più macchine: in `macchine` ognuna ha le sue risposte e il **MAC di
una sua scheda di rete**, mentre `comune` raccoglie i valori uguali per tutte. L'installatore prende
le risposte della macchina con un suo MAC. Il MAC c'è sia sulle macchine fisiche sia nelle VM, e non
cambia quando si rifà la VM. Se nessuna macchina corrisponde, o più di una, si apre l'installatore
guidato con l'errore. Un file per una sola macchina, senza `macchine`, resta valido.

### Cosa contiene

Le stesse risposte delle pagine dell'installatore (componenti, disco, rete, nomi, accesso,
amministratore, siti del proxy, client del backup, certificato), più:

- `cancella_disco: true`, obbligatorio: senza, il disco non si cancella;
- le **chiavi SSH pubbliche** dell'amministratore: il primo accesso è subito con la chiave, senza
  password e senza la procedura del primo accesso;
- **nessuna password in chiaro.** La password di root e del pannello, se si vuole sceglierla, c'è
  solo come impronta (`crypt` per root, `scrypt` per il pannello); altrimenti l'installatore le
  genera. La password dell'amministratore EduWISP la genera sempre l'installatore.

Lo prepara lo strumento `eduwisp-risposte`, che chiede le password da terminale senza mostrarle,
salva solo le impronte e produce la piccola ISO `CIDATA`, da scrivere su chiavetta o da collegare
alla VM.

### Codice dei dati e credenziali

Il codice dei dati e le password generate finiscono, come oggi, in
`EDUWISP-CREDENZIALI.txt` dentro la parte cifrata. In più l'installatore ne scrive una copia
**cifrata con `age` per le chiavi SSH delle risposte** sul sistema in chiaro
(`/root/EDUWISP-CREDENZIALI.age`): resta leggibile anche se la parte cifrata non si apre, ma
solo da chi ha una di quelle chiavi private. Così nessuno deve ricopiare il codice dallo
schermo e l'installazione finisce riavviando da sola.

### Sicurezza

- Prima di cancellare il disco l'installatore mostra il riepilogo per 30 secondi: si può
  annullare da tastiera e proseguire a mano.
- Il disco si sceglie da solo solo se ce n'è uno; con più dischi va indicato.
- Le risposte non contengono segreti in chiaro, quindi il file si può conservare e riusare.
  Le chiavi private SSH restano solo all'amministratore.

## Conseguenze

- Rifare una macchina diventa: collegare la ISO e il volume delle risposte, avviare.
- La stessa ISO serve per l'installazione guidata e per quella automatica.
- Un indirizzo web da cui scaricare le risposte (per installare molte macchine dalla rete) è un
  passo successivo, non incluso qui.
