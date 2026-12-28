---
title: School SOS, floor plans and beacons
parent: Security & privacy
nav_order: 10
---

# School SOS: floor plans and beacons

> **Proposal.** Part of ADR-0043 (reports and help), not yet approved. The code for floor plans, zones and beacons already exists in the `eduwisp-school` module, with a sample plan in the demo; the SOS button does not yet.

## Why

Bullying victims are usually alone, where adults rarely pass: a toilet, a corner of a corridor, a service staircase, a changing room. There it is hard to pick up a phone and call someone. A discreet gesture on the school tablet (or the phone) sends an SOS, and the people who must step in get **the exact zone on the school floor plan**, not a GPS point that is tens of metres off inside a building.

The position is computed **only at the moment of the SOS**: students are never tracked. Beacons only transmit; they receive and record nothing.

## Floor plans: what format they come in

In Italy, school building plans are held in the **regional school building registry** (ARES), filled in by the owner of each building (municipality or province). The regional platforms provide **DWG** (AutoCAD) plans and **PDF** plans with room uses. They are not public: schools ask the building owner for them. Every school also has the **evacuation plan** drawings, usually PDF or images.

| Format | Scale | Notes |
|---|---|---|
| **DXF** | from the file | Best: real measures. If the file has no unit, choose metres, centimetres or millimetres. |
| **DWG** | from the file | Converted to DXF with LibreDWG (`dwg2dxf`) if installed on the server; otherwise exported to DXF by any CAD program. |
| **PDF** | by hand | First page; enter the real width in metres. |
| **PNG, JPEG** | by hand | As for PDF. |

Uploaded **SVG** files are never accepted (they can contain scripts): from DXF, EduWISP generates its own SVG. Floor plans are shown **only in the school's administration**, never at a public address.

## Zones and beacons

After import, draw the **zones** and mark the **poorly supervised** ones; beacons go there first, plus a few in corridors and the atrium every 10–12 m.

![Demo floor plan: poorly supervised zones in red, beacons in green]({{ '/assets/images/sos/planimetria-esempio.png' | relative_url }})

A floor like this needs 10–15 beacons; a whole building usually 20–40. At 6–10 € each, about **150–400 € per building**, plus a battery every 2–3 years. The device that sends the SOS listens for a few seconds and takes a weighted average of the three strongest beacons: the **zone** is what matters, metre precision is not promised.

## Which beacons (low cost)

All of them transmit **iBeacon** or **Eddystone**, open standards that Android reads without pairing. Indicative prices as of December 2026.

| Model | Indicative price | Battery | Protection | When |
|---|---|---|---|---|
| **Holyiot nRF52810** (CR2032 case) | $6–9 (AliExpress, Alibaba) | CR2032, replaceable | none | **Budget choice** for classrooms, corridors, atrium. |
| **Minew E7 Plus** | $10–13 (Minew store) | 1000 mAh, replaceable | IP67 | Longer battery; toilets and changing rooms. |
| **Feasycom FSC-BP108B** | — | CR3032, up to 6 years | IP67 | Toilets, changing rooms, outdoor stairs. |
| **Feasycom FSC-BP104D** | — | replaceable, up to 10 years claimed | IP67 | Fewest battery changes. |
| **BlueUp Forte BLE** | higher | CR123A, 1–11 years | IP67 | **Italian** maker (Florence); yards and outdoor areas. |

Mount them high (over 2 m), label them («PT-01»), configure one school UUID with `major` = floor and `minor` = beacon number, 500–1000 ms interval, and **always change the factory password**. A plain beacon always sends the same code and could be imitated: the SOS also shows the device's Wi-Fi network, and rotating-ID beacons (Eddystone-EID) will be considered later.

Sources are listed on the [Italian page](/docs/sicurezza-privacy/sos-planimetrie-beacon/).
