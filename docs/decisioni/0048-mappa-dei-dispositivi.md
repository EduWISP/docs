---
title: "ADR-0048: mappa dei dispositivi della scuola sulla planimetria"
parent: Decisioni
---

# ADR-0048: mappa dei dispositivi della scuola sulla planimetria

- **Stato:** Accettata (29 dicembre 2026, approvata da Michele)
- **Data:** 29 dicembre 2026

## Contesto

L'SOS (ADR-0045) stima la posizione con i beacon. Michele propone una rete Bluetooth dei
dispositivi della scuola per disegnarne la posizione sulla planimetria, anche mentre si
muovono, e per rendere la posizione più affidabile.

## Decisione

1. **Solo dispositivi della scuola.** Partecipano i tablet della scuola (DPC, ADR-0023), i PC
   delle aule e le ancore fisse. Mai i telefoni personali, mai i dispositivi del controllo
   familiare.
2. **Ancore fisse di supporto.** PC delle LIM, carrelli di ricarica e piccoli ESP32 con
   posizione nota sulla pianta annunciano un segnale Bluetooth. Sono un **aiuto in più**: il
   sistema funziona anche se sono spente, con i beacon e gli altri dispositivi.
3. **Posizione dei dispositivi.** L'agente della scuola sul tablet ascolta beacon, ancore e
   gli altri dispositivi della scuola e manda al server solo le misure (identificativi
   EduWISP e potenza del segnale). Il server calcola la posizione e la disegna sulla
   planimetria, anche per i dispositivi in movimento; dai segnali tra dispositivi ricava la
   topologia e corregge la taratura.
4. **Anche i dispositivi senza connessione.** Un dispositivo senza rete (spento il Wi-Fi,
   fuori copertura, guasto) continua ad annunciare il suo segnale Bluetooth: gli altri
   dispositivi della scuola che lo sentono lo riferiscono al server, che lo colloca sulla
   pianta («il tablet 4, senza connessione, è in aula magna»). Serve anche a ritrovare un
   tablet perso dentro l'istituto.
5. **Lo studente non vede niente.** L'app Studente non mostra né riceve le misure, i
   dispositivi vicini o la mappa. Gli identificativi Bluetooth sono casuali e cambiano spesso:
   solo il server li collega a un dispositivo.
6. **Solo dentro l'istituto e in orario scolastico.** Fuori dalla rete e dagli orari della
   scuola l'agente non ascolta e non annuncia nulla.

## Protezione dei dati

Il tablet è uno strumento della scuola usato all'interno dell'istituto, ma è assegnato a uno
studente: la sua posizione indica dove si trova lo studente. È quindi un dato personale di
un minore e servono:

- base giuridica nel compito di sicurezza della scuola e **informativa alle famiglie**;
- **DPIA** aggiornata e parere del DPO;
- accesso alla mappa solo al dirigente e ai vicepresidi, registrato in eduwisp-audit;
- **nessuno storico**: si tiene solo l'ultima posizione, sovrascritta di continuo, salvo
  durante un SOS (che si archivia con l'SOS);
- per i dispositivi usati dal personale vale anche l'art. 4 dello Statuto dei lavoratori:
  servono accordo sindacale o autorizzazione dell'Ispettorato.

## Versione nei negozi di app

Riguarda solo i dispositivi gestiti dalla scuola (DPC), distribuiti fuori dai negozi.

## Scelte di Michele (29 dicembre 2026)

- Sulla mappa ci sono **tutti i dispositivi della scuola**, compresi i tablet degli studenti,
  anche in movimento: dentro l'istituto sono strumenti della scuola.
- Le ancore fisse sono solo un supporto: possono essere spente.
- Lo studente non deve poter vedere via Bluetooth i compagni vicini.

- **La mappa aggiornata la vede il dirigente** (con i vicepresidi). L'amministratore IT vede
  solo lo stato tecnico dei dispositivi (acceso, connesso, ultima comunicazione), non la
  posizione; i docenti non la vedono. Ogni apertura della mappa resta nel registro.
