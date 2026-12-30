---
title: Comuni e Stati esteri
parent: Amministrazione IT
nav_order: 9
---

# Comuni e Stati esteri

EduWISP tiene un elenco di comuni e Stati esteri con il loro **codice catastale** (quello che
compare nel codice fiscale, per esempio H501 per Roma), la provincia, la regione e i CAP.
Serve a controllare il luogo di nascita nella registrazione dei genitori
([ADR-0038](../decisioni/0038-registrazione-dei-genitori.md)): se il codice fiscale indica un
comune dell'elenco, il luogo scritto deve essere quello. Un codice che non è nell'elenco non
blocca nessuno, quindi un elenco incompleto non impedisce le registrazioni.

## Importare l'elenco

Dall'amministrazione della scuola (`/school/`) o della famiglia (`/family/`): **Comuni e Stati
esteri → Importa da CSV**.

1. Scegli il file. Va bene:
   - l'elenco dei comuni italiani dell'ISTAT (colonne «Codice Catastale del comune»,
     «Denominazione in italiano», «Sigla automobilistica», «Denominazione Regione»);
   - l'elenco degli Stati esteri dell'ISTAT (colonna «Codice AT»);
   - un CSV semplice con le colonne `codice_catastale;nome;provincia;regione;cap;soppresso_il`.
   Separatore `;` o `,`, codifica UTF-8 o Latin-1, al massimo 5 MB.
2. Lascia spuntato **Solo prova**: vedi quanti comuni sono nuovi, aggiornati o invariati e
   quali righe vengono scartate, senza salvare nulla.
3. Togli la spunta e importa.

L'importazione aggiunge e aggiorna, **non cancella mai**: un comune soppresso resta, perché è
ancora il luogo di nascita di qualcuno. Un campo vuoto nel file non cancella quello già
scritto, quindi i CAP si possono aggiungere con un secondo file con le sole colonne
`codice_catastale;nome;cap`.

Dopo l'importazione ogni comune si può cercare (per nome, codice o CAP) e correggere a mano.

Da terminale, sul server:

```sh
cd /opt/<istanza>/project
sudo -u <istanza> ../venv/bin/python manage.py eduwisp_comuni /percorso/comuni.csv --prova
sudo -u <istanza> ../venv/bin/python manage.py eduwisp_comuni /percorso/comuni.csv
```

Senza file, il comando importa l'esempio incluso: dieci comuni e sette Stati, per le prove.
