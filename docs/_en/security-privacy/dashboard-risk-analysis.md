---
title: Server dashboard, risk analysis
parent: Security & privacy
nav_order: 12
---

# Server dashboard: risk analysis

The dashboard (ADR-0044, point 4) sees and manages all EduWISP servers of a network and can
reinstall them: it is the most privileged part of the project. This analysis comes **before**
the code and sets the rules the code must follow.

**Assets:** student and family data on the servers, server availability, backup archives, the
hash-chained audit log, the dashboard keys.

**Threats:** the Internet, the school network (students), an administrator with a stolen
password, an already compromised server, a tampered update.

**Mandatory countermeasures:**

- R1: listens only on the administration network, nftables enforces it, never on the proxy,
  refuses to start on a public address;
- R2: two-factor authentication, lockout after 5 attempts, 30-minute idle sessions;
- R3: no shell: every SSH key on a server is bound to **one command** (`command=` and
  `restrict` in `authorized_keys`); actions are existing playbooks from a fixed list;
- R4: the dashboard connects to servers, never the other way round; it reads size-limited JSON
  and never puts server data into a command;
- R5: separate keys for read-only status and for each action; the reinstall key is encrypted
  and usable only after a second verification;
- R6: reinstall needs a second verification, the server name typed by hand, a 10-minute
  cancellable delay, an email to the administrator, an immediate copy of the log to backup;
- R7: the backup server cannot be reinstalled from the dashboard and archives are never deleted
  from it;
- R8: only signed ISOs and pinned playbooks;
- R9: every action goes to the hash-chained log and to the security logs on backup;
- R10: the dashboard is not needed for the servers to work.

**Personal data:** the dashboard reads no student or family data, only technical status.

**Build order:** 1) read-only status; 2) actions with confirmation; 3) reinstall.
