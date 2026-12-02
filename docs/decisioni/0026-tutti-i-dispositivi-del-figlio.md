---
title: "ADR-0026: Tutti i dispositivi del figlio in un'unica app per il genitore"
parent: Decisioni (ADR)
nav_order: 26
---

# ADR-0026: Tutti i dispositivi del figlio in un'unica app per il genitore

- **Stato:** Accettata
- **Data:** 2026-12-02

## Contesto

Un figlio può avere il tablet della scuola e dispositivi personali. Nell'app EduWISP Famiglia stanno in due sezioni separate, e sul tablet della scuola il genitore può solo vedere le app e dare pareri. Gli [ADR-0002](0002-modello-scuola-famiglia.md) e [ADR-0014](0014-family-control-facoltativo-multipiattaforma.md) prevedono regole familiari per l'uso a casa, non ancora realizzate. Michele Salerno ha chiesto che il genitore gestisca tutto da una sola app.

## Decisione

1. **Una sola app per il genitore**, EduWISP Famiglia, con **una pagina per figlio** che mostra insieme il tablet della scuola e i dispositivi personali.
2. **Dispositivi personali:** Controllo familiare completo ([ADR-0024](0024-controllo-familiare-completo.md)), con tempo unico tra loro, limite facoltativo per dispositivo, tempo extra per singola app e posizione scelta per ciascuno, spenta in partenza sui tablet.
3. **Tablet della scuola:** il genitore vede stato, app e richieste, e può aggiungere **solo regole per la casa**: limite di tempo, fascia notturna e tempo extra.
   - Valgono **solo fuori dall'orario scolastico**, definito dall'istituto (in partenza lunedì–sabato, 8:00–14:00).
   - Le applica il **DPC**: il Controllo familiare non si installa sul tablet della scuola.
   - Non bloccano le app obbligatorie e quelle per lo studio indicate dalla scuola, né l'app dello studente, e **non sbloccano** ciò che la scuola ha sospeso.
   - **Mai la posizione** ([ADR-0024](0024-controllo-familiare-completo.md), punto 8).
   - Il tempo si conta **sul tablet** e non si invia al server. Resta fuori dal totale dei dispositivi personali, perché comprende i compiti.
4. **Dati separati.** Il server della scuola consegna al DPC le regole per la casa; il personale vede soltanto che esistono, non i valori. I dati dei dispositivi personali restano nel server familiare.
5. **Collegamento tra i due profili.** Il genitore abbina lo studente della scuola al figlio del controllo familiare. L'abbinamento resta **solo sul suo telefono**: nessuno dei due server lo conosce.
6. **Trasparenza:** lo studente vede le regole per la casa e il tempo rimasto nell'app EduWISP Studente.
7. **Maggiorenni:** le regole per la casa cessano a 18 anni, salvo il consenso dello studente.

## Alternative considerate

- **Controllo familiare anche sul tablet della scuola:** due gestioni sovrapposte e posizione di un dispositivo scolastico. Scartata.
- **Abbinamento sul server:** più comodo se si cambia telefono, ma unirebbe dati della scuola e della famiglia. Scartata.

## Conseguenze

- Protocollo, server della scuola, DPC, app Studente e app Famiglia vanno estesi.
- Chi amministra il database della scuola potrebbe tecnicamente leggere i valori delle regole per la casa: da valutare nella DPIA, con cifratura se necessaria.
- Da decidere: regole quando i due genitori non sono d'accordo.
