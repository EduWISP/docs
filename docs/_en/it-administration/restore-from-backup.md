---
title: Restore from a backup
parent: IT administration
nav_order: 5.7
---

# Restoring a server from a backup

Every night school and family servers send an encrypted backup (BorgBackup) to the backup server;
once a month they test a restore into a temporary database. This page covers the **real
restore**.

**What is restored:** the instance databases, the instance keys `cipher_key` and `secret_key`
(they belong with the database: encrypted fields need the same `cipher_key`), uploaded files
(`media`) and `privato`. System configuration is restored by Ansible, not from the backup.

**How it works:** `eduwisp-backup ripristina` checks that the chosen backup is in the archive,
saves the **current state** to `/var/backups/<instance>/prima-del-ripristino-<date>` (last two
kept), turns on the **maintenance page**, restores, migrates, restarts and verifies. If anything
fails it **rolls back automatically** and logs it to the security logs.

**From the dashboard:** server *Azioni* tab → *Ripristina da un backup…*: pick the backup from the
list read from the server's archive, type the server name and a **fresh 2FA code**. It starts
**after 10 minutes**, cancellable, with an email and a security log entry. Add the `ripristina:`
key to `eduwisp_dashboard_chiavi_azioni`. Never for the proxy (no data) or the backup server.

![Dashboard: restore from a backup]({{ '/assets/images/gui/dashboard-ripristina.png' | relative_url }})

**By hand**, as root: `eduwisp-backup elenco`, then `eduwisp-backup ripristina [BACKUP]` (default:
the latest).

**After a reinstall** reconnect the server to the backup with the **same Borg passphrase** first,
then restore. Keep the passphrase and `borg key export --paper` off the server.
