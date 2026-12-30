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

## Importing the list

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
imports the bundled sample (ten municipalities and seven states, for testing).
