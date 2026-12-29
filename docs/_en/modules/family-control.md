---
title: Family Control
parent: Modules
nav_order: 5
---

# Family Control

A **free, open-source** parental control integrated with the school's rules. It is **optional**: only the parent or guardian can turn it on (ADR-0014). The [Italian page](/docs/moduli/family-control/) is authoritative.

## Two coordinated scopes (ADR-0002)

The school governs the school tablet (security, education); parents can add rules for home use, without overriding security or mandatory education.

## Devices

| Device | How | Status |
|---|---|---|
| School tablet | Family rules applied by the EduWISP DPC | Planned |
| Family Android phones and tablets | [`eduwisp-family-android`](https://github.com/EduWISP/eduwisp-family-android) app, **no factory reset** (ADR-0024) | Prototype 0.1.0 |
| Windows PC | `eduwisp-desktop-agent` | Planned (signing via SignPath Foundation, to apply) |
| macOS | `eduwisp-desktop-agent` | **Planned for a later phase** |
| Linux PC | `eduwisp-desktop-agent` | Planned |
| iPhone, iPad | — | **Planned for a later phase** |

## Features

**Planned:** daily time limits, time slots, web content filtering by category, allowed/blocked apps, aggregated usage summaries visible to the child too, extra-time requests, instant pause; on the child's phone, current location **visible to the child**, with no history and from 18 only with their consent (ADR-0024). **Both parents** follow the child together: one invites the other with a 24-hour code; each can stop following, neither can remove the other, and the child always sees who follows.

**The school never sees location, maps or personal phone usage**: they are a safety tool for parents. They do not appear in the portal, the admin or "view as", and are not kept in server logs. In production family control runs on a separate instance.

**Excluded:** reading messages, chats or email; keylogging; screenshots or screen recording; call recording; location history; location tracking hidden from the child.

## Parent web panel

Besides the Parent app there is a web panel at `/genitore/` on the family server (for example `https://family.eduwisp.org/genitore/`). It is laid out as a tree (ADR-0044):

- **on the left** the children and, under each one, Devices, Rules, Apps, Sites, Location and Requests;
- **in the middle** the tabs of the selected child: summary, immediate pause (15, 30, 60 or 120 minutes), time requests to grant or refuse;
- **at the bottom** the recent activity of all children.

Security rules:

- **two-step verification** is required: without it the panel does not open;
- each parent sees **only their own children**;
- the **location** is read only in its own tab and every reading is logged, as in the app;
- login attempts are rate-limited by the web server.

The **Rules** tab changes daily time, night pause, approval of new apps and calls only to allowed numbers, with the same checks as the app. The **Apps** tab blocks apps and sets daily minutes for each, device by device; the **Sites** tab chooses blocked categories and always-allowed or always-blocked sites (ADR-0042). Once of age, the young person decides the site filter. The panel also creates the **code to link a new device** (Devices tab, valid 15 minutes, shown once), manages the **always-allowed numbers** (Rules tab; 112 is always possible) and decides **requests to open a site** (Sites tab).

![Parent web panel, summary of a child with sample data]({{ '/assets/images/gui/pannello-genitore.png' | relative_url }})

## Principles

Parent's explicit choice (can be turned off anytime, never imposed by the school); data separated from the school; transparency towards the child with age-appropriate defaults; no copying of commercial products' names, brands or interfaces.

## Open points

Data controllership, separated parents, involvement of children aged 14+, Apple support: see ADR-0014.
