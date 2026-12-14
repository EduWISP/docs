---
title: "ADR-0033: Pannello web di gestione del server"
parent: Decisioni (ADR)
nav_order: 33
---

# ADR-0033: Pannello web di gestione del server

- **Stato:** Accettata (Michele Salerno, 2026-12-04). Si comincia dal pannello in sola lettura.
- **Data:** 2026-12-04
- **Aggiornamento (2026-12-14):** il pannello diventa **scrivibile su una sola area senza dati personali** — i **certificati** del sito (e, in seguito, i **siti del proxy**). Tutto il resto resta in sola lettura. Motivazione: l'amministratore del server è già root (vedi ADR-0024), quindi una GUI guidata per i certificati non espone nulla di nuovo; evita errori e passaggi a mano via SSH, nello stile di Proxmox.

## Contesto

Le ISO di EduWISP (oggi EduWISP Family, poi scuola e backup) installano server che oggi si amministrano solo via SSH. Una scuola o una famiglia spesso non ha chi sappia usare un terminale. Proxmox mostra che un pannello web aiuta molto, se è raggiungibile solo da chi amministra.

Un pannello web è anche una porta d'ingresso in più verso un server che custodisce dati di minori. Deve quindi fare poche cose, ben definite, e non essere mai raggiungibile da Internet.

## Decisione

1. **Un pannello nostro, separato da EduWISP.** Ha un suo programma, una sua porta (`9443`, HTTPS) e un suo elenco di utenti. Non condivide account, database né sessioni con l'app EduWISP. Gli account di genitori, docenti e studenti si gestiscono solo dentro EduWISP.
2. **Solo dalla rete di gestione, con due controlli indipendenti:**
   - il firewall apre la porta solo alle reti di amministrazione scelte nell'installatore;
   - il programma rifiuta comunque ogni indirizzo esterno a quelle reti.

   Il reverse proxy non la inoltra mai e non ha un nome nel DNS pubblico.
3. **Solo azioni previste, nessun terminale.** Si può fare questo:

   | Area | Cosa si fa |
   |---|---|
   | Stato | Servizi, spazio sui dischi, dati aperti o chiusi, ultimo backup riuscito, scadenza del certificato, aggiornamenti in attesa, avvisi |
   | Dati cifrati | Aprirli con il codice; scegliere l'apertura automatica (TPM, Tang, a mano) |
   | Aggiornamenti | Sistema ed EduWISP, con il punto di ripristino che già esiste |
   | Backup | Avviare un backup, vedere l'esito, avviare la verifica |
   | Certificato | Vederne la scadenza, caricarne uno nuovo |
   | Sistema | Riavvio e spegnimento, con conferma |
   | Rete | Indirizzo e DNS, solo con ritorno automatico alla configurazione di prima se entro 2 minuti non si conferma dal nuovo indirizzo |
   | Gestione | Utenti del pannello, chiavi SSH di root, registro delle azioni |

   **Non** ci sono: terminale nel browser, gestione dei file, accesso al database, contenuti dell'app. Il pannello non mostra mai dati di minori, nemmeno in forma di conteggi per famiglia.
4. **Accesso forte:**
   - password di almeno 12 caratteri, più un secondo fattore obbligatorio (codice TOTP o passkey);
   - blocco temporaneo dopo alcuni tentativi sbagliati;
   - sessione chiusa dopo 15 minuti senza attività;
   - cookie `Secure`, `HttpOnly` e `SameSite=Strict`, protezione CSRF;
   - password e secondo fattore chiesti di nuovo per le azioni delicate: riavvio, rete, utenti, chiavi, dati.

   Il primo utente si crea durante il primo accesso obbligatorio (`eduwisp-start-config`), insieme alla chiave SSH.
5. **Privilegi separati.** Il programma web gira come utente senza privilegi e senza `sudo`. Le azioni di root le esegue un piccolo servizio a parte, raggiungibile solo da un socket locale. Accetta un elenco chiuso di azioni, con parametri controllati, senza mai comporre comandi di shell. Entrambi girano con le protezioni di systemd: file system in sola lettura, nessun nuovo privilegio, solo le chiamate di sistema necessarie.
6. **Codice dei dati.** Se si aprono i dati dal pannello, il codice passa solo in memoria fino a `cryptsetup`: mai su disco, nei registri o nelle risposte.
7. **Registro.** Ogni accesso e ogni azione resta nel registro di sistema: chi, quando, da dove, esito. Le azioni delicate mandano anche un'email agli amministratori. Mai segreti nel registro.
8. **TLS dal primo avvio.** Il pannello nasce con un certificato proprio, generato all'installazione. La sua impronta compare sulla console e nella pagina finale dell'installatore, come per SSH. Si può poi usare il certificato del sito.
9. **Funziona anche con i dati chiusi**, perché serve proprio ad aprirli. Per questo i suoi pochi dati stanno sul disco di sistema, leggibili solo dal servizio, e non sui dati cifrati: utenti del pannello, impronte delle password, segreti TOTP. Non contengono dati di minori.
10. **Uguale per tutte le ISO** (family, scuola, backup), con le sezioni adatte a ciascun server.
11. **Prima dell'uso con dati veri:** codice aperto, test automatici, revisione del codice e un penetration test del pannello fatto da terzi.
12. **Scrittura limitata (2026-12-14).** Il pannello può modificare **solo**: il certificato del sito (carica un certificato proprio, oppure Let's Encrypt con verifica HTTP-01 o DNS-01, e rinnovo) e — in seguito — i siti pubblicati dal proxy. Mai dati personali, account, database o impostazioni del trattamento.
13. **Il pannello resta senza privilegi.** Non esegue lui i comandi privilegiati: scrive una richiesta in `/etc/eduwisp-management/`, e un piccolo **worker eseguito da root** (attivato da una path-unit systemd) la applica — emette o installa il certificato e ricarica nginx — poi scrive l'esito che la scheda mostra. I domini li legge dalla configurazione viva di nginx, non dalla richiesta, così una richiesta non può chiedere certificati per domini arbitrari. Le credenziali DNS si mostrano come «impostate/non impostate», mai in chiaro.

## Alternative considerate

- **Cockpit (già in Debian):** maturo e pronto, ma è un pannello di root completo, con terminale e gestione dei file. Una volta dentro, si può fare tutto sul server: troppo per un server che custodisce dati di minori.
- **Webmin:** stesso problema di Cockpit, più una storia di vulnerabilità gravi.
- **Pannello dentro l'app EduWISP:** mescolerebbe gli account dell'app con l'amministrazione del server. In più non funzionerebbe con i dati chiusi.
- **Solo SSH (oggi):** sicuro, ma escluderebbe molte scuole e famiglie.

## Conseguenze

- Più facile da usare per chi non conosce il terminale.
- Più codice da mantenere e da far verificare: è una superficie d'attacco in più, anche se solo verso la rete di gestione.
- Se la rete di gestione viene compromessa, il pannello diventa raggiungibile: restano il secondo fattore e le azioni limitate.
- Va aggiornata la DPIA (misure tecniche) e va descritto nel README di ogni ISO.

## Norme di riferimento (da verificare con un legale e un DPO)

- GDPR artt. 25 e 32: protezione dei dati fin dalla progettazione, sicurezza del trattamento.
- Misure minime di sicurezza ICT per le pubbliche amministrazioni (AgID), se il server è di una scuola statale.
- D.Lgs. 138/2024 (NIS2): applicabilità alle scuole e a chi ospita i server da verificare.
