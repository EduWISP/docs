---
title: IT administration
nav_order: 5.5
has_children: true
permalink: /en/it-administration/
description: "Guide for whoever installs and runs the EduWISP servers: requirements, ISO, guided and unattended install, connecting the servers."
---

# IT administration

This section is for the **IT administrator**: whoever installs and runs the EduWISP servers of the
school, or of the family. Usually a single person.

> 🧪 **Testing phase, not for production.** Example data only, never real data about minors.

## The servers

All are installed from the **same ISO**; the installer asks what each machine becomes:

| Server | What it does | Where |
|---|---|---|
| **School** | Register, school devices, Student app | With Family, or alone |
| **Family** | Family control: location and use of the children's phones | With School, or alone |
| **Proxy** | Publishes the other servers on the Internet and blocks attacks | Dedicated machine |
| **Backup** | Holds the encrypted backup archives | Dedicated machine, never published |

The school never sees location or family-control data
([ADR-0024](/docs/decisioni/0024-controllo-familiare-completo/)).

## Order

1. [Requirements and ISO](requirements-and-iso.md).
2. Install each server: [guided](guided-install.md) or [unattended](unattended-install.md), with
   the answers stick, which is easier with more than one server.
3. [Connect the servers](connecting-the-servers.md): backup, mail, proxy, certificates.

Day to day: the [server dashboard](server-dashboard.md) and [restore from a backup](restore-from-backup.md).

Install the **backup** first, then **School and Family**, and the **proxy** last.
