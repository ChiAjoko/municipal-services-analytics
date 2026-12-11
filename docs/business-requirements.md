# MSPIMS Business Requirements

## Purpose

This document defines what the prototype must enable service managers
and the research and evaluation team to do. The requirements support
the objectives and success criteria in the [project charter](project-charter.md).

## Business Requirements

| ID | Business requirement | Stakeholder | Decision supported |
| --- | --- | --- | --- |
| BR-01 | Recreation managers need to see how much available session capacity was used, by program and reporting month. | Recreation Services manager | Identify programs to review for scheduling or capacity adjustments. |
| BR-02 | The research and evaluation team needs to identify and resolve data issues before reporting recreation performance. | Research and evaluation team | Decide whether imported data is ready for reporting or needs correction. |
| BR-03 | Service managers need to know who owns each improvement action, when it is due, and what progress has been made. | Service managers | Decide which actions need follow-up. |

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

### FR-03 — Assign and update an improvement action

The prototype must allow a service manager to create an improvement
action with a title, an assigned owner, and a due date. It must prevent
the manager from assigning the action if any of those fields is missing.

The assigned owner must be able to update the action's status and save
a follow-up note. The service manager must be able to see both updates
on the same action record.

**Acceptance example:** A Recreation Services manager assigns an action
to review Saturday swim lesson capacity. The owner changes the status
to In Progress and adds a note that they are checking attendance and
waitlist figures. When the manager reopens the action, they can see
the updated status and the note.

## Non-Functional Requirements

### NFR-01 — Protect personal information in public deliverables

Public datasets, reports, screenshots, and recorded demonstrations must
use synthetic data or appropriately licensed public data. They must
contain no identifiable personal information about real individuals.

**Verification:** Before publication, review each public deliverable,
including any underlying or downloadable data, and document the source
of any public dataset used.
