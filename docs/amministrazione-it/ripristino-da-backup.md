---
title: Ripristino da un backup
parent: Amministrazione IT
nav_order: 5.7
---

# Ripristinare un server da un backup

Ogni notte i server di scuola e famiglia mandano un backup cifrato (BorgBackup) al server di
backup; una volta al mese provano da soli a ripristinarlo in un database temporaneo. Questa pagina
spiega il **ripristino vero**, quando servono di nuovo i dati di un giorno passato.

## Cosa si ripristina

- i database dell'istanza (su una VM con scuola e famiglia, tutti e due);
- le chiavi dell'istanza `cipher_key` e `secret_key`: **vanno con il database**, perché senza la
  stessa `cipher_key` i campi cifrati non si leggono;
- i file caricati (`media`) e la cartella `privato`.

La configurazione del sistema (nginx, firewall, SSH) **non** si ripristina: la rimette Ansible.

## Come lavora

Il comando `eduwisp-backup ripristina` fa tutto da solo, in quest'ordine:

1. controlla che il backup scelto sia nell'archivio e lo estrae;
2. salva lo **stato attuale** in `/var/backups/<istanza>/prima-del-ripristino-<data>` (restano gli
   ultimi due);
3. mette la **pagina di manutenzione** e ferma l'applicazione;
4. ripristina database, chiavi e file, porta le migrazioni al codice installato;
5. riavvia e verifica i servizi; toglie la manutenzione.

Se un passo non riesce, **torna da solo allo stato di prima** e lo scrive nei log di sicurezza. Di
solito tutto dura meno di un minuto.

## Dalla dashboard

Scheda *Azioni* del server → *Ripristina da un backup…*:

1. scegli il backup dall'elenco, dal più recente: l'elenco lo legge il server dal suo archivio;
2. scrivi a mano il nome del server e un **nuovo codice** di verifica in due passaggi.

![Dashboard: ripristino da un backup]({{ '/assets/images/gui/dashboard-ripristina.png' | relative_url }})

Il ripristino **parte dopo 10 minuti**: fino ad allora si annulla dalla stessa scheda. Ti arriva
un'email e la richiesta finisce nei log di sicurezza. Nella scheda compare poi «Ultimo
ripristino: riuscito», con il nome del backup.

Nell'inventario Ansible si aggiunge la chiave `ripristina:` a `eduwisp_dashboard_chiavi_azioni`
(vedi [Dashboard dei server](dashboard-dei-server.md)). Il proxy non ha dati e il server di backup
non si ripristina dalla dashboard.

## A mano

Sul server, da root:

```
eduwisp-backup elenco                        # i backup, dal più vecchio
eduwisp-backup ripristina                    # l'ultimo
eduwisp-backup ripristina demo-2026-12-29T02:43:09
```

## Dopo una reinstallazione

Il server è nuovo: prima va ricollegato al backup ([collegare i server](collegare-i-server.md))
con la **stessa passphrase** di Borg, poi si ripristina. Conserva fuori dal server la passphrase
e la chiave dell'archivio (`borg key export --paper`): senza, i backup non si aprono.
