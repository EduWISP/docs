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

**Status: step 1, read-only.** Actions and reinstall come in later steps.

- **All servers**: "All good" or what needs attention (unreachable, failed services, disk almost
  full, failed backup, expiring certificate, security updates, reboot required).
- **Per server**: Summary (Lynis score, updates, load, version), Disks, Services, Backups,
  Certificates.

The Ansible roles install `/usr/local/sbin/eduwisp-stato`, which only prints the status. The
console's "status" SSH key can run **only** that program (`restrict,command=…`) and **only**
from the console address (`from=…`). The console accepts a server only if it presents its
registered host key, and keeps only the expected, size-limited fields.

Enable it with `eduwisp_console_chiave_stato` and `eduwisp_console_indirizzo` in the Ansible
inventory, then run the server, backup and proxy playbooks.

Only the system administrator with two-factor authentication can log in; every access is logged.
The console listens only on the administration network and is never installed on the proxy.
