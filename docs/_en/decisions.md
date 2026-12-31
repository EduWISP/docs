---
title: Decisions (ADR)
nav_order: 7
---

# Decision log (summary)

ADRs are written in Italian (ADR-0007). This is an English summary; follow the links for the full text.

| ADR | Decision | Status |
|---|---|---|
| [0001](/docs/decisioni/0001-uso-degli-adr/) | Record design decisions as ADRs | Accepted |
| [0002](/docs/decisioni/0002-modello-scuola-famiglia/) | Two coordinated scopes: school governs security and education, family adds rules for home use | Accepted |
| [0003](/docs/decisioni/0003-target-android/) | Android target and approach: open-source EduWISP DPC, own app catalogue; devices stay as sold (no unlocking); open risk: DPC approval on GMS devices, main path is Android Enterprise verification | Proposed |
| [0004](/docs/decisioni/0004-debian-13-server/) | Debian GNU/Linux 13 as reference server platform | Accepted |
| [0005](/docs/decisioni/0005-cloud-first-self-hostable/) | Cloud-first but always self-hostable | Accepted |
| [0006](/docs/decisioni/0006-licenza/) | Licences: AGPL-3.0-or-later with attribution and trademark terms (code), CC BY-SA 4.0 (docs), name and logo excluded; DCO for contributions | Accepted |
| [0007](/docs/decisioni/0007-lingue-documentazione/) | Bilingual documentation, Italian default and authoritative | Accepted |
| [0008](/docs/decisioni/0008-conformita-normativa/) | Legal compliance (minors, GDPR, Italian law) is a blocking constraint | Accepted |
| [0009](/docs/decisioni/0009-solo-software-libero/) | Only open-source, free-of-charge components; build alternatives to proprietary services | Accepted |
| [0010](/docs/decisioni/0010-un-repository-per-modulo/) | One repository per module, so each can be owned independently | Accepted |
| [0011](/docs/decisioni/0011-multipiattaforma/) | Platform-independent core: Android is the first agent, other platforms can be added via new agents and protocol profiles | Accepted |
| [0012](/docs/decisioni/0012-responsabile-del-progetto/) | Project lead: Michele Salerno (final say on decisions, appoints module owners, owns the EduWISP name and logo) | Accepted |
| [0013](/docs/decisioni/0013-stack-tecnologico/) | Tech stack: Python 3.13 + Django 5.2 LTS, DRF, PostgreSQL 17, Celery + Valkey, HTMX + Bootstrap Italia; Kotlin agent with no Google Play Services, UnifiedPush | Accepted |
| [0014](/docs/decisioni/0014-family-control-facoltativo-multipiattaforma/) | Optional, parent-chosen Family Control: open-source parental control for the school tablet and family devices (Android, Windows, Linux first; Apple planned for a later phase); data separated from the school; no covert surveillance | Accepted (principles) |
| [0015](/docs/decisioni/0015-ambienti-del-progetto/) | Environments: server.eduwisp.org; demo with fictitious data only; pilot with real data only after DPIA, legal entity, Art. 28 agreements, ACN check and EU hosting | Accepted |
| [0016](/docs/decisioni/0016-architettura-del-server/) | Server architecture: single VM ready to scale, Celery + Valkey, separated Family and cyberbullying data, BorgBackup, platform-release upgrades, Monit monitoring, sizing | Accepted |
| [0017](/docs/decisioni/0017-server-di-backup/) | Dedicated backup server on Debian stable: append-only Borg, client-side encryption, Ansible role then ISO | Accepted |
| [0018](/docs/decisioni/0018-interfaccia-per-ruoli/) | Role-based interface: system admin managing all schools and platform settings, head teacher, teacher, family; server-side permissions, family with one main contact and an optional second, read-only "view as" for admins; adult students decide on their tablet whether families keep access | Accepted |
| [0019](/docs/decisioni/0019-app-consentite/) | App allowlist (platform and school catalogues), apps forbidden everywhere (social, VPN, Tor), school-chosen required apps, audited temporary unlocks, VPN and private DNS locked | Accepted |
| [0020](/docs/decisioni/0020-app-obbligatorie/) | Required apps flagged in the single allowlist, app logos, silent install from school-uploaded APKs (no managed Google Play) | Accepted |
| [0021](/docs/decisioni/0021-richieste-di-app/) | App requests from the tablet: optional supportive family opinion with reason, reasoned decision by a class teacher, visible to coordinator and head teacher; per-student allowed apps (learning-plan tools) | Accepted |
| [0022](/docs/decisioni/0022-app-mobili/) | Mobile apps for staff (menus per teacher, coordinator, head teacher), families and students: native Android first, JSON API with the portal's permissions, no proprietary services | Accepted |
| [0023](/docs/decisioni/0023-app-studente/) | Student app on the school tablet only: no account and no Internet, talks only to the DPC; my apps, request outcomes with the teacher's reason, adult students' choice, rules and privacy | Accepted |
| [0024](/docs/decisioni/0024-controllo-familiare-completo/) | Full family control on the child's phone, without factory reset: apps, time limits, schedules, pause, current location never hidden and without history; removal only with the parent (or from age 18); server separate from the school, which never sees location and maps | Accepted (prototype) |
| [0025](/docs/decisioni/0025-sicurezza-dati-minori/) | Maximum security for minors' data: mandatory TOTP two-step verification for family control, encrypted fields, location access log, biometric/PIN app lock, no screenshots, pinned roots, strong PIN, automated code checks | Accepted (prototype) |
| [0026](/docs/decisioni/0026-tutti-i-dispositivi-del-figlio/) | All the child's devices in one parent app: school tablet with home rules enforced by the DPC, personal devices with family control, separate data | Accepted |
| [0027](/docs/decisioni/0027-controllo-familiare-app-luoghi-tempo-reale/) | Family control: installed apps and approval of new ones, saved places, live location on request, parent-set PIN and QR pairing, Android 7, emergency calls never blocked | Accepted |
| [0028](/docs/decisioni/0028-tablet-scuola-registrazione-account/) | School tablets: self-assignment with student number and date of birth, accounts locked, camera and gallery by default, timed class unlock, deputy head | Accepted |
| [0029](/docs/decisioni/0029-controllo-familiare-chiamate/) | Family control: outgoing calls only to emergency numbers and a parent-chosen list, incoming calls always free, no call log | Accepted |
| [0030](/docs/decisioni/0030-reverse-proxy/) | Reverse proxy in front of the servers: one public IP, TLS passthrough, no access log | Accepted |
| [0031](/docs/decisioni/0031-scuola-e-famiglia-distinti/) | School and family control as separate projects; school hosting only if it cannot read the data | Accepted |
| [0032](/docs/decisioni/0032-cifratura-da-capo-a-capo/) | End-to-end encryption in family control: keys only on devices | Proposed |
| [0033](/docs/decisioni/0033-pannello-web-di-gestione/) | Web management panel for the server: management network only, fixed actions with no terminal, second factor, privilege separation | Accepted |
| [0034](/docs/decisioni/0034-aggiornamenti-automatici/) | Signed automatic updates for non-Play apps, authorised by the parent | Accepted |
| [0035](/docs/decisioni/0035-una-app-per-la-famiglia/) | One app for families, with independent school and family-control parts; everything from the apps, never from commands | Accepted |
| [0036](/docs/decisioni/0036-piu-istanze-stessa-macchina/) | Multiple EduWISP instances on the same machine | Accepted |
| [0037](/docs/decisioni/0037-crowdsec-blocco-al-bordo-multi-lapi/) | CrowdSec: edge blocking with multiple LAPIs | Accepted |
| [0038](/docs/decisioni/0038-registrazione-dei-genitori/) | Parent self-registration: email confirmation, administrator approval, personal details and tax code check | Accepted |
| [0039](/docs/decisioni/0039-app-figlio-device-owner/) | Child app as device owner: VPN and private DNS locked, location without prompts for minors | Accepted |
| [0040](/docs/decisioni/0040-blocco-dopo-password-sbagliate/) | Account lock after 5 wrong passwords: unlocked by choosing a new password from an emailed link | Accepted |
| [0041](/docs/decisioni/0041-installazione-automatica/) | Unattended install from the ISO: answers on a CIDATA volume, SSH keys, no cleartext passwords | Accepted |
| [0042](/docs/decisioni/0042-filtri-web-per-eta/) | Age-based web filters on the children's devices: on-device DNS filter, open lists, alert to the parent (with ads and tracking) | Accepted |
| [0043](/docs/decisioni/0043-segnalazioni-bullismo-e-docenti/) | Reports of bullying and of teacher misconduct: "Get help" in the child app, reports to the school never seen by the person reported | Accepted |
| [0044](/docs/decisioni/0044-interfaccia-ad-albero/) | Tree-based administration interface and a server dashboard reachable only from the local network (renamed from “console”, 29 Dec 2026; platform upgrade from the dashboard proposed 31 Dec 2026) | Accepted |
| [0045](/docs/decisioni/0045-sos-a-scuola/) | School SOS showing the zone on the floor plan | Accepted |
| [0046](/docs/decisioni/0046-notifiche-push-ntfy/) | Immediate notifications with ntfy on the server | Accepted |
| [0047](/docs/decisioni/0047-firma-di-ogni-azione/) | Signature of every action and hash-chained log | Accepted |
| [0048](/docs/decisioni/0048-mappa-dei-dispositivi/) | Map of school devices on the floor plan | Accepted |
| [0049](/docs/decisioni/0049-lingue-delle-interfacce/) | Interface languages in a translations repository | Accepted |
