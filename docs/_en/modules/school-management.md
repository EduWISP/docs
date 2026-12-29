---
title: School management
parent: Modules
nav_order: 4
---

# School management

## Organisational model

EduWISP must represent:
- organisation/school;
- sites;
- classes and teaching groups;
- teachers and authorised staff;
- students;
- parents and guardians;
- devices and assignments.

## Italian school structure

| School level | Duration | Notes |
|---|---|---|
| Pre-school (*infanzia*) | — | Organised in **sections**, often mixed-age |
| Primary | 5 years | Classes 1–5 |
| Lower secondary (*scuola media*) | **3 years** | Classes 1–3 |
| Upper secondary (*superiori*) | **5 years** | Classes 1–5, with **study tracks** (*indirizzi*) |

- **A class = year + section** (e.g. 2B). **Sections vary per school** and may differ between sites of the same school.
- **Duration depends on the school level**, it is not a fixed system value.
- A comprehensive institute (*istituto comprensivo*) groups pre-school, primary and lower secondary; each site has its own level.
- Classes belong to a **school year** (1 September – 31 August). A guided **year rollover** advances classes (1A → 2A), graduates final-year classes, creates new ones and reassigns devices and policies.

### Teachers and classes

A teacher teaches in **several classes**, often across sections and years; each class has **several teachers**. A **teaching assignment** links teacher, class, subject, school year and type (curricular, class coordinator, special-needs support). Assignments change every year (and with substitutions). A teacher may work in several sites or even several schools, and sees only their own classes in each. **Permissions derive from assignments**: a teacher can trigger teaching modes only on devices of their current classes. Special-needs support pairings may reveal a disability (GDPR Art. 9): not stored unless indispensable, and then with restricted access.

## Proposed roles

| Role | Scope |
|---|---|
| Platform Administrator | Global technical management, with limited and logged data access |
| School Administrator | School configuration |
| IT Administrator | Devices, apps and technical policies |
| Head teacher / delegate | Oversight within assigned powers |
| Teacher | Authorised teaching functions |
| Cyberbullying contact person | Access to assigned cases and procedures |
| Student | Viewing information and reporting |
| Parent/guardian | Authorised family functions |

Roles are a proposal: actual delegations must follow school organisation and applicable law.

## Teaching modes

Profiles for lessons, labs, tests and out-of-school activities are to be assessed. Temporary modes must define duration, who activates them, scope, rationale and behaviour when connectivity is lost.

## School tree interface

From platform 1.0.22 the tree interface at `/scuola/` is the main page of the school server:
after signing in, head teachers, teachers and families land here (ADR-0044); the old portal pages
redirect to the matching tree page: on the left the tree (school → sites →
classes; head teachers see everything, teachers only their classes), at the top the tabs of the
selected item (Summary and Devices for school and site, plus App requests and SOS (archived ones too, with outcome and signature check) for the school and Floor plans for a site; Students, Devices and Apps for a class,
where teachers unlock an app for the lesson), at the bottom the recent activity from the audit
log, and in the header a search for students, classes and devices (only among those the user
can already see) plus the role switch. Each app request opens with the family's opinions and,
for the class teacher, the decision with its reason. Families see only *My children*: per child
Summary, App requests and Reports (with the form to report to the school), and nothing of the
school. Anything outside one's scope answers as if it did not exist, and the attempt is logged.
