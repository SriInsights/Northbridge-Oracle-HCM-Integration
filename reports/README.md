# Reports (RPT-01 to RPT-04)

HR reporting built on Oracle HCM Cloud with OTBI and BI Publisher.

| ID | Report | Tool | Purpose |
| --- | --- | --- | --- |
| RPT-01 | Conversion reconciliation | BI Publisher, SQL | Proves source and target counts and key fields match after each load |
| RPT-02 | Headcount dashboard | OTBI | Headcount by department, location and job; hires and terminations by month |
| RPT-03 | Worker detail with as-of date | BI Publisher, SQL, RTF | Worker list correct for any date, using effective-dated tables |
| RPT-04 | Benefits vendor extract | BI Publisher, eText | Fixed-format daily file consumed by INT-01 |

## Folder contents (added as the build progresses)

| Path | Contents |
| --- | --- |
| `sql/` | Data model SQL, one file per report |
| `templates/` | RTF and eText layout templates |
| `screenshots/` | OTBI analyses, dashboards and report output (synthetic data) |
