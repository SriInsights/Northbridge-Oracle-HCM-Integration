# NB_<ID>_TD_v0.1 — Technical Design: <Object name>

| Field | Value |
| --- | --- |
| RICEW ID | <e.g. INT-01> |
| Functional design | NB_<ID>_FD_v<x.y> |
| Author | Sridhar Gundumalla |
| Version / date | 0.1 / <YYYY-MM-DD> |

## 1. Overview

<One paragraph: what is built, the pattern used, and why.>

## 2. Design diagram

<Flow diagram: trigger → steps → target. A Mermaid block or a screenshot of the OIC canvas.>

## 3. Components

| Component | Type | Name | Notes |
| --- | --- | --- | --- |
| Trigger | <Schedule / REST / ATOM feed> | | |
| Connection | <HCM / REST / SOAP / FTP adapter> | | Security policy: |
| Lookup | OIC lookup | | |
| Report / data model | BI Publisher | | Catalog path: |

## 4. Source and target

| | Source | Target |
| --- | --- | --- |
| System | | |
| Object / endpoint | | |
| Format | | |
| Authentication | | |

## 5. Field mapping

| # | Source field | Transformation | Target field | Required |
| --- | --- | --- | --- | --- |
| 1 | | | | Y |

## 6. Processing logic

1. <Step>
2. <Step>

## 7. Incremental processing

<How the object avoids reprocessing: last-run-date parameter, change flags, keys used to detect duplicates.>

## 8. Error handling

| Error | Detection | Handling | Notification |
| --- | --- | --- | --- |
| Source unavailable | | Retry <n> times, then fault | |
| Bad record | | Log and skip; continue batch | |
| Target rejects record | | | |

Business identifiers tracked in monitoring: <e.g. person number, run date>

## 9. Security

<Credentials storage, encryption (PGP keys), sensitive fields masked in logs.>

## 10. Performance and volume

<Expected volume, segmenting or chunking approach, run time target.>

## 11. Deployment

<Objects to export, connection settings per environment, lookups to migrate, schedule to set.>

## Change log

| Version | Date | Change |
| --- | --- | --- |
| 0.1 | | First draft |
