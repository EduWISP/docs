---
title: Authorities and audit log
parent: IT administration
nav_order: 6
permalink: /en/it-administration/authorities-and-audit-log/
---

# Data for the authorities and audit log check

🇮🇹 [Italiano](/docs/amministrazione-it/autorita-e-registro/)

Commands for the IT administrator on the school server, run as the instance user (e.g. `school`)
with `manage.py`.

## Extracting data for the authorities

Only on a **written request** from an authority or the head teacher.

```bash
manage.py estrai_per_autorita --richiesta "Ref. 123/2026" --operatore "Full Name" \
  --segnalazione <id> --sos <id> --studente <number> --uscita /root/export-123.json
```

- The file is readable by root only; the command prints the **SHA-256** fingerprint for the
  handover record and refuses to overwrite an existing file.
- Extracted items are **no longer deleted** automatically; the **head teacher and deputies**
  receive an email (without the content); everything is in the audit log.
- `--sblocca` with the same reference removes the hold when the case is closed.

## Checking the hash-chained audit log

Each audit event contains the fingerprint of the previous one. The server checks the chain every
day and writes the last fingerprint to the system journal, which also reaches the backup server.
Manual check: `manage.py verifica_registro`. A broken chain points to the first altered event:
inform the head teacher and the DPO at once (possible data breach, GDPR art. 33).
