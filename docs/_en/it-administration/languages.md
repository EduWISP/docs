---
title: Page languages
parent: IT administration
nav_order: 10
---

# Page languages

EduWISP web pages can be read in **Italian** and **English** (ADR-0049). The language is chosen
from the menu at the top of the page, with the “Change” button, and stays saved in the browser. Without a choice the
browser language is used; if it is not available, Italian.

## Pages already translated

| Part | Italian | English |
|---|---|---|
| Family (parents' panel, sign-up) | ✓ | ✓ |
| Portal | ✓ | ✓ |
| Users: sign-in code, account security, new password, municipality import | ✓ | ✓ |
| Server dashboard | ✓ | ✓ |
| School: administration of institutes, classes, students, floor plans and beacons | ✓ | ✓ |
| ISO installer (“Lingua / Language” menu on the first page) | ✓ | ✓, from ISO v1.3.4 |
| Server management panel (port 9443): browser language or “Italiano · English” at the bottom of the page | ✓ | ✓, from ISO v1.3.4 |
| Certificate and proxy results in the panel; `eduwisp-management` terminal command (language from `LANG`, for example `LANG=en_US.UTF-8`) | ✓ | ✓, from the next ISO |

For privacy notices and legal forms the Italian version prevails.

## Where the translations live

All texts live in one repository,
[eduwisp-locales](https://github.com/EduWISP/eduwisp-locales), one file per language
(`locale/<language>/LC_MESSAGES/django.po`). The server installs it with the other modules:
nothing to configure.

## Adding a language

1. Copy the English `django.po` file into the folder of the new language (for example `de`).
2. Write the translations in `msgstr`, keeping placeholders such as `%(nome)s` unchanged.
3. Run `python strumenti/aggiorna.py --solo-mo` and `pytest -q`.
4. When the language is complete, add it to `LINGUE` in `eduwisp_locales/__init__.py`: only then
   does it appear in the menu. French is already under way.
