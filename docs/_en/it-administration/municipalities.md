---
title: Municipalities and foreign states
parent: IT administration
nav_order: 9
---

# Municipalities and foreign states

EduWISP keeps a list of Italian municipalities and foreign states with their **cadastral code**
(the one inside the Italian tax code, for example H501 for Rome), province, region and postal
codes. It is used to check the place of birth when parents sign up
([ADR-0038](/docs/decisioni/0038-registrazione-dei-genitori/)): if the tax code points to a
municipality in the list, the place typed must be that one. A code that is not in the list
blocks nobody, so an incomplete list never stops a registration.

## Lists already included

From platform 1.0.28 every server loads, at each install and upgrade, the official lists
bundled in the users module:

- **ISTAT** list of Italian municipalities: 7,896 current municipalities with province and region;
- **ANPR** (Ministry of the Interior) historical archive: about 2,000 more **abolished**
  municipalities, with the date they were abolished, for people born in a municipality that no
  longer exists. Only missing municipalities are taken from ANPR, because ISTAT is more up to
  date for some provinces;
- the foreign states of the sample (seven for now: the full ISTAT list cannot be downloaded
  without access to the Situas portal).

The official lists have no postal codes: add them with a CSV, as explained below.

## Importing another list

From the school (`/school/`) or family (`/family/`) administration: **Comuni e Stati esteri →
Importa da CSV**.

1. Choose the file: the ISTAT list of Italian municipalities, the ISTAT list of foreign states
   («Codice AT») or a simple CSV with `codice_catastale;nome;provincia;regione;cap;soppresso_il`.
   Separator `;` or `,`, UTF-8 or Latin-1, up to 5 MB.
2. Keep **Solo prova** (dry run) ticked to see what would change, without saving.
3. Untick it and import.

The import adds and updates and **never deletes**: an abolished municipality stays, because it
is still someone's place of birth. An empty field in the file does not erase a value already
there, so postal codes can be added with a second file holding only
`codice_catastale;nome;cap`. Every municipality can then be searched and edited by hand.

From the server terminal: `manage.py eduwisp_comuni file.csv [--prova]`; without a file it
imports the bundled sample (ten municipalities and seven states, for testing); `--ufficiali`
imports the bundled ISTAT and ANPR lists (sources and licences in `dati/FONTI.md` of eduwisp-users).
