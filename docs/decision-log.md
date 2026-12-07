# Architecture decision log

Each entry records a design choice, the options considered and the trade-off accepted. Status moves from Proposed to Accepted once the object is built and tested.

---

## ADR-001: Load the worker conversion with HDL, not the REST API

**Status:** Proposed · **Objects:** CNV-02

**Context:** The conversion moves 50,000 workers at cutover (about 300 in the lab). Each worker carries several related records: person, name, email, work relationship, work terms and assignment.

**Options:**
1. HCM Data Loader (HDL) `.dat` files
2. HCM REST API, one call per worker

**Decision:** HDL. It is Oracle's bulk-load tool, loads related records together in one file, and returns error files per line that can be fixed and reloaded.

**Trade-off:** Feedback comes per load rather than per record, so errors are found after submission. Mitigated by validating codes against the lab before each load.

---

## ADR-002: Build the benefits vendor file with BI Publisher and eText, called from OIC

**Status:** Proposed · **Objects:** RPT-04, INT-01

**Context:** ClearBenefits needs a daily file of new hires and changed workers in a fixed format.

**Options:**
1. BI Publisher report with an eText template, run by OIC through the BIP SOAP service
2. HCM Extract with built-in changes-only logic
3. HCM REST API calls from OIC, with the file built in the OIC mapper

**Decision:** BI Publisher with eText. Full SQL control makes the logic easy to read, test and explain, and OIC only needs to run the report and deliver the file.

**Trade-off:** Changes-only logic must be built in SQL with a last-run-date parameter, where HCM Extracts provide it out of the box. Revisit if change detection becomes complex.

---

## ADR-003: Handle ATS placements in real time with REST, and in batch with HDL

**Status:** Proposed · **Objects:** INT-02

**Context:** Most placements arrive one at a time and should appear in HCM within 5 minutes. Some arrive as a daily file.

**Decision:** An app-driven OIC integration creates single workers through the HCM REST API. A scheduled integration turns the daily file into HDL and submits it.

**Trade-off:** Two code paths to maintain. Shared lookups and the shared error handler (EXT-01) keep their mappings and alerts the same.

---

## ADR-004: Detect terminations with the HCM ATOM feed, not a polling report

**Status:** Proposed · **Objects:** INT-03

**Context:** IT must remove system access on the day of termination.

**Options:**
1. Subscribe to the termination ATOM feed through the OIC HCM adapter
2. Run a BI Publisher report of terminations every hour and compare with the last run

**Decision:** ATOM feed. HCM publishes the change itself, so OIC does not need to keep its own record of what it already processed.

**Trade-off:** Depends on feed polling settings in the adapter. A daily reconciliation report is a fallback if events are missed.
