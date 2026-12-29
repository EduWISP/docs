---
title: Amministrazione IT
nav_order: 5.5
has_children: true
description: "Guida per chi installa e gestisce i server di EduWISP: requisiti, ISO, installazione guidata e automatica, collegamento dei server."
---

# Amministrazione IT

Questa sezione è per l'**amministratore IT**, cioè chi installa e gestisce i server di EduWISP
della scuola, o della famiglia. Di solito è una persona sola.

> 🧪 **Versione di prova, non per la produzione.** Solo dati di esempio, mai dati veri di minori.

## I server

Si installano tutti dalla **stessa ISO**. Nell'installatore si sceglie cosa diventa ogni macchina:

| Server | Cosa fa | Dove |
|---|---|---|
| **Scuola** | Registro, dispositivi della scuola, app Studente | Insieme alla Famiglia, oppure da solo |
| **Famiglia** | Controllo familiare: posizione e uso dei telefoni dei figli | Insieme alla Scuola, oppure da solo |
| **Proxy** | Pubblica gli altri server su Internet e blocca gli attacchi | Su una macchina dedicata |
| **Backup** | Tiene gli archivi cifrati dei backup | Su una macchina dedicata, mai pubblicata su Internet |

La scuola non vede mai la posizione né i dati del controllo familiare: sono dei genitori
([ADR-0024](../decisioni/0024-controllo-familiare-completo.md)).

## In che ordine

1. [Requisiti e ISO](requisiti-e-iso.md): cosa serve, dove si scarica la ISO, come si verifica.
2. Installazione di ogni server, in uno dei due modi:
   - [guidata](installazione-guidata.md), con le domande alla console;
   - [automatica](installazione-automatica.md), con la chiavetta delle risposte. È il modo più
     comodo quando i server sono più di uno.
3. [Collegamento dei server](collegare-i-server.md) tra loro: backup, posta, proxy e certificati.

Poi, nel lavoro di tutti i giorni: la [dashboard dei server](dashboard-dei-server.md) e il
[ripristino da un backup](ripristino-da-backup.md).

Conviene installare prima il **backup**, poi i server **Scuola e Famiglia**, e per ultimo il
**proxy**: finché il proxy non è pronto, i siti non si vedono da Internet.
