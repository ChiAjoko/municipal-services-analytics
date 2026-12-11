# MSPIMS Business Requirements

## Purpose

This document defines what the prototype must enable service managers
and the research and evaluation team to do. The requirements support
the objectives and success criteria in the [project charter](project-charter.md).

## Business Requirements

| ID | Business requirement | Stakeholder | Decision supported |
| --- | --- | --- | --- |
| BR-01 | Recreation managers need to see how much available session capacity was used, by program and reporting month. | Recreation Services manager | Identify programs to review for scheduling or capacity adjustments. |

## Functional Requirements

### FR-01 — Display recreation session capacity used

**Supports:** BR-01

- The Power BI report must let recreation managers filter by program
  and reporting month.
- For those filters, the report must calculate the attendance-based
  fill rate as total recorded attendances divided by total available
  spots across sessions that took place in the selected month.
- If there are no available spots across those sessions, display
  “No data” for the fill rate.

**Acceptance example:** Given four sessions that took place in the
selected month, each with 20 available spots, and 72 total attendances,
the report displays a fill rate of 90%.

### FR-02 — Flag invalid recreation session records

Before loading recreation session records for reporting, the import
process must flag duplicate session IDs and records missing a required
field. It must record the reason for each flag and exclude flagged
records from reporting totals until they are corrected and pass validation.

**Acceptance example:** Given a test import with two rows sharing a
session ID, one separate row missing its session date, and one valid
row, the process flags both duplicate rows and the row with the missing
date. Only the valid row contributes to the report.
