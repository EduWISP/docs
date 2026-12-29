---
title: Server console
parent: IT administration
nav_order: 7
permalink: /en/it-administration/server-console/
---

# Server console

The console shows the status of all EduWISP servers of the network (school, family, backup,
proxy) on one page, with the tree interface (ADR-0044, point 4), following the
[risk analysis](../security-privacy/console-risk-analysis.md).

**Status: steps 1, 2 and 3.** Status of all servers, three confirmed actions and a guarded
reinstall.

- **All servers**: "All good" or what needs attention (unreachable, failed services, disk almost
  full, failed backup, expiring certificate, security updates, reboot required).
- **Per server**: Summary (Lynis score, updates, load, version), Disks, Services, Backups,
  Certificates, Actions.

The Ansible roles install `/usr/local/sbin/eduwisp-stato`, which only prints the status. The
console's "status" SSH key can run **only** that program (`restrict,command=…`) and **only**
from the console address (`from=…`). The console accepts a server only if it presents its
registered host key, and keeps only the expected, size-limited fields.

Enable it with `eduwisp_console_chiave_stato` and `eduwisp_console_indirizzo` in the Ansible
inventory, then run the server, backup and proxy playbooks.

**Actions** (Actions tab, each with a confirmation page; outcome, time and author are kept and
logged):

| Action | What it does | Servers |
|---|---|---|
| Update packages | Installs updates like the nightly unattended upgrades; no reboot | all |
| Backup now | Runs the backup to the backup server right away | school and family |
| Reload certificate | Checks the web server configuration and reloads it with the newly deposited certificate | school, family, proxy |

![Console: Actions tab]({{ '/assets/images/gui/console-azioni.png' | relative_url }})

No action deletes data or archives; the backup server can only be updated. **One key per
action**: each console key is bound on the server to a single action
(`command="/usr/local/sbin/eduwisp-azione backup"`), whatever the client asks. Enable them with
`eduwisp_console_chiavi_azioni` (`aggiorna`, `backup`, `certificato`); each role installs only the
keys that make sense for its server and stops if two actions share a key.

**Restore** from a chosen backup: see [Restore from a backup](restore-from-backup.md).

**Reinstall** (school, family and proxy servers only, **never the backup server**): choose a
signed ISO, upload the answers file `eduwisp.json`, type the server name, a **fresh 2FA code** and
the password of the encrypted reinstall key. It starts **after 10 minutes**, cancellable; an email
is mandatory and the request goes straight to the security logs on the backup server. The server
then rejects the request if it is the backup server, if no MAC matches or if the release signature
is wrong; otherwise it stores ISO and answers in `/eduwisp-reinstalla`, adds a GRUB entry and sets
a **one-time boot** (`grub-reboot`) from the ISO loaded into RAM (`toram`). If the server is off or
does not boot, use the USB stick on site.

![Console: reinstall]({{ '/assets/images/gui/console-reinstalla.png' | relative_url }})

Only the system administrator with two-factor authentication can log in; every access is logged.
The console listens only on the administration network and is never installed on the proxy.

## Everything from the console (29 December 2026)

IT administration does **everything** from one interface, the console (ADR-0044 amendment). In this order
the console takes over: the management panel of each machine (access, certificate request, proxy
sites, servers allowed on the backup); linking a newly installed server (backup key, remote logs,
certificate); platform upgrades, reboots and logs; then the **management** of school and family: users
and groups (heads, teachers, parents, students), floor plans, Bluetooth anchors and zones. Sign-in always needs a password and an authenticator app code. Two profiles: **technician** (servers, backup, certificates, floor plans, anchors) and **office/head** (users, groups, classes); one person can hold both. Port 9443 and
SSH stay for emergencies only. Same protections as today's actions. The console manages but does not
browse: the school or family server does the work, logs it and keeps the data. Locations, phone use,
reports and SOS never go through the console.
