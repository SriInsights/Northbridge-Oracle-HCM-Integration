# Conversion (CNV-01, CNV-02)

Moves worker data from the legacy HRIS (synthetic dataset) into Oracle HCM Cloud with HCM Data Loader (HDL).

## Objects

| ID | Object | Output |
| --- | --- | --- |
| CNV-01 | Foundation data check | List of lab departments, jobs and locations, mapped to legacy codes |
| CNV-02 | Worker conversion | `Worker.dat` covering person, name, email, work relationship, work terms and assignment |

## Load sequence

1. Confirm foundation data exists in the lab (CNV-01)
2. Generate `Worker.dat` from the legacy extract with the Python script
3. Zip and load through Data Exchange → Import and Load Data
4. Review the load results; fix error lines and reload
5. Reconcile source and target with RPT-01

## Folder contents (added as the build progresses)

| Path | Contents |
| --- | --- |
| `mapping/` | Mapping workbook: legacy field → HDL attribute, transformation rules, value mappings |
| `scripts/` | Python that turns the legacy extract into `.dat` files |
| `hdl-samples/` | Sample `.dat` files (synthetic records only) |
| `load-results/` | Load summaries, error analysis and fixes |

## Lab rules

- Every record uses the `NB-` prefix in its source key and person number
- At most about 300 workers loaded into the shared lab
