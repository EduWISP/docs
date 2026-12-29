---
title: Gestione scolastica
parent: Moduli
nav_order: 4
---

# School Management

## Modello organizzativo

EduWISP dovrà rappresentare:
- organizzazione/istituto;
- plessi e sedi;
- classi e gruppi didattici;
- docenti e personale autorizzato;
- studenti;
- genitori e tutori;
- dispositivi e assegnazioni.

## Struttura delle scuole italiane

Il modello deve riflettere come sono organizzate davvero le scuole, senza imporre una struttura unica.

| Ordine di scuola | Durata | Note |
|---|---|---|
| Scuola dell'infanzia | — | Organizzata per **sezioni**, spesso di età mista |
| Scuola primaria | 5 anni | Classi dalla 1ª alla 5ª |
| Secondaria di primo grado (scuola media) | **3 anni** | Classi dalla 1ª alla 3ª |
| Secondaria di secondo grado (superiori) | **5 anni** | Classi dalla 1ª alla 5ª, con **indirizzi** e articolazioni (licei, tecnici, professionali) |

Regole che ne derivano:

- **Una classe = anno + sezione**, per esempio 2ª B. Le **sezioni variano per ogni istituto**: nome, numero e indirizzo collegato li decide la scuola, e possono essere diversi tra i plessi dello stesso istituto.
- **La durata dipende dall'ordine di scuola**, non è un valore fisso del sistema.
- Un **istituto comprensivo** riunisce infanzia, primaria e secondaria di primo grado; un istituto superiore può avere più indirizzi. Ogni plesso ha un proprio ordine di scuola.
- Le classi appartengono a un **anno scolastico** (1° settembre – 31 agosto). A fine anno serve un **passaggio d'anno** guidato: le classi avanzano (1ª A → 2ª A), le classi terminali escono, se ne creano di nuove, e dispositivi e policy vanno riassegnati di conseguenza.
- I dati degli anni passati vanno conservati solo per il tempo necessario (RC-002).

### Docenti e classi

Un docente insegna in **più classi**, spesso di sezioni e anni diversi; ogni classe ha **più docenti** (il consiglio di classe). Per esempio, un docente di matematica può avere 1ª A, 2ª A e 3ª A (lo stesso «corso») oppure 1ª A e 1ª C.

- L'**incarico di insegnamento** collega: docente, classe, disciplina, anno scolastico e tipo di incarico (curricolare, coordinatore di classe, sostegno).
- Gli incarichi **cambiano ogni anno scolastico** e possono cambiare durante l'anno (supplenze).
- Un docente può lavorare in **più plessi** o anche in **più istituti** (cattedre orario esterne): può quindi appartenere a più organizzazioni, e in ciascuna vede solo le proprie classi.
- **I permessi derivano dagli incarichi:** un docente può attivare modalità didattiche (lezione, verifica) solo sui dispositivi delle classi in cui insegna in quell'anno, e mai su quelle di altri.
- **Sostegno:** l'abbinamento tra docente di sostegno e singolo studente può rivelare una disabilità, cioè un dato particolare (GDPR art. 9). Il sistema non deve registrarlo se non è indispensabile, e comunque con accesso ristretto e finalità documentata.

## Ruoli proposti

| Ruolo | Ambito |
|---|---|
| Platform Administrator | Gestione tecnica globale, con accesso ai dati limitato e tracciato |
| School Administrator | Configurazione dell'istituto |
| IT Administrator | Dispositivi, applicazioni e policy tecniche |
| Dirigente/Delegato | Supervisione secondo le competenze assegnate |
| Docente | Funzioni didattiche autorizzate |
| Referente cyberbullismo | Accesso ai casi assegnati e alle procedure |
| Studente | Consultazione delle informazioni e segnalazione |
| Genitore/Tutore | Funzioni familiari autorizzate |

I ruoli sono una proposta: le deleghe effettive devono rispettare l'organizzazione scolastica e la normativa applicabile.

Interfaccia divisa per ruoli e accesso delle famiglie (un referente obbligatorio, un secondo facoltativo): [ADR-0018](../decisioni/0018-interfaccia-per-ruoli.md).

## Modalità didattiche

Sono da valutare profili per lezione, laboratorio, verifica e attività extrascolastica. Le modalità temporanee devono avere durata, soggetto attivatore, ambito, motivazione e comportamento in caso di perdita di connettività definiti.

## Interfaccia ad albero della scuola

Da piattaforma 1.0.22 l'interfaccia ad albero all'indirizzo `/scuola/` è la pagina principale
del server della scuola: dopo l'accesso si apre qui, per dirigenti, docenti e famiglie
([ADR-0044](../decisioni/0044-interfaccia-ad-albero.md)). Le vecchie pagine del portale
(`/preside/`, `/docente/`, `/famiglia/`, `/classe/…`, `/richieste/`) rimandano alla pagina
corrispondente dell'albero.

- **a sinistra** l'albero: istituto → plessi → classi. Il dirigente vede tutto l'istituto, il
  docente solo le sue classi;
- **in alto** le schede dell'oggetto scelto: per istituto e plesso *Riepilogo* (classi,
  studenti, dispositivi, non conformi) e *Dispositivi*; per l'istituto anche *Richieste di
  app* e *SOS* (anche archiviati, con esito, chi li ha chiusi e controllo della firma; l'apertura
  dell'elenco resta registrata), per il plesso *Planimetrie* (zone con il loro nome e beacon); per la classe *Studenti*, *Dispositivi*
  e *App*, dove il docente sblocca un'app per la lezione; ogni richiesta di app si apre con i
  pareri della famiglia e, per il docente della classe, la decisione con motivazione;
- **in basso** le attività recenti dal registro: tutte per il dirigente, le proprie per il
  docente.

- **in testata** la ricerca di studenti, classi e dispositivi (solo tra quelli che si possono
  già vedere) e, per chi ha più ruoli, la scelta del ruolo.

**Famiglie.** Il genitore vede solo *I miei figli*: per ogni figlio *Riepilogo* (classe,
relazione, dispositivi della scuola affidati), *Richieste di app* (con il parere favorevole da
dare) e *Segnalazioni* (le proprie, con il modulo per segnalare alla scuola). Niente della
scuola: né classi, né altri studenti, né dispositivi. Un figlio maggiorenne compare solo se ha
dato il consenso dal proprio tablet.

Una classe, un plesso o un figlio fuori dal proprio ambito risponde come se non esistesse e il
tentativo viene registrato.

![Scuola ad albero: riepilogo dell'istituto, dati inventati]({{ '/assets/images/gui/scuola-albero-istituto.png' | relative_url }})

![Scuola ad albero: dispositivi di una classe, dati inventati]({{ '/assets/images/gui/scuola-albero-classe.png' | relative_url }})

![Scuola ad albero: planimetria di un plesso con le zone, dati inventati]({{ '/assets/images/gui/scuola-albero-planimetria.png' | relative_url }})
