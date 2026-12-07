# Integrations (INT-01 to INT-03, EXT-01)

Oracle Integration Cloud (OIC) integrations between Oracle HCM Cloud and three outside systems.

| ID | Integration | Pattern | Flow |
| --- | --- | --- | --- |
| INT-01 | Daily benefits feed | Scheduled | Run RPT-04 through the BIP SOAP service → decode → PGP encrypt → SFTP to ClearBenefits |
| INT-02 | ATS placements to workers | App-driven (real time) + scheduled (batch) | REST trigger → validate → HCM REST API; daily file → HDL → UCM → load |
| INT-03 | Termination notices | Event-driven | HCM termination ATOM feed → notification to IT Service Desk |
| EXT-01 | Shared error handler | Called by the others | Log the fault, store business identifiers, send an alert |

Design choices and trade-offs: see the [decision log](../docs/decision-log.md).

## Folder contents (added as the build progresses)

| Path | Contents |
| --- | --- |
| `designs/` | Technical designs per integration |
| `screenshots/` | OIC canvas, mappings, monitoring views |
| `lookups/` | Lookup definitions as CSV |
| `payloads/` | Sample request and response payloads (synthetic) |

Exported integration archives are kept out of this repository if they contain connection details.
