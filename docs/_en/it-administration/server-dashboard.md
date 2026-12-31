---
title: Server dashboard
parent: IT administration
nav_order: 7
permalink: /en/it-administration/server-dashboard/
---

# Server dashboard

The dashboard shows the status of all EduWISP servers of the network (school, family, backup,
proxy) on one page, with the tree interface (ADR-0044, point 4), following the
[risk analysis](../security-privacy/dashboard-risk-analysis.md).

**Status: steps 1, 2 and 3.** Status of all servers, three confirmed actions and a guarded
reinstall.

## Installing the dashboard

The dashboard goes on a **dedicated machine** of the admin network (2 vCPU, 2 GB RAM, 20 GB disk are
enough) and is never published on the Internet.

1. **Install:** from the EduWISP ISO pick the **"Server dashboard"** component, alone, with an address of
   the admin network. HTTPS certificate as for school and family (for a non-public name: DNS-01 or an
   uploaded certificate).
2. **Keys:** the dashboard generates its own SSH keys in `/etc/dashboard/dashboard/`; private keys never leave
   it. The "reinstall" key is encrypted, its password is in `password-chiave-reinstalla` (root only):
   keep a copy off the server with the other credentials.
3. **Managed servers:** listed in `eduwisp_dashboard_server` of the `ansible-eduwisp` role (name, address,
   SSH port, role `server`/`proxy`/`backup`, server SSH key `chiave_host`): the dashboard connects only if
   the server shows that key.
4. **On each managed server:** `eduwisp_dashboard_indirizzo` (dashboard address) and the public keys in
   `eduwisp_dashboard_chiave_stato` and `eduwisp_dashboard_chiavi_azioni`, each bound to one command and
   valid only from that address. When the dashboard moves, the old keys are removed automatically.
5. **Security logs:** the backup server also receives the dashboard's logs, without backups, through
   `eduwisp_bk_log_solo` (name, address, log certificate fingerprint).
6. **First sign-in:** with the administrator chosen in the installer, then activate an authenticator app
   code (e.g. FreeOTP or Aegis): without it the dashboard shows nothing.

- **All servers**: "All good" or what needs attention (unreachable, failed services, disk almost
  full, failed backup, expiring certificate, security updates, reboot required).
- **Per server**: Summary (Lynis score, updates, load, version), Disks, Services, Backups,
  Certificates, Logs, Actions.
- **Logs**: system warnings and errors from the last 24 hours (at most 80 lines), read from the
  server when you open the tab. The dashboard keeps no copy (`registri` key).

The Ansible roles install `/usr/local/sbin/eduwisp-stato`, which only prints the status. The
dashboard's "status" SSH key can run **only** that program (`restrict,command=…`) and **only**
from the dashboard address (`from=…`). The dashboard accepts a server only if it presents its
registered host key, and keeps only the expected, size-limited fields.

Enable it with `eduwisp_dashboard_chiave_stato` and `eduwisp_dashboard_indirizzo` in the Ansible
inventory, then run the server, backup and proxy playbooks.

**Actions** (Actions tab, each with a confirmation page; outcome, time and author are kept and
logged):

| Action | What it does | Servers |
|---|---|---|
| Update packages | Installs updates like the nightly unattended upgrades; no reboot | all |
| Backup now | Runs the backup to the backup server right away | school and family |
| Reload certificate | Checks the web server configuration and reloads it with the newly deposited certificate | school, family, proxy |
| Restart the server | Restarts the server in one minute. Asks for the server name typed by hand and the verification code; the sites are down for a few minutes | all |

![Dashboard: Actions tab]({{ '/assets/images/gui/dashboard-azioni.png' | relative_url }})

No action deletes data or archives; the backup server can only be updated. **One key per
action**: each dashboard key is bound on the server to a single action
(`command="/usr/local/sbin/eduwisp-azione backup"`), whatever the client asks. Enable them with
`eduwisp_dashboard_chiavi_azioni` (`aggiorna`, `backup`, `certificato`); each role installs only the
keys that make sense for its server and stops if two actions share a key.

**Management** tab: the functions of each server's management panel (port 9443, now kept for
emergencies only). On the proxy: list, add and remove published sites (the proxy checks again,
tests nginx and rolls back by itself). On school and family servers: renew or request a Let's
Encrypt certificate (HTTP check). Every change asks for the two-step code and is kept in the
dashboard log and in the security logs. On the server the request reaches the `eduwisp-gestione`
agent, with one key per function bound to that function only; it hands the request to the same
privileged services as the panel, so panel and dashboard share one logic.

**Linking a server to the backup**: on a freshly installed server, the Management tab has
“Link to the backup” (server name typed by hand, two-step code, quota). The dashboard has the
server prepare its backup key and log certificate, authorises it on the backup server (its own
append-only archive, quota, log fingerprint, firewall), then points the server's archive and logs
to the backup, checking the backup's host key known to the dashboard, and starts a first backup.
If the last step fails, the access is removed again. The backup's Management tab lists the
authorised servers and can remove access for those added from the dashboard (the archive stays).
They are kept in `/etc/eduwisp-backup/server-dashboard.json`, and the Ansible role keeps them even
when they are not in the inventory. Keep the archive passphrase (in the credentials file written
at installation) outside the server.

![Dashboard: sites published by the proxy]({{ '/assets/images/gui/dashboard-gestione-proxy.png' | relative_url }})

**Restore** from a chosen backup: see [Restore from a backup](restore-from-backup.md).

**Reinstall** (school, family and proxy servers only, **never the backup server**): choose a
signed ISO, upload the answers file `eduwisp.json`, type the server name, a **fresh 2FA code** and
the password of the encrypted reinstall key. It starts **after 10 minutes**, cancellable; an email
is mandatory and the request goes straight to the security logs on the backup server. The server
then rejects the request if it is the backup server, if no MAC matches or if the release signature
is wrong; otherwise it stores ISO and answers in `/eduwisp-reinstalla`, adds a GRUB entry and sets
a **one-time boot** (`grub-reboot`) from the ISO loaded into RAM (`toram`). If the server is off or
does not boot, use the USB stick on site.

![Dashboard: reinstall]({{ '/assets/images/gui/dashboard-reinstalla.png' | relative_url }})

Only the system administrator with two-factor authentication can log in; every access is logged.
The dashboard listens only on the administration network and is never installed on the proxy.

## Everything from the dashboard (29 December 2026)

IT administration does **everything** from one interface, the dashboard (ADR-0044 amendment). In this order
the dashboard takes over: the management panel of each machine (access, certificate request, proxy
sites, servers allowed on the backup); linking a newly installed server (backup key, remote logs,
certificate); platform upgrades, reboots and logs (reboots and logs done in platform 1.0.32); then the **management** of school and family: users
and groups (heads, teachers, parents, students), floor plans, Bluetooth anchors and zones. Sign-in always needs a password and an authenticator app code. Two profiles: **technician** (servers, backup, certificates, floor plans, anchors) and **office/head** (users, groups, classes); one person can hold both. Port 9443 and
SSH stay for emergencies only. Same protections as today's actions. The dashboard manages but does not
browse: the school or family server does the work, logs it and keeps the data. Locations, phone use,
reports and SOS never go through the dashboard.
