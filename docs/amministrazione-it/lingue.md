---
title: Lingue delle pagine
parent: Amministrazione IT
nav_order: 10
---

# Lingue delle pagine

Le pagine web di EduWISP si possono leggere in **italiano** e in **inglese** (ADR-0049). La lingua
si sceglie dal menu in alto nella pagina, con il pulsante «Cambia», e resta salvata nel browser. Senza scelta si usa la
lingua del browser; se non è disponibile, l'italiano.

## Pagine già tradotte

| Parte | Italiano | Inglese |
|---|---|---|
| Famiglia (pannello dei genitori, registrazione) | ✓ | ✓ |
| Portale | ✓ | ✓ |
| Utenti: accesso con il codice, sicurezza dell'account, nuova password, importazione dei comuni | ✓ | ✓ |
| Dashboard dei server | ✓ | ✓ |
| Scuola: amministrazione di istituti, classi, studenti, planimetrie e beacon | ✓ | ✓ |
| Installatore della ISO (menu «Lingua / Language» nella prima pagina) | ✓ | ✓, dalla ISO v1.3.4 |
| Pannello di gestione del server (porta 9443): lingua del browser o «Italiano · English» in fondo alla pagina | ✓ | ✓, dalla ISO v1.3.4 |
| Esiti di certificato e proxy nel pannello; comando `eduwisp-management` da terminale (lingua di `LANG`, per esempio `LANG=en_US.UTF-8`) | ✓ | ✓, dalla prossima ISO |

Nelle informative e nei moduli legali fa fede la versione italiana.

## Dove stanno le traduzioni

Tutti i testi stanno in un solo repository,
[eduwisp-locales](https://github.com/EduWISP/eduwisp-locales), un file per lingua
(`locale/<lingua>/LC_MESSAGES/django.po`). Il server lo installa con gli altri moduli: non c'è
niente da configurare.

## Aggiungere una lingua

1. Copia il file `django.po` dell'inglese nella cartella della nuova lingua (per esempio `de`).
2. Scrivi le traduzioni in `msgstr`, lasciando uguali i segnaposto come `%(nome)s`.
3. Lancia `python strumenti/aggiorna.py --solo-mo` e `pytest -q`.
4. Quando la lingua è completa, aggiungila a `LINGUE` in `eduwisp_locales/__init__.py`: solo
   allora compare nel menu. Il francese è già avviato.
