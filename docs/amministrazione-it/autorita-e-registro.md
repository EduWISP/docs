---
title: Autorità e registro
parent: Amministrazione IT
nav_order: 6
---

# Dati per le autorità e controllo del registro

🇬🇧 [English](/docs/en/it-administration/authorities-and-audit-log/)

Comandi per l'amministratore IT sul server della scuola, da lanciare come utente dell'istanza
(per esempio `school`):

```bash
cd /opt/school/project
sudo -u school env DJANGO_SETTINGS_MODULE=eduwisp_server.settings \
  /opt/school/venv/bin/python manage.py <comando> ...
```

## Estrarre dati per le autorità

Solo su **richiesta scritta** di un'autorità o del dirigente ([ADR-0045](../decisioni/0045-sos-a-scuola.md)).

```bash
manage.py estrai_per_autorita --richiesta "Prot. 123/2026" --operatore "Nome Cognome" \
  --segnalazione <id> --sos <id> --studente <numero> --uscita /root/estrazione-123.json
```

- `--segnalazione` e `--sos` si possono ripetere; `--studente` prende tutto di uno studente.
- Il file è leggibile solo da root; il comando stampa l'**impronta SHA-256** da riportare nel
  verbale di consegna. Se il file esiste già il comando si ferma.
- Quanto estratto **non viene più cancellato** in automatico. **Dirigente e vicepresidi**
  ricevono un'email (senza il contenuto). Tutto resta nel registro degli accessi.
- Il file contiene dati di minori: consegnarlo cifrato o su supporto custodito e cancellarlo
  dal server dopo la consegna (`shred -u`).

Per togliere il blocco quando il procedimento è chiuso:

```bash
manage.py estrai_per_autorita --richiesta "Prot. 123/2026" --operatore "Nome Cognome" --sblocca
```

## Controllo del registro a catena

Il registro degli accessi è a catena ([ADR-0047](../decisioni/0047-firma-di-ogni-azione.md)): ogni
evento contiene l'impronta del precedente. Il server lo controlla da solo ogni giorno e scrive
l'ultima impronta nel giornale di sistema, che arriva anche al server di backup con i log
remoti. Per controllarlo a mano:

```bash
manage.py verifica_registro
```

Se la catena è rotta il comando indica il primo evento alterato: avvisare subito il dirigente e
il DPO (possibile violazione dei dati, art. 33 GDPR).

## Firma delle azioni dal telefono

Da piattaforma 1.0.16 ogni azione del personale su segnalazioni e SOS (prendere in carico,
annotare, chiudere, «sto andando», archiviare) è firmata dal telefono
([ADR-0047](../decisioni/0047-firma-di-ogni-azione.md)):

- dopo l'accesso, l'app Scuola crea una chiave ECDSA P-256 nel chip sicuro del telefono e
  manda al server solo la parte pubblica;
- prima di ogni azione l'app chiede impronta, volto o PIN (Android 11 e successivi);
- il server controlla firma, ora (tolleranza 5 minuti) e che la firma non sia già stata usata;
  la firma finisce nell'evento del registro a catena (`details.firma`);
- **periodo di passaggio:** fino al 28 gennaio 2027 i telefoni senza chiave possono ancora
  agire senza firma; dopo, le loro azioni vengono rifiutate. La data si cambia con
  `EDUWISP_FIRMA_OBBLIGATORIA_DAL` nelle impostazioni.

Per cambiare telefono basta rifare l'accesso: il vecchio token e la sua chiave non valgono più.
