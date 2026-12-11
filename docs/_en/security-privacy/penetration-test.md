---
title: Penetration test
parent: Security & privacy
nav_order: 4
---

# Penetration test

- **Date:** 2026-12-10
- **Type:** authorised, non-destructive assessment on own infrastructure
- **Related to:** [ADR-0025](/docs/decisioni/0025-sicurezza-dati-minori/)

This page documents the tools used and the results obtained. To protect the systems,
IP addresses, internal host names and any exploit-useful detail are omitted here; the
full report remains a confidential, non-public document.

## Scope and method

Assessment of EduWISP's internet-facing systems, carried out with the owner's
authorisation, using **non-destructive** tests from two vantage points:

- from the internal **management network**;
- from the **real internet**, routing traffic through a tethered mobile connection to
  confirm the external path.

Active tests targeted the **demo** environment (example data only), so real data was
never touched. Backup environments were verified **not exposed**; the public site
(GitHub Pages) is out of scope as a third party.

## Tools

From a **Kali Linux 2026.3** virtual machine:

| Tool | Use |
|------|-----|
| `nmap` | exposed ports and services, internal and external |
| `whatweb` | web technology fingerprinting |
| `wafw00f` | Web Application Firewall detection |
| `sslscan` | TLS protocols and ciphers |
| `nikto` | known web-server issues |
| `nuclei` | 1287+ known-vulnerability templates |
| `curl` | targeted checks of headers, methods and paths |

Application-authorisation tests ran over HTTPS with two test families, a read-only
account and real app tokens; the test data was removed afterwards.

## Results

**Outcome: good security posture. No high or critical findings.** The `nuclei` scan
produced no findings at low severity or above (informational entries only).

| # | Finding | Severity | Status |
|---|---------|----------|--------|
| 1 | Missing Content-Security-Policy header | Medium | Fixed and re-verified |
| 2 | SSH reachable from the internal network | Low | Filtered from the internet; key-only access |
| 3 | HSTS without `includeSubDomains` | Low | Fixed and deployed |
| 4 | No Web Application Firewall | Low | **Deployed**: distributed CrowdSec, edge blocking |
| 5 | Admin reachable from the internet | Low / Info | Accepted behind login + two-factor; restriction ready |
| 6 | Duplicated headers and one missing | Cosmetic | Fixed and deployed |

The medium finding (Content-Security-Policy) was **fixed and re-verified during the
engagement**. The low and cosmetic items were fixed and deployed (HSTS, headers) or
prepared in the playbook (CrowdSec WAF, opt-in per server). Internet admin access was
accepted behind authentication, mandatory two-factor and rate limiting, with the
network restriction ready to enable.

## Strengths

- **Minimal external surface:** only the web services answer from the internet;
  database, cache and internal application are filtered.
- **TLS:** 1.2 and 1.3 only (older versions refused), valid certificate.
- Full **security-header** set: HSTS, `X-Frame-Options: DENY`,
  `X-Content-Type-Options: nosniff`, `Referrer-Policy`, `Permissions-Policy`
  (camera, microphone and GPS off) and now Content-Security-Policy.
- **Cookies:** session `HttpOnly` + `Secure`; CSRF `Secure` + `SameSite=Lax`.
- **HTTP methods** limited to safe ones; sensitive paths all blocked; no directory
  listing; path traversal rejected.
- Working **login rate-limit**.
- **API:** every endpoint requires a valid token; no information leakage in errors.

## Authorization tests

Run on the demo, all **passed**:

- **Cross-parent isolation:** a parent can reach only their own children; any access
  to or change of another family's data is rejected, both ways.
- **Read-only account:** can read only its own child and cannot write anything.
- **Device / parent boundary:** one role's credentials do not work for the other; a
  device cannot address another device.
- **Two-factor** required for family control.
- **School never sees GPS**
  ([ADR-0024](/docs/decisioni/0024-controllo-familiare-completo/)): guaranteed by the guardianship filter, by the
  family module registering no model in the admin, and by location being encrypted at
  rest ([ADR-0025](/docs/decisioni/0025-sicurezza-dati-minori/)). An automated CI test now blocks any
  regression of these controls.

## Remaining

- Deploy of findings #3 and #6 to the servers (done and verified).
- CrowdSec WAF (#4): **done**. Distributed architecture (detection on app servers from HTTP logs with real client IPs, nftables blocking on the proxy, or all local on a standalone server); private-network and good-actor whitelists. Enforcing in production and shipped in the EduWISP Family ISO.
- Optional authenticated scan of application and API with OWASP ZAP.
