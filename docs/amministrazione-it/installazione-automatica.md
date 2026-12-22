---
title: Installazione automatica
parent: Amministrazione IT
nav_order: 4
---

# Installazione automatica dalla chiavetta delle risposte

Con la **chiavetta delle risposte** l'amministratore risponde alle domande una volta sola, sul suo
PC, e poi installa tutte le macchine senza scrivere niente alla console: scuola, famiglia, proxy e
backup. È la decisione [ADR-0041](../decisioni/0041-installazione-automatica.md).

Di solito c'è un solo amministratore IT, che usa sempre la stessa chiavetta e le stesse password
per tutte le macchine.

## Come funziona

1. Sul PC dell'amministratore, `eduwisp-risposte.py crea` fa le domande, password comprese, e crea
   **una sola ISO** per tutte le macchine, con etichetta `EDUWISPDATA`.
2. La ISO si carica sull'hypervisor, nel secondo lettore CD della VM. Oppure le risposte si
   copiano su una chiavetta USB, per le macchine fisiche.
3. Si avvia la macchina dalla ISO di EduWISP. **Il primo passo dell'installatore è cercare la
   chiavetta.** Se la trova, riconosce la macchina dal MAC della scheda di rete, mostra il riepilogo
   per 30 secondi e installa da sola.
4. Se non trova la chiavetta, o le risposte non vanno bene, si apre l'installatore guidato di
   sempre.

## 1. Preparare le risposte

Serve solo **Python 3**: lo strumento funziona uguale su **Linux, Windows e Mac**. Scarica il
repository [eduwisp-iso](https://github.com/EduWISP/eduwisp-iso) (anche come ZIP) e lancia:

```
python3 risposte/eduwisp-risposte.py crea eduwisp.json eduwisp-risposte.iso      # Linux e Mac
py risposte\eduwisp-risposte.py crea eduwisp.json eduwisp-risposte.iso           # Windows
```

Ti chiede i valori comuni, le password e le macchine una per una. Le password **non si vedono**
mentre le scrivi, e nel file finiscono solo le loro impronte. Ecco un esempio con due macchine,
una scuola con famiglia e un server di backup:

```
== Valori comuni a tutte le macchine
Email dell'amministratore: admin@example.org
Nome utente EduWISP [admin]:
Gateway: 192.168.1.1
Server DNS [9.9.9.9 1.1.1.1]:
Rete di amministrazione (solo da qui SSH e pannello): 192.168.1.0/24
Porta SSH [22]: 2400
Apertura dei dati cifrati: tpm, tang o mano [tpm]:
Chiavi SSH pubbliche per entrare:
  ssh-ed25519 admin@example
Usare queste chiavi? [S/n]:

== Password, le stesse per tutte le macchine (non si vedono e non finiscono nel file)
Password di EduWISP (almeno 12 caratteri, non si vede):
Ripetila:
Password di root (anche per il pannello di gestione) (almeno 12 caratteri, non si vede):
Ripetila:
Nome breve della macchina (per esempio demo): scuola

== Macchina «scuola»
MAC della scheda di rete (più di uno separati da spazio): 52:54:00:00:00:27
Componenti: school, family, proxy o backup [school family]: school family
Indirizzo IP con la maschera: 192.168.1.27/24
Indirizzo IPv6 con il prefisso (Invio per nessuno):
Nome del server (FQDN): eduwisp.example.org
Dominio della Scuola: scuola.example.org
Dati di esempio (istituto dimostrativo)? [s/N]: s
Dominio della Famiglia: famiglia.example.org
Esposizione: interna, proxy o pubblico [proxy]: proxy
Indirizzo IP del reverse proxy: 192.168.1.30

Aggiungere un'altra macchina? [s/N]: s
Nome breve della macchina (per esempio demo): backup

== Macchina «backup»
MAC della scheda di rete (più di uno separati da spazio): 52:54:00:00:00:29
Componenti: school, family, proxy o backup [school family]: backup
Indirizzo IP con la maschera: 192.168.1.29/24
Indirizzo IPv6 con il prefisso (Invio per nessuno):
Nome del server (FQDN): backup.example.org

Aggiungere un'altra macchina? [s/N]: n

Ogni macchina che trova questa chiavetta cancella il suo disco e si installa SENZA domande.
Scrivi «sì» per confermare: sì

=== scuola
Componenti: Scuola, Famiglia
…
Pronta: eduwisp-risposte.iso (etichetta EDUWISPDATA).
Risposte salvate in eduwisp.json (senza password: solo le impronte).
```

**Conserva `eduwisp.json`.** La volta dopo lo strumento ripropone i suoi valori tra parentesi
quadre, e basta premere Invio. Il MAC della VM, su Proxmox, si legge in *Hardware → Network Device*.

## 2. Portare le risposte alla macchina

| Dove | Come |
|---|---|
| **VM** (Proxmox o altro hypervisor) | Carica `eduwisp-risposte.iso` nello storage delle ISO e mettila nel **secondo lettore CD** della VM. Nel primo c'è la ISO di EduWISP. |
| **Macchina fisica** | Inserisci nel tuo PC una chiavetta USB qualsiasi, FAT o exFAT, e lancia `eduwisp-risposte.py chiavetta eduwisp.json E:\` (sul Mac `/Volumes/…`, su Linux `/media/…`). Lo strumento copia le risposte e dà alla chiavetta l'etichetta `EDUWISPDATA`. |

La chiavetta preparata così resta **scrivibile**: l'installatore ci salva la copia cifrata delle
credenziali di ogni macchina. La ISO, invece, è in sola lettura. Si può anche scrivere la ISO
sulla chiavetta con balenaEtcher, Rufus o `dd`, ma allora non riceve le credenziali.

## 3. L'installazione

Si avvia la macchina dalla ISO di EduWISP, con la chiavetta delle risposte collegata.
L'installatore la trova, riconosce la macchina e mostra il riepilogo. Hai **30 secondi** per
annullare con **Esc** e proseguire a mano.

![Riepilogo dell'installazione automatica, con il conto alla rovescia]({{ '/assets/images/installazione-automatica/1-riepilogo-automatico.png' | relative_url }})

Poi cancella il disco e installa, senza domande:

![Installazione automatica in corso]({{ '/assets/images/installazione-automatica/2-installazione-in-corso.png' | relative_url }})

Alla fine riavvia da solo:

![Installazione automatica completata]({{ '/assets/images/installazione-automatica/3-installazione-completata.png' | relative_url }})

Se la macchina riparte dalla ISO, l'installatore riconosce che è stata appena installata con le
stesse risposte e **non la cancella di nuovo**. Basta togliere la ISO e riavviare.

![La macchina è appena stata installata: l'installatore non la rifà]({{ '/assets/images/installazione-automatica/4-gia-installata.png' | relative_url }})

Se le risposte non vanno bene, per esempio perché nessuna macchina ha il MAC di questa, si apre
l'installatore guidato con il motivo in evidenza e i campi già compilati:

![Risposte non valide: si prosegue con l'installatore guidato]({{ '/assets/images/installazione-automatica/5-risposte-non-valide.png' | relative_url }})

## 4. Dopo l'installazione

- **Accesso:** si entra subito con la chiave SSH, `ssh -p 2400 root@IP`, senza la procedura del
  primo accesso con password.
- **Password:** sono quelle scelte nelle domande, uguali su tutte le macchine.
  - root e pannello di gestione (`https://IP:9443`, utente `admin`): la password di root;
  - siti Scuola e Famiglia: l'utente EduWISP con la sua password.
- **Credenziali:** il file prende il nome dal tipo di installazione, per esempio
  `EDUWISP-CREDENZIALI-scuola-famiglia.txt` o `EDUWISP-CREDENZIALI-backup.txt`. Dentro ci sono il
  **codice dei dati** e la passphrase dei backup. Il file c'è in tre posti:
  - in chiaro, nella parte cifrata del server: `/root/EDUWISP-CREDENZIALI-<tipo>.txt`;
  - cifrato per le tue chiavi SSH: `/root/EDUWISP-CREDENZIALI-<tipo>.age`;
  - sulla chiavetta, se è scrivibile: solo la copia cifrata,
    `EDUWISP-CREDENZIALI-<tipo>-<server>.age`.

  Per leggere la copia cifrata: `age -d -i ~/.ssh/LA_TUA_CHIAVE FILE.age`. Copia le credenziali
  fuori dal server e conservale al sicuro.

## Sicurezza

- Le risposte **non contengono password in chiaro**, solo le impronte: root e pannello come
  `/etc/shadow` e scrypt, EduWISP come Django.
- Il disco si cancella solo se le risposte lo confermano (`"cancella_disco": true`, che lo
  strumento scrive dopo il tuo «sì»). Il disco si sceglie da solo solo se ce n'è uno adatto.
- La chiavetta delle risposte non compare mai tra i dischi da cancellare.
- Chi ha la chiavetta può installare le macchine, ma non può leggere le password. Le credenziali
  sulla chiavetta sono cifrate per le chiavi SSH dell'amministratore.
