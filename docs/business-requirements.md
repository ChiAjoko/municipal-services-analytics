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
