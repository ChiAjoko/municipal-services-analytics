# MSPIMS Project Charter

## Business Need

The simulated municipal research and evaluation team relies on separate
data sources and manual reporting across Fire and Emergency Services,
Recreation Services, and Community and Social Programs.

Service managers need reliable information on demand, capacity, and outcomes
to make staffing, scheduling, and budget decisions. Inconsistent data and
reporting make it harder to tell whether a change in a KPI reflects a real
change in service performance or a difference in how the data was collected
or calculated.

## Project Objective

Build a prototype that brings service data from Fire and Emergency Services,
Recreation Services, and Community and Social Programs into a shared reporting
system. The prototype will help service managers compare demand, capacity,
and outcomes using consistently defined measures and track improvement actions
from assignment through follow-up.

## Project Scope

### In Scope

- Combine sample data from the three service areas in a local SQL Server database.
- Define and test a set of performance measures for each service area.
- Build Power BI reports and prototype a workflow for assigning and tracking
  service improvement actions.

### Out of Scope

- Connecting to live City of Calgary systems or using identifiable personal data.
- Deploying the prototype for operational use.

## Key Stakeholders

| Role | Responsibility in the simulation |
| --- | --- |
| Project sponsor | Sets priorities and accepts the prototype against the success criteria. |
| Fire, Recreation, and Community Services managers | Identify the decisions the reports should support and validate that the measures are useful. |
| Research and evaluation team | Defines KPIs, checks data quality, and reconciles dashboard results with SQL. |
| Improvement action owners | Test whether they can record progress and document follow-up on assigned actions. |

## Success Criteria

1. For a selected month and recreation program, the attendance-based
   fill rate displayed in Power BI matches the rate calculated
   independently in SQL using the same sessions, attendance counts,
   and available spots.
2. For a sample data import containing a duplicate record and a missing
   required field, the validation process flags both issues and excludes
   the affected records from published performance totals until corrected.
3. In a user acceptance test, a simulated service manager can assign an
   improvement action with an owner and due date. The owner can update
   its status and record a follow-up note that the manager can view.

   ## Assumptions and Constraints

- **Data availability.** Synthetic data will cover the core workflow in
  all three service areas. Appropriately licensed public datasets may
  supplement it where they fit the analysis.
- **Time.** The project is planned around 90 hours. If the scope exceeds
  that estimate, the priority is a working, tested prototype covering
  data validation, KPI reporting, and improvement-action tracking.
- **Microsoft access.** Power Apps, Power Automate, and public Power BI
  publishing depend on account access and licensing. These are open
  dependencies. Confirm access before relying on those features for the
  build or public demonstration.

  ## Key Risks

| Risk | Response |
| --- | --- |
| Power Apps or Power Automate access is unavailable when development begins. | Check account and licensing options early. If access is unavailable, document the workflow and its acceptance tests, and record which features could not be demonstrated. |
| The three service areas take longer to model than planned. | Build and test the data-to-report workflow for Recreation Services first, then extend it to Fire and Community Services. |
| Inconsistent KPI definitions cause SQL and Power BI results to differ. | Agree on each KPI's calculation and inclusion rules before building the report, then reconcile the results using the same test data and filters. |

## Milestones

| Milestone | Target | Evidence of completion |
| --- | --- | --- |
| Project definition | Days 1–2 | Charter and initial business requirements documented. |
| Data foundation | Days 3–7 | SQL Server schema created and sample data loaded and checked. |
| Analysis and reporting | Days 8–14 | Excel analysis completed and selected Power BI measures reconciled against SQL. |
| Improvement workflow | Days 15–24 | Power Apps prototype and Power Automate workflows demonstrated, subject to account and licence access. |
| Integration and testing | Days 25–28 | Test results recorded against the charter success criteria. |
| Portfolio publication | Days 29–30 | GitHub Pages site links to completed deliverables and recorded demos. |
