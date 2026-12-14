---
title: Deployment and hosting
parent: Architecture
nav_order: 3
---

# Deployment and hosting — concept

## Requirement

Debian GNU/Linux 13 (Trixie) is the reference server operating system (ADR-0004, ADR-0005).

## Models

### Cloud hosted
An organisation or provider hosts the service in the cloud. Responsibilities, data location (EU), backup, availability and data-processing agreements must be defined. Offers for Italian state schools must meet public-sector cloud qualification requirements.

### Self-hosted
A school, school network or appointed party runs the infrastructure. Future documentation will cover sizing, updates, backup, monitoring and recovery.

## Open choices

- runtime and framework;
- database;
- queues and async processing;
- reverse proxy;
- containers or native install;
- high availability;
- backup and disaster recovery;
- metrics and logging.

## Installation order

EduWISP components (school and family application servers, edge proxy, backup server) are installed from the single ISO by selecting them at boot. Each machine is self-contained: the intrusion filter (CrowdSec) runs its own local API on every application server, and the bouncer on the proxy pulls decisions from those APIs.

### Single machine (all-in-one)

If every component lives on the same machine (for example the demo), there is no order: pick the components in the installer and the first boot configures them together.

### Multiple machines (distributed)

When components live on different machines, order matters because they depend on one another:

1. **DNS and public address** (prerequisite). The site domains must already resolve to the proxy's public address. The `eduwisp.org` zone is dynamic with DNSSEC (records are updated via `nsupdate`, see [Server architecture](server.md)).
2. **Backup.** No inbound dependencies: installing it first makes it ready to receive append-only Borg archives when the application servers come up. Never exposed to the Internet.
3. **Application servers** (school first, then family). They start the local CrowdSec API in `enforce`, configure backups to the backup server, and come up with a provisional **self-signed certificate**. The management panel is at `https://IP:9443`, reachable only from the administration network.
4. **Proxy** (edge). It publishes the servers via SNI passthrough (TLS terminates on the application servers, not on the proxy — see ADR-0030), so it must know the already-running application servers; the bouncer registers against their CrowdSec APIs. From here the public address routes traffic.
5. **Public certificates.** With proxy and DNS in place, from the management panel each application server moves from the self-signed certificate to **Let's Encrypt**: HTTP-01 validation (through the proxy) or DNS-01 (via the `eduwisp.org` zone).

In short: **DNS → Backup → Application servers → Proxy → Certificates.**

Quick checks at the end of the sequence:

- each application server answers over HTTPS with a valid certificate on its own domain;
- the panel `https://IP:9443` is reachable only from the administration network;
- on the proxy the CrowdSec bouncer is running and linked to the application servers' APIs;
- the first Borg backup to the backup server succeeded.

## Principle

Cloud-first is a design priority and a management experience; it does not mean mandatory dependency on a proprietary cloud. The architecture must remain portable and documented.
