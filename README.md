# Oracle HCM Cloud Implementation: Conversion, Reporting and Integrations

An end-to-end Oracle HCM Cloud implementation built the way a client project runs: a charter, a RICEW inventory, design documents, builds, test scripts and a runbook.

**Scenario:** Northbridge Corp (a fictional company) is replacing its legacy HRIS with Oracle HCM Cloud. As the technical consultant, I own the worker data conversion, HR reporting, and the integrations between HCM and three outside systems.

> **Note:** All data is synthetic, drawn from the 50,000-employee HRIS I built in [Manavo Workforce Insights](https://github.com/SriInsights/Manavo-Workforce-Insights). All build work runs in an Oracle training lab environment. No real employee, client or employer data is used.

---

## Solution architecture

```mermaid
flowchart LR
    subgraph EXT[Outside systems]
        LEG[Legacy HRIS<br/><i>source of worker data</i>]
        ATS[TalentTrack ATS<br/><i>sends hired candidates</i>]
        BEN[ClearBenefits<br/><i>gets daily change file</i>]
        ITD[IT Service Desk<br/><i>removes system access</i>]
    end

    CNV[CNV-02 Conversion<br/><i>Python builds .dat files</i>]

    subgraph OIC[Oracle Integration Cloud]
        I2[INT-02 Placements<br/><i>real time + daily batch</i>]
        I1[INT-01 Benefits feed<br/><i>daily, SFTP + PGP</i>]
        I3[INT-03 Terminations<br/><i>event-driven</i>]
        E1[EXT-01 Error handler<br/><i>shared by all integrations</i>]
    end

    subgraph HCM[Oracle HCM Cloud]
        HDL[HDL / Data Exchange]
        REST[HCM REST API]
        BIP[BI Publisher]
        ATOM[ATOM feeds]
        OTBI[OTBI + BIP reports]
    end

    LEG --> CNV --> HDL
    ATS --> I2 --> REST
    BIP --> I1 --> BEN
    ATOM --> I3 --> ITD
```

The conversion runs once at cutover. The three integrations run every day after go-live.

---

## RICEW inventory

| ID | Object | Type | Tools | Status |
| --- | --- | --- | --- | --- |
| CNV-01 | Foundation data check (departments, jobs, locations) | Conversion | HDL, Excel | Not started |
| CNV-02 | Worker conversion | Conversion | HDL, Python | Not started |
| RPT-01 | Conversion reconciliation report | Report | BI Publisher, SQL | Not started |
| RPT-02 | Headcount dashboard | Report | OTBI | Not started |
| RPT-03 | Worker detail report with as-of date | Report | BI Publisher, SQL, RTF | Not started |
| RPT-04 | Benefits vendor extract | Report | BI Publisher, eText | Not started |
| INT-01 | Daily benefits feed to ClearBenefits | Interface: outbound, scheduled | OIC, BIP SOAP, PGP, SFTP | Not started |
| INT-02 | ATS placement to HCM worker | Interface: inbound, real time + batch | OIC, HCM REST, HDL | Not started |
| INT-03 | Termination notice to IT Service Desk | Interface: outbound, event-driven | OIC, ATOM feed | Not started |
| EXT-01 | Shared error handler | Extension | OIC | Not started |

RICEW = Reports, Interfaces, Conversions, Extensions, Workflows: the standard inventory of custom objects on an Oracle project.

---

## Skills demonstrated

- **Data conversion:** HCM Data Loader (HDL), Worker.dat object hierarchy, effective dating, load error resolution, source-to-target reconciliation
- **Reporting:** OTBI subject areas and dashboards; BI Publisher data models in SQL on HCM tables, RTF layouts, eText vendor files, scheduling
- **Integration:** Oracle Integration Cloud scheduled, app-driven and event-driven patterns; HCM, REST, SOAP and FTP adapters; lookups; Stage File; PGP; fault handling and resubmission
- **Delivery:** functional and technical designs, test scripts (SIT/UAT), runbook, deployment guide, architecture decision records

---

## Repository layout

| Folder | Contents |
| --- | --- |
| [`docs/`](docs/) | Project charter, architecture decisions, design templates |
| [`conversion/`](conversion/) | Mapping workbook, Python scripts, sample `.dat` files |
| [`reports/`](reports/) | BI Publisher SQL, RTF and eText templates, OTBI screenshots |
| [`integrations/`](integrations/) | OIC design notes, mapping screenshots, lookup definitions |
| [`testing/`](testing/) | Test scripts and results |
| [`learning-notes/`](learning-notes/) | My notes on HDL, OTBI, BI Publisher and OIC, plus a lab log |

---

## Progress log

| Week | Dates | Focus | Status |
| --- | --- | --- | --- |
| 1 | Dec 7 – 13, 2026 | Project setup: charter, RICEW inventory, lab access check | In progress |
| 2 | Dec 14 – 20 | Conversion (CNV-01, CNV-02) and reconciliation (RPT-01) | Planned |
| 3–4 | Dec 21 – Jan 3 | Reporting: OTBI dashboard, BIP worker report, vendor extract | Planned |
| 5–7 | Jan 4 – 24, 2027 | OIC integrations and shared error handler | Planned |
| 8 | Jan 25 – 31 | Testing, runbook, deployment guide, demo video | Planned |

---

## About me

Sridhar Gundumalla: HRIS, data engineering and integration professional with 8 years across HR operations and HR technology. Azure Solutions Architect and AWS Solutions Architect – Associate certified.

[LinkedIn](https://www.linkedin.com/in/gundumallasridhar)
