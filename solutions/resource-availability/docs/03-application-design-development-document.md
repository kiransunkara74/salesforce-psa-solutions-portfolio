# Resource Availability — Application Design & Development Document

*Version 1.0 · December 2026 · Owner: Kiran Sunkara*

**Contents:** [1. Executive summary](#1-executive-summary) · [2. Business problem](#2-business-problem-and-objectives) · [3. Stakeholders](#3-stakeholders-and-users) · [4. Requirements](#4-requirements) · [5. Use cases](#5-use-cases) · [6. Solution design](#6-solution-design) · [7. Development](#7-development) · [8. Testing](#8-testing) · [9. Deployment](#9-deployment-and-rollout) · [10. Risks](#10-risks-limitations-and-future-enhancements) · [11. Related documents](#11-related-documents)

## 1. Executive summary

Resource Availability turns Resource Planner, timecards and resource requests into one live view of who is free, who is over-booked, whether time was charged as planned, and how much billable work lies ahead, across five delivery practices. It runs on Claude over live Salesforce PSA data with no new infrastructure.

| | |
| --- | --- |
| **Problem** | Staffing, timecard compliance and forecasting each needed separate Resource Planner views, reports and spreadsheets, with leave and holidays handled by hand. |
| **Solution** | A Claude Dashboard artifact with 30 live read-only SOQL queries and a skills file, four tabs, and optional Gmail drafts for follow-ups. |
| **Users** | Practice leads, resource and delivery managers for REX, MIND, MINT, SPARK and Managed Services. |
| **Key capabilities** | Weekly and daily availability; skills-based staffing search; allocated vs actual; timecard compliance and violations with draft follow-ups; billable forecast with held requests, revenue and bench by practice. |
| **Platform** | Claude artifact (Dashboard type) + Salesforce PSA (+ Gmail, optional) |
| **Owner** | Kiran Sunkara |

## 2. Business problem and objectives

### The problem

- **Availability was hard to read.** Resource Planner shows allocations, but not free hours after PTO and India holidays, and not across a whole practice for several weeks at once.
- **Holidays and leave were double counted or missed.** Holidays can appear in timecards, in Resource Planner, or only on the India holiday calendar.
- **Staffing relied on memory.** Matching a new assignment's skills and hours to people meant cross-checking a skills sheet with Resource Planner.
- **Plan vs actual was invisible.** Comparing allocated hours with charged hours needed the Est vs Actuals report plus manual filtering, with different rules for billable and all-project views.
- **Timecard follow-up was manual.** Finding who had not filled, submitted or fixed last week's timecard, and writing to each person, took time every Monday; repeat violations were tracked in a separate report.
- **Forecast was fragmented.** Billable forecast, held requests, revenue and bench were not visible together by practice.

### Objectives

| # | Objective | How the tracker meets it |
| --- | --- | --- |
| O1 | See free hours per person and week, net of leave and holidays | Team availability: weekly grid, chart and Resources table |
| O2 | Count each holiday once | Largest of timecards, Resource Planner and the India list |
| O3 | Staff assignments on skills and hours | Staff an assignment: skills tracker + availability |
| O4 | Compare allocated with charged hours | Allocated vs actual, four views, week or day |
| O5 | Speed up timecard follow-up | Compliance status, violations, Gmail drafts |
| O6 | Show billable outlook and bench by practice | Forecasted Hours: donuts, grid, revenue |
| O7 | No data handling overhead | Live read-only queries; nothing stored outside Salesforce |

## 3. Stakeholders and users

| Role | Interest | Main tabs |
| --- | --- | --- |
| Owner / builder | Accurate, maintainable tool | All; sole editor |
| Practice leads | Utilisation, bench, compliance | Team availability, Forecasted Hours, violations |
| Resource managers | Staffing and over-booking | Team availability, Staff an assignment |
| Delivery managers | Plan vs actual on their projects | Allocated vs actual |
| Leadership | Billable outlook, compliance trends | Forecasted Hours, Timecard violations |
| Resources | Receive timecard reminders | Gmail drafts sent by their manager |
| Salesforce administrators | Access and data quality | None directly |

## 4. Requirements

### Functional requirements

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-01 | Filter by one or more of five practices, roles, and a Sunday–Saturday week range (quick ranges 4–16 weeks). | Must |
| FR-02 | Show per person and week: capacity (40 h), project, non-project, PTO, holiday and free hours; flag over-booking. | Must |
| FR-03 | Count each holiday once: largest of holiday timecards, Resource Planner holiday code, and the India holiday list for Region India. | Must |
| FR-04 | Let users choose which codes count as project hours (client projects by default) and switch PTO and holidays on or off. | Must |
| FR-05 | Day view of availability from each assignment's schedule and exceptions. | Should |
| FR-06 | List a person's assignments with project, PM, status, billable, bill rate, allocated hours and dates. | Must |
| FR-07 | Find resources with chosen skills at a minimum rating and enough free hours for given dates. | Should |
| FR-08 | Compare allocated with charged hours for completed weeks, in four views (all projects / billable; approved / approved + submitted), by week or day. | Must |
| FR-09 | Show last week's timecard status per resource against 40 hours. | Must |
| FR-10 | Show timecard violations from PSA's missing-timecard records, with the leadership report's filters; flag 3 or more. | Must |
| FR-11 | Save one Gmail draft per person needing follow-up, on request only; never send. | Should |
| FR-12 | Forecast future billable and non-billable hours per person and week, with revenue, optionally including held requests. | Must |
| FR-13 | Show billable, held, non-billable and bench share of capacity per practice. | Should |
| FR-14 | Untick people from all totals; default to a named team; reset. | Must |
| FR-15 | Explain every metric in place (info tooltips). | Should |

### Non-functional requirements

| ID | Requirement | How it is met |
| --- | --- | --- |
| NFR-01 | Live data | Queries run on page open and filter change |
| NFR-02 | Respect Salesforce security | Each viewer's own connector login |
| NFR-03 | No changes to Salesforce | SELECT-only queries |
| NFR-04 | Writes only with explicit consent | Gmail drafts only on button press; nothing sent |
| NFR-05 | Safe query inputs | Numeric year/day parameters with min/max rules; list parameters |
| NFR-06 | Traceable numbers | Every figure marked to its dataset; calc code visible |
| NFR-07 | Responsive | Runs at full width and beside a chat |
| NFR-08 | Bounded load | Range caps (16/26 weeks, 13 for actuals, 52 for violations); 2,000 rows per query |

## 5. Use cases

| ID | Actor | Goal | Main flow | Outcome |
| --- | --- | --- | --- | --- |
| UC-01 | Resource manager | Find who can take work soon | Team availability → 4 weeks → Show: has free time | Ranked list by net available hours |
| UC-02 | Resource manager | Spot over-booking | Team availability → chart above capacity; Booked % > 100% | People and weeks to rebalance |
| UC-03 | Practice lead | Staff a quoted assignment | Staff an assignment → dates, hours, rating, skills → Find resources | Verdict per person |
| UC-04 | Resource manager | Check someone's assignments | Click a name → Assignments panel | Projects, PM, rates, dates |
| UC-05 | Delivery manager | Check time charged vs plan | Allocated vs actual → Last 4 weeks → expand names | ▼ / ▲ cells per project |
| UC-06 | Practice lead | Monday timecard chase | Timecard compliance → Generate drafts → send from Gmail | One reviewed email per person |
| UC-07 | Practice lead | Review repeat violations | Timecard violations → H2 | People with 3+ violations flagged |
| UC-08 | Leadership | Billable outlook and bench | Forecasted Hours → Next quarter → Forecast + held | Billable, held, non-billable and bench % per practice, revenue |
| UC-09 | Practice lead | See forecast gaps per person | Forecasted Hours → grid | Red / amber weeks to fill |
| UC-10 | Any user | Understand a number | i icon or Sources panel | Definition and query |

## 6. Solution design

### Options considered

| Option | Pros | Cons | Decision |
| --- | --- | --- | --- |
| Resource Planner and standard reports | Native | No net-of-leave availability across weeks; holiday sources not combined; no skills match; manual follow-ups | Not chosen |
| Custom Lightning app in Salesforce | Native, reusable | Development and deployment cycles in the org; skills data lives outside Salesforce | Not chosen for this phase |
| Spreadsheet from exports | Familiar | Stale, manual, data copied out | Not chosen |
| BI tool | Strong visuals | Licences, pipeline, no draft emails | Not chosen |
| **Claude Dashboard artifact over live SOQL** | Live, fast to change, per-user access, transparent logic, can call Gmail on request | 2,000-row cap per query; needs connectors | **Chosen** |

### Chosen approach

A Claude Dashboard artifact with 30 read-only SOQL datasets and one skills file, 30 loaders and 16 calcs, and one HTML page with four tabs. Queries run with each viewer's Salesforce login; Gmail is called only from the Generate drafts buttons. Architecture and data model: see the [Technical Design & Developer Guide](02-technical-design-developer-guide.md).

### Key design decisions

| Decision | Rationale |
| --- | --- |
| Est vs Actuals as the main source | It is exactly what Resource Planner shows, per week, with estimates and actuals together |
| Holiday = largest of three sources | India holidays are not always in timecards or Resource Planner; taking the largest avoids double counting |
| User-chosen project codes | Teams disagree on whether internal codes count as project work |
| Dates as numeric year + day-of-year parameters | Strict numeric validation; no free text reaches SOQL |
| Dummy Ids in empty lists | SOQL rejects `IN ()`; a placeholder keeps queries valid when nothing is unticked |
| Completed weeks only for actuals | Partial weeks would show false shortfalls |
| Violations from PSA's own records with the leadership report's filters | Numbers match what leadership already reviews |
| Drafts, never send | Manager reviews every email; no unattended writes |
| Held requests optional in forecast | Shows committed vs pipeline views; probability weighting for realism |
| Range caps | Keep each query under 2,000 rows and pages responsive |

## 7. Development

Built iteratively with Claude: each change was described in plain language, Claude wrote or adjusted queries and page code, and results were checked against Resource Planner and Salesforce reports before the next change. The stored page has gone through 123 saved versions; dataset changes are dated between 4 and 21 November 2026.

### Build stages

1. **Core availability.** Est vs Actuals queries for project and leave hours per week; capacity, available and booked maths; weekly grid and Resources table.
2. **Holidays.** India holiday list, holiday timecards and Resource Planner holiday codes, combined as the largest of the three.
3. **Configurable codes.** Picker for codes counted as project hours; PTO and holiday switches.
4. **Detail and Day view.** Assignments panel; per-day hours from schedules and exceptions.
5. **Staffing search.** Skills file from the team skills sheet; match by rating and hours.
6. **Allocated vs actual.** Four comparison views, completed weeks only, week and day grids.
7. **Timecard compliance and violations.** Last week's status; PSA missing-timecard records with the leadership report's filters.
8. **Gmail drafts.** One draft per person needing follow-up, with copy fallback.
9. **Forecast.** Future estimates, held requests, revenue, probability weighting, practice donuts.
10. **Hardening.** Range caps, numeric date parameters, empty-list placeholders, role exclusions, default team, truncation flags.

### Tools and technologies

| Layer | Technology |
| --- | --- |
| Source system | Salesforce PSA (Certinia), `pse__` objects |
| Integration | Claude Salesforce MCP connector (`soqlQuery`); Gmail connector (`create_draft`) |
| Query language | SOQL with date functions and aggregates |
| Application | Claude Dashboard artifact (runtime contract 0.2.67) |
| Front end | HTML, CSS, JavaScript, d3 v7 |
| Development assistant | Claude (Anthropic) |
| Documentation | Claude Docs |

## 8. Testing

### Approach

- **Query validation:** run each SOQL query in Salesforce with sample numbers for each placeholder; check columns against the loader.
- **Reconciliation:** compare a sample of people and weeks with Resource Planner, the Est vs Actuals report, the utilisation KPI and leadership's violation report.
- **Health checks:** the dashboard's own checks report script errors, failed queries and figures that disagree with data.
- **Functional checks:** every filter, tab, toggle, grid, drill-down and button, at full width and beside a chat.
- **Write safety:** Gmail drafts checked in the Drafts folder; confirm nothing is sent.

### Test cases

| ID | Area | Test | Expected result |
| --- | --- | --- | --- |
| TC-01 | Filters | Choose 3 practices and 20 weeks | End date moves to the 16-week cap with a note |
| TC-02 | Availability | Person with 40 h project in a week | Cell red, 0 free |
| TC-03 | Availability | Person with 24 h project and 8 h PTO | 8 free hours, amber |
| TC-04 | Holidays | India-region person, holiday also in a timecard | 8 h counted once |
| TC-05 | Holidays | Untick Count holidays | Holiday hours drop to 0; available rises |
| TC-06 | Codes | Tick an internal code | Its hours move from non-project to project |
| TC-07 | Day view | Schedule exception on a date | That day uses the exception's hours |
| TC-08 | Staffing | Skill rated 2, minimum 3 | Person shows Missing skills |
| TC-09 | Staffing | Find resources | Dashboard dates change to the assignment |
| TC-10 | Actuals | Pick the current week | Only completed weeks are compared |
| TC-11 | Actuals | Billable approved + submitted view | Matches the utilisation KPI's billable hours |
| TC-12 | Compliance | Saved, unsubmitted timecard | Status ✕ Not submitted |
| TC-13 | Violations | DLT-excused week | Shown as Excused, not counted |
| TC-14 | Violations | Three violations in range | Row flagged |
| TC-15 | Gmail | Generate drafts with Gmail connected | One draft per listed person; nothing sent |
| TC-16 | Gmail | Generate drafts without Gmail | Clear stop message; ✉ copy still works |
| TC-17 | Forecast | Forecast + held | Held hours added, underlined orange; revenue at requested rate |
| TC-18 | Forecast | Practice donut | Billable + held + non-billable + bench = 100% of capacity |
| TC-19 | Security | Out-of-range year/day parameter | Query not sent |
| TC-20 | Limits | Query returning 2,000+ rows | Truncation flagged |

Record result, date and tester per case for each release.

## 9. Deployment and rollout

No build, server or pipeline: a change is live once saved to the artifact. Rollout is about access.

1. **Publish:** private Claude artifact owned by the tracker owner.
2. **Share** the link with practice leads and managers in the organisation.
3. **User setup:** each user connects Salesforce (required) and Gmail (optional) and allows them for the tracker on first open.
4. **Access:** Salesforce administrators confirm read access to Est vs Actuals, assignments, timecards, resource requests and missing-timecard records.
5. **Communicate:** share the Application User Guide.

**Change control.** Only the owner saves changes. Read the current version first; after a change, check the dashboard's health report and spot-check figures. Planned maintenance: extend the India holiday list before October 2027; refresh the skills file when the skills sheet changes.

## 10. Risks, limitations and future enhancements

| Risk / limitation | Impact | Mitigation |
| --- | --- | --- |
| Single owner | Fixes depend on one person | Developer guide; add a backup editor |
| 2,000-row cap per query | Wide ranges may truncate | Range caps; truncation flag |
| India holiday list hard-coded (to Oct 2027) | Later holidays missed | Yearly update |
| Skills file is a REX-only snapshot | Staffing search incomplete for other practices | Refresh; add other practices' sheets |
| Skills ratings are personal data visible to all viewers | Privacy | Share the tracker only with managers who need it |
| Practice names hard-coded in forecast queries | Renames break the practice donuts | Update on any rename |
| Gmail connector required for drafts | Some users cannot draft | Copy fallback |

### Future enhancements

- Read skills live from a sheet or Salesforce skill records instead of a snapshot.
- Holiday calendars from Salesforce for every region, not only India.
- Scheduled weekly compliance summary to practice leads.
- Export of the current view to CSV.
- Utilisation trend over past quarters.

## 11. Related documents

| Document | Purpose |
| --- | --- |
| [Application User Guide](01-application-user-guide.md) | How end users use the tracker |
| [Technical Design & Developer Guide](02-technical-design-developer-guide.md) | Architecture, data model, queries, rules, maintenance |
| [Source](../src/) | Sanitised page code and dataset definitions |
