# Learning notes

My own notes on Oracle Fusion Cloud technical tools, written while building this project. They are short summaries in my own words, worked examples on synthetic data, and lessons from mistakes. No course material is copied here.

## Topics

| Topic | Notes | Applied in |
| --- | --- | --- |
| HCM core data model | `hcm-data-model.md` (week 2) | CNV-02, RPT-03 |
| HCM Data Loader (HDL) | `hdl.md` (week 2) | CNV-01, CNV-02, INT-02 |
| OTBI | `otbi.md` (week 3) | RPT-02 |
| BI Publisher | `bi-publisher.md` (week 4) | RPT-01, RPT-03, RPT-04 |
| Oracle Integration Cloud | `oic.md` (weeks 5–7) | INT-01, INT-02, INT-03, EXT-01 |
| Fast Formulas | `fast-formulas.md` | Stretch goal |

Each notes file follows the [notes template](_notes-template.md): what it is, key concepts, a worked example, gotchas, and interview questions I can now answer.

## Class notes (OIC)

| Class | Topic |
| --- | --- |
| 1 | [What OIC is, and a first integration](classes/oic-01-intro-first-integration.md) |
| 2 | [REST APIs and testing them in Postman](classes/oic-02-rest-apis-postman.md) |
| 3 | [Reading data with REST query parameters](classes/oic-03-rest-query-parameters.md) |
| 4 | [Calling a Fusion REST API from an OIC integration](classes/oic-04-rest-invoke-in-oic.md) |
| 5 | [Mapping values, and a first outbound file integration](classes/oic-05-mapping-and-outbound-file.md) |

## Lab tracker

Each class's "Do it yourself" section, built in my own lab with Northbridge data.

| Lab | Built from | What I build | Status |
| --- | --- | --- | --- |
| 1 | [Class 1](classes/oic-01-intro-first-integration.md) | `NB_LAB01_NEW_HIRE_EMAIL`: variables plus an email notification | Not started |
| 2 | [Class 2](classes/oic-02-rest-apis-postman.md) | Postman: GET and POST HCM workers, error codes | Not started |
| 3 | [Class 3](classes/oic-03-rest-query-parameters.md) | Postman: query parameters and paging on workers | Not started |
| 4 | [Class 4](classes/oic-04-rest-invoke-in-oic.md) | `NB_LAB04_CREATE_WORKER`: create a worker from OIC | Not started |
| 5 | [Class 5](classes/oic-05-mapping-and-outbound-file.md) | `NB_LAB05_WORKER_EXTRACT`: workers to CSV on SFTP | Not started |

## Lab log

| Date | Topic | What I did | What I learned |
| --- | --- | --- | --- |
| 2026-12-07 | Project setup | Wrote charter, RICEW inventory, design templates | How an Oracle project tracks custom objects (RICEW) |
