---
title: "ADR-0038: Registrazione dei genitori dal sito"
parent: Decisioni (ADR)
nav_order: 38
---

# ADR-0038: Registrazione dei genitori dal sito

- **Stato:** Accettata
- **Data:** 2026-12-20

## Contesto

Nel controllo familiare ([ADR-0024](0024-controllo-familiare-completo.md)) un genitore è un
utente collegato ai propri figli; i figli li crea lui dall'app. Finora l'account del genitore
lo creava a mano chi amministra l'istanza. Serve un modo per registrarsi da soli, senza aprire
la porta a chiunque: l'istanza custodisce dati di minori ([ADR-0025](0025-sicurezza-dati-minori.md)).

Il genitore di cui si parla è quello del **controllo familiare**. Il genitore nel senso della
scuola (`Role.GUARDIAN`, collegato agli studenti dell'istituto) resta collegato dalla scuola e
non si registra da sé.

## Decisione

Registrazione **aperta, con conferma dell'email e approvazione di un amministratore**.

1. Una pagina pubblica `registrati/` chiede i dati del genitore (vedi la modifica del 30
   dicembre), email, password e la dichiarazione di essere
   maggiorenne e di esercitare la responsabilità genitoriale (o la tutela). Nasce un utente
   **non attivo**: non può accedere.
2. Arriva un'email con un link monouso valido 48 ore. Il token si conserva solo come hash; la
   conferma richiede un clic (i filtri antispam che aprono i link da soli non confermano nulla).
3. Un amministratore dell'istanza approva la richiesta dal pannello `/family`: solo allora
   l'account si accende e il genitore riceve un'email. Al primo accesso l'app chiede la
   verifica in due passaggi, obbligatoria per il controllo familiare.

Vive nel modulo `eduwisp-family`, così funziona anche sull'istanza solo-famiglia, che non ha
il portale ([ADR-0031](0031-scuola-e-famiglia-distinti.md)). È **spenta di default**
(`eduwisp_family_signup`).

### Protezioni

- Il modulo non rivela se un indirizzo è già iscritto: la risposta è sempre la stessa.
- Nessun servizio esterno (niente captcha di terzi): un campo esca, il limite di richieste di
  nginx e un tetto alle richieste non ancora confermate.
- Le richieste mai confermate si cancellano alla scadenza, con il loro utente (minimizzazione).
  Si conservano i dati della pagina (vedi la modifica sotto) e gli istanti di dichiarazione,
  conferma e approvazione.
- I link di conferma non finiscono nei registri di nginx.

### Ambienti di prova

Nella demo non si spediscono email vere: con `eduwisp_family_signup_show_link` il link compare
a schermo. Un controllo del ruolo lo ammette solo dove è impostato l'avviso di ambiente di
prova ([ADR-0015](0015-ambienti-del-progetto.md)), mai in produzione.

## Modifica del 30 dicembre 2026: dati anagrafici e codice fiscale

Chiesta da Michele: la pagina chiede anche **nome e cognome** separati, **nome utente** scelto
dal genitore, **data e luogo di nascita** e **codice fiscale**. Servono all'amministratore per
riconoscere la persona prima di approvare (art. 5.1.c GDPR: dati adeguati e limitati allo
scopo; sono quelli che la scuola usa già per i genitori).

- Il codice fiscale si controlla subito, senza servizi esterni: forma, carattere di controllo,
  omocodie e coerenza con cognome, nome e data di nascita (il giorno vale sia per un uomo sia
  per una donna, +40). Il luogo di nascita si confronta con l'elenco dei comuni e degli Stati
  esteri, che l'amministratore IT importa da un CSV ([Comuni e Stati
  esteri](../amministrazione-it/comuni.md)); un codice fuori elenco non blocca.
- Chi si registra deve risultare maggiorenne dalla data di nascita.
- Il codice fiscale è salvato **cifrato** (AES-256-GCM, come gli altri dati delicati). Un'impronta
  HMAC con la chiave del progetto blocca una seconda registrazione con lo stesso codice senza
  rivelarlo: la pagina risponde come sempre.
- Come nome utente va bene anche l'indirizzo email, e la pagina lo dice sotto il campo. Il nome
  utente già usato si segnala, perché il genitore deve sceglierne un altro; l'email di un altro
  account usata come nome utente no: la pagina risponde come sempre.
- L'amministratore vede codice fiscale, data e luogo di nascita solo nella scheda della singola
  richiesta, mai nell'elenco.
- Le richieste non confermate entro 48 ore si cancellano con tutti questi dati, come prima.

## Conseguenze

- Un genitore può iniziare da solo, ma nessun account si accende senza che una persona lo
  approvi: chi amministra l'istanza resta responsabile di chi vi entra.
- Per spedire i link serve l'SMTP dell'istanza; senza, il ruolo rifiuta di accendere la
  registrazione.
- L'approvazione è manuale. Se le richieste diventassero molte si valuterà un modo per delegarla,
  con un nuovo ADR.
