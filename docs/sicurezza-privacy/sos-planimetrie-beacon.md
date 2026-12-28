---
title: SOS a scuola, planimetrie e beacon
parent: Sicurezza e privacy
nav_order: 10
---

# SOS a scuola: planimetrie e beacon

> **Proposta.** Il tasto SOS è descritto nell'[ADR-0045](../decisioni/0045-sos-a-scuola.md), ancora da approvare. Il codice di planimetrie, zone e beacon c'è già nel modulo `eduwisp-school`, con una pianta di esempio nella demo; il pulsante SOS non ancora.

## Perché

Chi subisce bullismo di solito è solo, dove gli adulti passano poco: un bagno, un angolo di corridoio, una scala di servizio, uno spogliatoio. Lì è difficile prendere il telefono e chiamare qualcuno. Con un gesto discreto sul tablet della scuola (o sul telefono) parte un SOS, e chi deve intervenire riceve **la zona precisa sulla pianta della scuola**, non un punto GPS che dentro un edificio sbaglia di decine di metri.

La posizione si calcola **solo nel momento dell'SOS**: nessun tracciamento continuo degli studenti. I beacon trasmettono e basta, non ricevono e non registrano niente.

## Le planimetrie: in che formato arrivano

In Italia le planimetrie degli edifici scolastici stanno nell'**Anagrafe regionale dell'edilizia scolastica** (ARES), che ogni ente proprietario (Comune o Provincia) alimenta per i suoi edifici. Le piattaforme regionali prevedono due formati:

- **DWG** (AutoCAD), la pianta vettoriale dell'edificio;
- **PDF**, con le destinazioni d'uso dei locali.

Non sono file pubblici: li vedono gli enti abilitati (Regione, Provincia, Comune, Ufficio scolastico) e i dirigenti scolastici. La scuola li chiede all'ente proprietario dell'edificio. In alternativa c'è la planimetria del **piano di emergenza ed evacuazione**, che ogni scuola ha (di norma PDF o immagine).

Cosa accetta EduWISP, dal migliore al più semplice:

| Formato | Scala | Note |
|---|---|---|
| **DXF** | dal file | Il migliore: le misure sono vere. Se il file non dice l'unità, si sceglie metri, centimetri o millimetri. |
| **DWG** | dal file | Si converte in DXF con LibreDWG (`dwg2dxf`), se è installato sul server. Altrimenti l'ente o un tecnico lo esporta in DXF (qualunque programma CAD lo fa). |
| **PDF** | a mano | Si usa la prima pagina. Si indica la larghezza reale in metri (si misura su un'aula). |
| **PNG, JPEG** | a mano | Come il PDF: anche una foto ben dritta della planimetria di emergenza. |

Mai **SVG** caricati da fuori, perché possono contenere script. Dal DXF EduWISP genera un SVG suo, con sole linee, archi e testi resi sicuri. Le planimetrie si vedono **solo nell'amministrazione dell'istituto**, mai da un indirizzo pubblico: dicono dove sono le stanze e le uscite.

## Zone e beacon

Dopo l'importazione si disegnano le **zone** (aule, bagni, corridoi, scale…) e si segnano quelle **poco sorvegliate**. I beacon vanno soprattutto lì, più qualcuno nei corridoi e nell'atrio ogni 10-12 metri.

![Planimetria di esempio della demo: zone poco sorvegliate in rosso, beacon in verde]({{ '/assets/images/sos/planimetria-esempio.png' | relative_url }})

La pianta qui sopra è quella della demo (un piano terra inventato di 64 × 22 m): 16 zone, di cui 5 poco sorvegliate, e 11 beacon.

**Quanti ne servono.** Per un piano come questo 10-15; per un plesso intero di solito 20-40. Con beacon da 6-10 € l'uno la spesa è di **circa 150-400 € per plesso**, più una pila ogni 2-3 anni.

**Come si calcola la posizione.** Il dispositivo che lancia l'SOS ascolta i beacon per pochi secondi, sceglie i tre più forti e ne fa una media pesata: con i beacon dentro le stanze a rischio la **zona** è quasi sempre giusta; la precisione al metro non serve e non si promette (i muri e le persone disturbano il segnale).

## Quali beacon (scelte a basso costo)

Tutti trasmettono **iBeacon** o **Eddystone**, standard aperti che Android legge senza abbinamento. Prezzi indicativi visti a dicembre 2026, da verificare al momento dell'acquisto.

| Modello | Prezzo indicativo | Pila | Protezione | Quando sceglierlo |
|---|---|---|---|---|
| **Holyiot nRF52810** (scatolina con CR2032) | 6-9 $ (AliExpress, Alibaba) | CR2032, si cambia | nessuna | **La scelta economica** per aule, corridoi e atrio. Si programma da app. |
| **Minew E7 Plus** | 10-13 $ (negozio Minew) | 1000 mAh, si cambia | IP67 | Pila più lunga; buono anche per bagni e spogliatoi (umidità). |
| **Feasycom FSC-BP108B** | — | CR3032, fino a 6 anni | IP67 | Bagni, spogliatoi, scale esterne. |
| **Feasycom FSC-BP104D** | — | sostituibile, fino a 10 anni dichiarati | IP67 | Dove si vuole cambiare la pila il meno possibile. |
| **BlueUp Forte BLE** | più caro | CR123A, 1-11 anni secondo la configurazione | IP67 | Produttore **italiano** (Firenze), assistenza in italiano; per cortili e zone esterne. |

Consigli pratici:

- **Fissarli in alto** (oltre i 2 m), con biadesivo forte o una vite, lontano da prese e tubi; etichetta con il codice (per esempio «PT-01») per la manutenzione.
- **Configurarli tutti uguali**: un UUID dell'istituto, `major` = piano, `minor` = numero del beacon; intervallo di trasmissione 500-1000 ms e potenza media, per far durare la pila.
- **Sicurezza**: un beacon semplice trasmette sempre lo stesso codice, quindi qualcuno potrebbe imitarlo e spostare la zona indicata. Per questo l'SOS mostra anche la rete Wi-Fi a cui è collegato il dispositivo, e chi interviene si muove comunque verso la persona. Beacon con codice che cambia nel tempo (Eddystone-EID) costano di più: si valuteranno più avanti.
- **Accesso**: i beacon si programmano con una password: va cambiata quella di fabbrica, sempre.

## Fonti

- [Anagrafe edilizia scolastica, Regione Emilia-Romagna](https://scuola.regione.emilia-romagna.it/anagrafi-regionali/anagrafe-edilizia-scolastica-2): planimetrie AutoCAD per edificio e PDF con le destinazioni d'uso.
- [ARES 2.0, Regione Piemonte](https://servizi.regione.piemonte.it/catalogo/ares-20-anagrafe-delledilizia-scolastica) e [Anagrafe regionale, Regione Lombardia](https://www.regione.lombardia.it/istruzione-formazione-e-lavoro/edilizia-scolastica/anagrafe-regionale-lombarda).
- Manuali per l'ente locale di [Regione Marche](https://static.regione.marche.it/portals/0/Edilizia_Lav_Pubblici/Edilizia_Scolastica/ARES-piattaforma/ARES_Manuale_Utente_Ente_Locale_v.1.3_05032021.pdf) e [Regione Calabria](https://ediliziascolastica.regione.calabria.it/documentazione/manualistica/manuali/Manuale_Utente_Ente_Locale/Manuale_Ente_Locale/Manuale_Ente_Locale.pdf): planimetrie in DWG e PDF.
- [Planimetria di evacuazione nelle scuole](https://www.tecnicadellascuola.it/planimetria-di-evacuazione-nelle-scuole) (DM 10/03/1998, UNI ISO 23601).
- Beacon: [Holyiot nRF52810 su AliExpress](https://www.aliexpress.us/item/3256804506851458.html), [Minew E7 Plus](https://www.minewstore.com/product/e7-plus-beacon), [Feasycom FSC-BP108B](https://www.feasycom.com/product/fsc-bp108b/), [BlueUp Forte BLE](https://www.blueupbeacons.com/forte-ble/).
