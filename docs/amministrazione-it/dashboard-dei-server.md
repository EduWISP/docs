---
title: Dashboard dei server
parent: Amministrazione IT
nav_order: 7
---

# Dashboard dei server

La dashboard mostra in una sola pagina lo stato di tutti i server EduWISP della rete (scuola,
famiglia, backup, proxy), con l'interfaccia ad albero
([ADR-0044](../decisioni/0044-interfaccia-ad-albero.md), punto 4). È scritta seguendo
l'[analisi dei rischi](../sicurezza-privacy/dashboard-analisi-rischi.md).

**Stato: passi 1, 2 e 3.** Si vede lo stato di tutti i server, si possono lanciare tre azioni
con conferma e reinstallare un server, con protezioni in più.

## Installare la dashboard

La dashboard va su una **macchina dedicata** della rete di amministrazione (bastano 2 vCPU, 2 GB di
RAM e 20 GB di disco) e non si pubblica su Internet.

1. **Installazione:** dalla ISO di EduWISP si sceglie il componente **«Dashboard dei server»**, da
   solo. L'indirizzo è uno della rete di amministrazione. Per il certificato HTTPS valgono le stesse
   scelte di scuola e famiglia: con un nome che non è pubblico, DNS-01 o un certificato caricato.
2. **Chiavi:** la dashboard genera da sola le sue chiavi SSH, in `/etc/dashboard/dashboard/`. Le chiavi
   private non lasciano mai la macchina. La chiave «reinstalla» è cifrata: la sua password sta in
   `password-chiave-reinstalla`, leggibile solo da root. Va conservata fuori dal server, insieme
   alle altre credenziali.
3. **Server da gestire:** si elencano nella variabile `eduwisp_dashboard_server` del ruolo
   `ansible-eduwisp`, con nome, indirizzo, porta SSH, ruolo (`server`, `proxy` o `backup`) e chiave
   SSH del server (`chiave_host`). La dashboard si collega solo se il server mostra quella chiave.
4. **Sui server gestiti:** `eduwisp_dashboard_indirizzo` è l'indirizzo della dashboard, e le chiavi
   pubbliche vanno in `eduwisp_dashboard_chiave_stato` ed `eduwisp_dashboard_chiavi_azioni`. Ogni chiave
   è legata a un solo comando e vale solo da quell'indirizzo. Se la dashboard cambia indirizzo, le
   chiavi vecchie vengono tolte da sole.
5. **Log di sicurezza:** il server di backup li riceve anche dalla dashboard, che non fa backup, con
   `eduwisp_bk_log_solo` (nome, indirizzo, impronta del certificato dei log).
6. **Primo accesso:** con l'utente amministratore scelto nell'installatore. Al primo accesso si
   attiva il codice di un'app di autenticazione (per esempio FreeOTP o Aegis): senza codice la
   dashboard non mostra niente.

## Cosa mostra

- **Tutti i server**: per ognuno «Tutto a posto» o cosa c'è da guardare (non raggiungibile,
  servizi fermi, disco quasi pieno, backup fallito, certificato in scadenza, aggiornamenti di
  sicurezza, riavvio richiesto).
- **Per ogni server** le schede *Riepilogo* (punteggio Lynis, aggiornamenti, carico, versione),
  *Dischi*, *Servizi*, *Backup*, *Certificati*, *Registri*, *Azioni*.
- **Registri**: avvisi ed errori di sistema delle ultime 24 ore (al massimo 80 righe), letti dal
  server quando apri la scheda. La dashboard non ne tiene copia (chiave `registri`).

![Dashboard: tutti i server]({{ '/assets/images/gui/dashboard-tutti.png' | relative_url }})

![Dashboard: riepilogo di un server]({{ '/assets/images/gui/dashboard-server.png' | relative_url }})

## Come legge lo stato

Su ogni server i ruoli Ansible installano `/usr/local/sbin/eduwisp-stato`, un piccolo programma
che stampa lo stato e non scrive niente. La dashboard ha una chiave SSH «stato» che sui server:

- può lanciare **solo** quel programma (`restrict,command=…` in `authorized_keys` di root):
  qualsiasi altro comando chiesto viene ignorato, e niente tunnel;
- funziona **solo** dall'indirizzo della dashboard (`from=…`).

La dashboard accetta un server solo se mostra la chiave SSH registrata per lui, e tiene solo i
campi attesi della risposta, con dimensione limitata.

Per attivarla, nell'inventario Ansible:

```yaml
eduwisp_dashboard_chiave_stato: "ssh-ed25519 AAAA… eduwisp-dashboard-stato"
eduwisp_dashboard_indirizzo: 10.0.0.40   # indirizzo privato della dashboard
```

e poi i playbook dei server, del backup e del proxy. Senza queste due variabili nessuna chiave
della dashboard entra nei server.

## Azioni

Dalla scheda *Azioni* di un server si sceglie un'azione; una pagina spiega cosa farà e chiede
la conferma. Esito, ora e autore restano nella scheda e nel registro a catena.

| Azione | Cosa fa | Su quali server |
|---|---|---|
| Aggiorna i pacchetti | Installa gli aggiornamenti, come fanno ogni notte gli aggiornamenti automatici. Non riavvia: se serve, il riepilogo lo segnala | tutti |
| Backup adesso | Fa subito la copia sul server di backup, oltre a quella notturna | scuola e famiglia |
| Ricarica il certificato | Controlla la configurazione del server web e, se è giusta, lo ricarica col certificato appena depositato | scuola, famiglia, proxy |
| Riavvia il server | Riavvia il server tra un minuto. Chiede il nome del server scritto a mano e il codice di verifica; per qualche minuto i siti non rispondono | tutti |

Nessuna azione cancella dati o archivi. Il server di backup dalla dashboard si può solo
aggiornare e riavviare. Il certificato lo rinnova chi lo emette (per esempio acme.sh sul DNS): la dashboard fa
solo usare quello nuovo.

![Dashboard: scheda Azioni]({{ '/assets/images/gui/dashboard-azioni.png' | relative_url }})

![Dashboard: conferma di un'azione]({{ '/assets/images/gui/dashboard-conferma.png' | relative_url }})

**Una chiave per ogni azione.** Sul server ogni chiave della dashboard è legata a una sola azione
(`command="/usr/local/sbin/eduwisp-azione backup"`): se con quella chiave si chiede altro, il
server esegue comunque solo quell'azione. Una chiave rubata permette al massimo la sua azione.

Per attivarle, nell'inventario Ansible, accanto alle variabili di stato:

```yaml
eduwisp_dashboard_chiavi_azioni:
  aggiorna: "ssh-ed25519 AAAA… eduwisp-dashboard-aggiorna"
  backup: "ssh-ed25519 AAAA… eduwisp-dashboard-backup"
  certificato: "ssh-ed25519 AAAA… eduwisp-dashboard-certificato"
  riavvia: "ssh-ed25519 AAAA… eduwisp-dashboard-riavvia"
  registri: "ssh-ed25519 AAAA… eduwisp-dashboard-registri"
```

Ogni ruolo installa solo le chiavi che hanno senso sul suo server, e si ferma se due azioni
usano la stessa chiave. Sulla dashboard le chiavi private stanno in `/etc/eduwisp-dashboard/`
(`chiave-stato`, `chiave-aggiorna`, `chiave-backup`, `chiave-certificato`, `chiave-riavvia`,
`chiave-registri`…; l'elenco completo è `eduwisp_dashboard_nomi_chiavi` nel ruolo).

## Gestione

La scheda **Gestione** porta nella dashboard le funzioni del pannello di gestione di ogni server
(porta 9443), che resta solo per le emergenze. Ogni modifica chiede il codice di verifica in due
passaggi e resta scritta nel registro della dashboard e nei log di sicurezza.

- **Proxy, siti pubblicati:** elenco, aggiunta (nome, domini, indirizzo e porta del server di
  destinazione) e rimozione (con il nome del sito scritto a mano). Il proxy controlla di nuovo
  tutto, prova la configurazione di nginx e, se non è valida, torna da solo a quella di prima.
- **Scuola e famiglia, certificato HTTPS:** rinnovo e richiesta a Let's Encrypt con verifica via
  HTTP. Se il certificato arriva da fuori, per esempio un wildcard distribuito con ansible-dns,
  qui non serve niente: dopo il deposito basta «Ricarica il certificato» nella scheda Azioni.

Sul server la richiesta arriva all'agente `eduwisp-gestione`, con una chiave per funzione
(`chiave-gestione-proxy`, `chiave-gestione-certificato`) legata al solo comando della sua funzione.
L'agente non applica niente da sé: passa la richiesta agli stessi servizi privilegiati del
pannello, così pannello e dashboard hanno una sola logica.

### Collegare un server al backup

Per un server appena installato dalla ISO, nella sua scheda **Gestione** c'è «Collega al backup»
(nome del server scritto a mano, codice di verifica, spazio massimo sul backup). La dashboard:

1. chiede al server di preparare la sua chiave per il backup e il certificato dei log;
2. lo autorizza sul server di backup: archivio solo suo e in sola aggiunta, quota, impronta dei
   log, firewall;
3. chiede al server di mandare lì archivio e log, verificando la chiave del server di backup che
   la dashboard conosce, mai «la prima che arriva», e fa partire il primo backup.

Se l'ultimo passo non riesce, l'accesso sul backup viene tolto di nuovo. Nella scheda Gestione
del server di backup ci sono i server autorizzati, con chi li ha aggiunti (dashboard o Ansible).
Per quelli aggiunti dalla dashboard c'è «Togli l'accesso»: l'archivio resta sul backup e si toglie
solo la possibilità di scriverci e di mandare log. I server aggiunti dalla dashboard stanno in
`/etc/eduwisp-backup/server-dashboard.json` sul backup, e il ruolo Ansible li tiene anche se non
sono nell'inventario. La passphrase dell'archivio è quella del server, scritta nel file delle
credenziali al momento dell'installazione: conservala fuori dal server.

![Dashboard: siti pubblicati dal proxy]({{ '/assets/images/gui/dashboard-gestione-proxy.png' | relative_url }})

## Ripristinare da un backup

Dalla scheda *Azioni* si ripristina un server di scuola o famiglia da un backup scelto
dall'elenco del suo archivio: vedi [Ripristino da un backup](ripristino-da-backup.md).

## Reinstallare un server

È l'azione più pericolosa: cancella il disco del server e reinstalla tutto da zero. Si fa solo
per i server di scuola o famiglia e per il proxy, **mai per il server di backup**.

Dalla scheda *Azioni* → *Reinstalla il server…*:

1. scegli la ISO firmata (la dashboard elenca solo le ISO che hanno accanto il loro `.asc`);
2. carica il file `eduwisp.json` della chiavetta delle risposte
   ([installazione automatica](installazione-automatica.md));
3. scrivi a mano il nome del server, un **nuovo codice** di verifica in due passaggi e la password
   della chiave di reinstallazione.

![Dashboard: reinstallazione di un server]({{ '/assets/images/gui/dashboard-reinstalla.png' | relative_url }})

La reinstallazione **parte dopo 10 minuti**: fino ad allora si annulla dalla stessa scheda. Ti
arriva un'email (senza un indirizzo email la dashboard non la programma) e la richiesta finisce
subito nei log di sicurezza sul server di backup.

![Dashboard: reinstallazione in attesa, annullabile]({{ '/assets/images/gui/dashboard-reinstalla-attesa.png' | relative_url }})

Cosa succede poi, sul server (che deve essere acceso e raggiungibile):

- riceve ISO, firma e risposte con una chiave che può fare solo questo;
- rifiuta se è il server di backup, se le risposte non contengono un suo MAC o se la firma non è
  quella dei rilasci di EduWISP;
- mette ISO e risposte in `/eduwisp-reinstalla`, aggiunge una voce di GRUB e imposta **un solo
  avvio** dalla ISO (`grub-reboot`); la ISO viene caricata in memoria (`toram`), così il disco si
  può cancellare;
- l'installatore legge le risposte da lì e reinstalla da solo; poi il server riparte dal disco.

Se il server è spento o non si avvia più, la dashboard non può fare niente: serve la chiavetta sul
posto, oppure la «virtual media» della scheda di gestione remota (iDRAC, iLO, AMT) se c'è. Dopo la
reinstallazione si rifanno i collegamenti tra i server come dopo ogni installazione
([collegare i server](collegare-i-server.md)).

**La chiave di reinstallazione è cifrata.** Sulla dashboard sta in
`/etc/eduwisp-dashboard/chiave-reinstalla`, protetta da una password che scegli tu e scrivi ogni
volta: chi ruba il disco della dashboard non può usarla. Nell'inventario Ansible si aggiunge
`reinstalla:` a `eduwisp_dashboard_chiavi_azioni`.

## Chi entra

Solo l'amministratore di sistema, con la verifica in due passaggi attiva. Ogni apertura della
dashboard, ogni lettura chiesta a mano e ogni azione finiscono nel registro a catena. La dashboard ascolta solo
sulla rete di amministrazione e non va mai installata sul proxy.

## Tutto dalla dashboard (29 dicembre 2026)

L'amministrazione IT fa **tutto** dalla stessa interfaccia, la dashboard (modifica dell'ADR-0044). In
quest'ordine la dashboard prende:
1. il pannello di gestione di ogni macchina (accessi, richiesta del certificato, siti del proxy, server autorizzati sul backup);
2. il collegamento di un server appena installato (chiave del backup, log remoti, certificato);
3. l'aggiornamento della piattaforma, i riavvii e i registri (riavvii e registri fatti dalla piattaforma 1.0.32);
4. la **gestione** di scuola e famiglia: utenti e gruppi (dirigenti, docenti, genitori, studenti), planimetrie, ancore Bluetooth e zone.

Si entra sempre con password e codice di un'app di autenticazione. Ci sono due profili: **tecnico** (server, backup, certificati, planimetrie, ancore) e **segreteria/dirigenza** (utenti, gruppi, classi); una persona può averli entrambi. Porta 9443 e SSH restano solo per le emergenze. Le protezioni sono le stesse delle azioni di oggi. I
dati delle persone restano nelle amministrazioni di scuola e famiglia. La dashboard gestisce ma non consulta: il lavoro lo fa il server di scuola o famiglia,
che lo registra e tiene i dati. Posizioni, uso dei telefoni, segnalazioni e SOS non passano mai dalla dashboard.
