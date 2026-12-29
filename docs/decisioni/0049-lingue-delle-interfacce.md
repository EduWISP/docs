---
title: "ADR-0049: lingue delle interfacce in un repository di traduzioni"
parent: Decisioni
---

# ADR-0049: lingue delle interfacce in un repository di traduzioni

- **Stato:** Accettata (29 dicembre 2026, chiesta da Michele: «Crea un repo esterno tipo locales»)
- **Data:** 29 dicembre 2026

## Contesto

Le app Android hanno già i testi separati per lingua (`values`, `values-en`). Le interfacce web
(Django: famiglia, portale, utenti, dashboard, scuola) e l'installatore della ISO hanno invece i
testi scritti in italiano dentro le pagine e il codice. Famiglie e studenti possono non parlare
italiano, e il progetto deve potersi usare anche fuori dall'Italia. Aggiungere una lingua deve
voler dire tradurre un file, senza toccare il codice.

## Decisione

1. **gettext, lo strumento standard di Django.** Ogni testo visibile si segna da tradurre:
   {% raw %}`{% translate %}`{% endraw %} e {% raw %}`{% blocktranslate %}`{% endraw %} nelle pagine, `gettext`/`gettext_lazy` nel codice.
   Il testo di partenza resta l'italiano: senza traduzione si vede l'italiano.
2. **Un repository a parte, `EduWISP/eduwisp-locales`**, con i file `.po` (e i `.mo` compilati) di
   tutte le lingue e di tutti i moduli, in un solo dominio `django`. È un pacchetto Python
   installato dalla piattaforma come gli altri moduli, alla versione scritta nel rilascio; il
   progetto lo trova con `LOCALE_PATHS`. Contiene gli strumenti per estrarre i testi dai moduli e
   aggiornare i `.po`. Chi traduce lavora solo lì, anche con strumenti come Weblate (open source).
3. **Lingua scelta dal browser**, con l'italiano di riserva e un menu per cambiarla in ogni pagina
   (si ricorda in un cookie, senza dati personali). Le lingue offerte sono quelle scritte nel
   pacchetto, solo quando la traduzione è completa: oggi italiano e inglese; francese e altre si
   aggiungono quando sono pronte.
4. **Testi legali:** informative, consensi e moduli da firmare tradotti hanno in testa la frase
   «fa fede la versione italiana».
5. **Ordine:** famiglia e portale (pagine viste da famiglie e studenti), poi utenti, dashboard,
   scuola e installatore della ISO. Ogni pagina nuova si scrive già con i testi da tradurre.

## Conseguenze

- Il lavoro di segnatura si fa una volta per modulo; i test restano uguali, perché senza scelta di
  lingua le pagine sono in italiano come oggi.
- Una lingua nuova non richiede un rilascio dei moduli: basta una versione nuova di
  `eduwisp-locales` nel rilascio della piattaforma.
- La documentazione resta in italiano e inglese; per altre lingue si traducono manuali e guide
  rapide.

## Versione nei negozi di app

Nessun effetto: le app Android usano già le risorse per lingua di Android; per iOS si useranno i
file `.strings`/`.xcstrings`, con le stesse traduzioni.
