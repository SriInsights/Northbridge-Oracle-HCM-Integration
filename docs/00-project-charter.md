# NB_PRJ_Charter_v0.1 — Project Charter and Scope

**Project:** Northbridge Corp – Oracle HCM Cloud Implementation
**Author:** Sridhar Gundumalla, Technical Consultant
**Version:** 0.1 (draft) · December 7, 2026

---

## 1. Project overview

Northbridge Corp is replacing its legacy HRIS with Oracle HCM Cloud. This project delivers the data conversion, HR reporting and system integrations needed for go-live.

Northbridge is a fictional company built as a portfolio implementation. Its workforce is the 50,000-employee synthetic HRIS from [Manavo Workforce Insights](https://github.com/SriInsights/Manavo-Workforce-Insights). All build work runs in an Oracle training lab, and no real employee or client data is used.

| System | Role |
| --- | --- |
| Legacy HRIS | System of record until cutover; source for the worker conversion |
| Oracle HCM Cloud | Target system of record for all worker data |
| TalentTrack ATS (fictional) | Sends hired candidates (placements) that must become workers in HCM |
| ClearBenefits (fictional) | Benefits vendor that receives a daily file of new hires and changes |
| IT Service Desk (fictional) | Receives termination notices so system access is removed the same day |
| Oracle Integration Cloud (OIC) | Middleware connecting HCM to the three outside systems |

## 2. Objectives and success criteria

| Objective | Success criterion |
| --- | --- |
| Convert worker data accurately | Every in-scope worker loads; source and target counts and key fields reconcile with zero unexplained differences |
| Give HR self-service reporting | Headcount dashboard and worker report run for any as-of date, and their totals tie to the conversion counts |
| Automate the benefits feed | Daily file arrives by 6:00 AM ET, PGP-encrypted, holding only new or changed records, with no duplicates across runs |
| End manual new-hire entry | An ATS placement creates a worker in HCM within 5 minutes; failures are logged and alerted |
| Close the access-removal gap | Every termination sends an IT notice the same day |
| Run without the builder | Another analyst can rerun any failed job using the runbook alone |

## 3. Scope

**In scope**

- Worker conversion through HDL: person, name, email, work relationship, work terms and assignment (current record)
- A lab load of about 300 workers; the design and scripts cover all 50,000
- Reuse of the lab's existing business unit, legal employer, departments, jobs and locations
- OTBI headcount dashboard
- BI Publisher reports: conversion reconciliation, worker detail with an as-of date, and the benefits vendor extract (eText)
- Three OIC integrations (benefits feed, ATS placements, termination notices) plus a shared error handler
- Test scripts, runbook and deployment guide

**Out of scope**

- Payroll, absence, benefits setup in HCM, talent and compensation modules
- Security role design and single sign-on
- Real connections to outside vendors; their endpoints are mocked
- Effective-dated history before the current record (a stretch goal once the current-record load is clean)

## 4. Solution architecture

See the architecture diagram in the [repository README](../README.md#solution-architecture).

## 5. RICEW inventory

See the inventory in the [repository README](../README.md#ricew-inventory). Each object gets its own functional design, technical design and test script, named by its ID.

## 6. Assumptions, constraints and risks

**Assumptions**

- The lab HCM instance allows Data Exchange (HDL) loads and BI Publisher and OTBI authoring
- The lab's existing enterprise structure is used as-is
- OIC lab access is available by week 5
- The SFTP target is the OIC File Server, or a local SFTP server reached through the connectivity agent

**Constraints**

- The lab is shared: at most about 300 workers loaded, every record prefixed `NB-`
- Synthetic data only; no lab URLs, logins or course material in this repository

**Risks**

| Risk | Impact | Mitigation |
| --- | --- | --- |
| OIC access arrives late | Integrations slip past week 8 | Build reports and conversion first; finish OIC design docs early |
| Lab role lacks HDL or BI privileges | Cannot load or author reports | Confirm privileges in week 1 |
| Lab is refreshed or wiped | Loaded data and reports lost | Keep `.dat` files, SQL and scripts in this repository; reload with one script |
| Lab codes differ from legacy codes | HDL load errors | Value mapping tab in the mapping workbook; check codes before each load |
| Scope grows | Deadline slips | Build only the RICEW list; park extras as stretch goals |

## 7. Timeline and milestones

| Phase | Weeks | Dates | Objects |
| --- | --- | --- | --- |
| Setup | 1 | Dec 7 – 13, 2026 | Charter, RICEW list, lab check |
| Conversion | 2 | Dec 14 – 20 | CNV-01, CNV-02, RPT-01 |
| Reporting | 3–4 | Dec 21 – Jan 3 | RPT-02, RPT-03, RPT-04 |
| Integrations | 5–7 | Jan 4 – 24, 2027 | INT-01, INT-02, INT-03, EXT-01 |
| Handover | 8 | Jan 25 – 31 | Testing, runbook, deployment guide, demo video |

**Gates:** data reconciled (Dec 20) · OIC access ready (Jan 4) · portfolio live (Jan 31)

## 8. Roles and RACI

Client roles are fictional and exist to practice real sign-off steps.

R = responsible, A = accountable, C = consulted, I = informed.

| Activity | Sponsor (VP HR) | HRIS manager | Benefits manager | IT security lead | Technical consultant |
| --- | --- | --- | --- | --- | --- |
| Scope and charter | A | C | I | I | R |
| Conversion mapping and load | I | A | I | I | R |
| Reports | I | A | C | I | R |
| Benefits feed (INT-01) | I | C | A | I | R |
| ATS placements (INT-02) | I | A | I | I | R |
| Termination notices (INT-03) | I | C | I | A | R |
| User acceptance testing | I | A | R | R | C |
| Go-live decision | A | R | C | C | C |

## 9. Document standards

- **Naming:** `NB_<ID>_<DocType>_v<major>.<minor>`, for example `NB_INT-01_TD_v1.0`; `NB_PRJ` for project-level documents
- **Versioning:** v0.x while drafting, v1.0 at sign-off, a version bump with a one-line change note for every later edit
- **Templates:** [functional design](templates/functional-design-template.md), [technical design](templates/technical-design-template.md), [test script](templates/test-script-template.md)
