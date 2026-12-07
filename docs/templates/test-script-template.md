# NB_<ID>_TS_v0.1 — Test Script: <Object name>

| Field | Value |
| --- | --- |
| RICEW ID | <e.g. INT-01> |
| Test phase | Unit / SIT / UAT |
| Environment | Oracle training lab |
| Tester | Sridhar Gundumalla |
| Date | <YYYY-MM-DD> |

## Preconditions

- <e.g. 300 NB- workers loaded and reconciled (CNV-02)>
- <e.g. Lookup NB_BENEFIT_PLAN_CODES deployed>

## Test cases

| TC ID | Scenario | Type | Steps | Test data | Expected result | Actual result | Pass / Fail | Evidence |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-01 | Happy path | Positive | | | | | | screenshots/TC-01.png |
| TC-02 | No changes since last run | Positive | | | Empty file or no file, per FD | | | |
| TC-03 | Missing required field | Negative | | | Record logged and skipped; batch continues | | | |
| TC-04 | Duplicate record | Negative | | | | | | |
| TC-05 | Target unavailable | Negative | | | Fault raised, notification sent | | | |
| TC-06 | Rerun after failure | Recovery | | | No duplicates in target | | | |

## Defects found

| Defect ID | TC ID | Description | Root cause | Fix | Retest result |
| --- | --- | --- | --- | --- | --- |
| | | | | | |

## Sign-off

| Role | Name | Result | Date |
| --- | --- | --- | --- |
| Tester | Sridhar Gundumalla | | |
| Business owner | | | |
