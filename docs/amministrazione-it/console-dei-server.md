---
title: Console dei server
parent: Amministrazione IT
nav_order: 7
---

# Console dei server

La console mostra in una sola pagina lo stato di tutti i server EduWISP della rete (scuola,
famiglia, backup, proxy), con l'interfaccia ad albero
([ADR-0044](../decisioni/0044-interfaccia-ad-albero.md), punto 4). È scritta seguendo
l'[analisi dei rischi](../sicurezza-privacy/console-analisi-rischi.md).

**Stato: passo 1, sola lettura.** Da qui si vede tutto e non si cambia niente. Aggiornamenti,
backup a richiesta e reinstallazione arrivano nei passi successivi.

## Cosa mostra

- **Tutti i server**: per ognuno «Tutto a posto» o cosa c'è da guardare (non raggiungibile,
  servizi fermi, disco quasi pieno, backup fallito, certificato in scadenza, aggiornamenti di
  sicurezza, riavvio richiesto).
- **Per ogni server** le schede *Riepilogo* (punteggio Lynis, aggiornamenti, carico, versione),
  *Dischi*, *Servizi*, *Backup*, *Certificati*.

![Console: tutti i server]({{ '/assets/images/gui/console-tutti.png' | relative_url }})

![Console: riepilogo di un server]({{ '/assets/images/gui/console-server.png' | relative_url }})

## Come legge lo stato

Su ogni server i ruoli Ansible installano `/usr/local/sbin/eduwisp-stato`, un piccolo programma
che stampa lo stato e non scrive niente. La console ha una chiave SSH «stato» che sui server:

- può lanciare **solo** quel programma (`restrict,command=…` in `authorized_keys` di root):
  qualsiasi altro comando chiesto viene ignorato, e niente tunnel;
- funziona **solo** dall'indirizzo della console (`from=…`).

La console accetta un server solo se mostra la chiave SSH registrata per lui, e tiene solo i
campi attesi della risposta, con dimensione limitata.

Per attivarla, nell'inventario Ansible:

```yaml
eduwisp_console_chiave_stato: "ssh-ed25519 AAAA… eduwisp-console-stato"
eduwisp_console_indirizzo: 10.0.0.40   # indirizzo privato della console
```

e poi i playbook dei server, del backup e del proxy. Senza queste due variabili nessuna chiave
della console entra nei server.

## Chi entra

Solo l'amministratore di sistema, con la verifica in due passaggi attiva. Ogni apertura della
console e ogni lettura chiesta a mano finiscono nel registro a catena. La console ascolta solo
sulla rete di amministrazione e non va mai installata sul proxy.
