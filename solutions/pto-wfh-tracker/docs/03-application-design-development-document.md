# PTO & WFH Tracker — Application Design & Development Document

*Version 1.0 · December 2026 · Owner: Kiran Sunkara*

**Contents:** [1. Executive summary](#1-executive-summary) · [2. Business problem and objectives](#2-business-problem-and-objectives) · [3. Stakeholders and users](#3-stakeholders-and-users) · [4. Requirements](#4-requirements) · [5. Use cases](#5-use-cases) · [6. Solution design](#6-solution-design) · [7. Development](#7-development) · [8. Testing](#8-testing) · [9. Deployment and rollout](#9-deployment-and-rollout) · [10. Risks, limitations and future enhancements](#10-risks-limitations-and-future-enhancements) · [11. Related documents](#11-related-documents)

## 1. Executive summary

The PTO & WFH Tracker gives practice leads one live view of leave and work-from-home across five delivery practices, built on Claude with no new infrastructure. It reads Salesforce PSA directly, so there are no exports, spreadsheets or manual reconciliations.

| | |
| --- | --- |
| **Problem** | PTO, planned leave and WFH were spread across timecards, Resource Planner and a custom request object, with no single view of approvals, quota use or late requests. |
| **Solution** | A read-only Claude Dashboard artifact running 10 live SOQL queries through a Salesforce connector, with each viewer's own access. |
| **Users** | Practice leads, delivery and resource managers for REX, MIND, MINT, SPARK and Managed Services. |
| **Key capabilities** | PTO and WFH summaries per resource, approval status and approver, 20-day WFH quota tracking, same-day request rates, Resource Planner vs timecard reconciliation, cross-team heat map. |
| **Platform** | Claude artifact (Dashboard type) + Salesforce PSA; no servers, database or deployment pipeline. |
| **Owner** | Kiran Sunkara |

## 2. Business problem and objectives

### The problem

Managers could not answer a simple question — who is off or working from home, and is it approved? — without checking three places in Salesforce PSA and reconciling them by hand.

- **Fragmented data.** Actual PTO lives on weekly timecards (Paid Time Off project), planned PTO lives in Resource Planner (assignments, schedules and schedule exceptions), and WFH lives in a custom `Request__c` object. Each has its own status and approval history.
- **No approval visibility.** Pending timecards and WFH requests, and who they were waiting on, were hard to see across a practice.
- **No quota tracking.** A 20-day WFH quota applies per resource for September–December 2026, but there was no running count per person.
- **Late requests went unnoticed.** Leave and WFH raised on the day itself (or after) disrupt staffing, but there was no measure of how often it happens.
- **Plan vs actual gaps.** PTO logged on timecards but never set up in Resource Planner, or planned but never logged, distorted capacity and utilisation reporting.
- **No cross-team view.** Comparing leave and WFH load across the five practices meant building reports one practice at a time.

### Objectives

| # | Objective | How the tracker meets it |
| --- | --- | --- |
| O1 | One view of PTO and WFH per practice and period | PTO and WFH tabs with per-resource summaries and request lists |
| O2 | Clear approval status and accountability | Status, submitted on, approved on, approved by, approver / assigned to on every request |
| O3 | Track WFH quota use | Quota column against 20 days for Sep–Dec 2026, red at the limit |
| O4 | Measure late (same-day) requests | Same-day days and % per resource, traffic-light coloured |
| O5 | Reconcile planned and logged PTO | In Resource Planner (Yes/Partly/No) and Planned, not in timecard |
| O6 | Compare load across teams | Heat map by team, month and week |
| O7 | Zero data handling overhead | Live queries, no exports, nothing stored outside Salesforce |

## 3. Stakeholders and users

| Role | Interest | How they use the tracker |
| --- | --- | --- |
| Owner / builder | Accurate, maintainable tool | Designs, changes and supports the tracker; sole editor |
| Practice leads (REX, MIND, MINT, SPARK, Managed Services) | Team availability and policy compliance | Weekly review of leave, WFH and quota per practice |
| Delivery and resource managers | Staffing and capacity | Who is off this week; planned vs logged PTO |
| Approvers | Clearing pending requests | Pending approval lists with assigned approver |
| HR / operations | WFH policy and leave discipline | Quota use and same-day rates |
| Salesforce administrators | Data access and security | Grant record access; no change to Salesforce needed |

## 4. Requirements

### Functional requirements

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-01 | Select one of five practices and a date range (months, a single week, or Today / This week / Last week). | Must |
| FR-02 | Keep separate filters for the PTO and WFH views. | Should |
| FR-03 | Show PTO per resource split into PTO, Sick Leave and Other leave, in days at 8 hours per day. | Must |
| FR-04 | List each PTO timecard with dates, days, hours, applied on, submitted on, status, approved on/by, approver and notes. | Must |
| FR-05 | Show PTO planned in Resource Planner but not logged on a timecard, and flag whether logged PTO is also planned (Yes / Partly / No). | Must |
| FR-06 | Show each Setup PTO for Allocations entry with set-up date, set-up by and a same-day flag. | Should |
| FR-07 | Show WFH per resource by status (Approved, Pending, Not submitted), excluding rejected, with request detail. | Must |
| FR-08 | Track each resource's WFH days against the 20-day Sep–Dec 2026 quota and highlight anyone at or over it. | Must |
| FR-09 | Calculate same-day % for PTO and WFH with green / amber / red thresholds (<5%, 5–15%, >15%). | Should |
| FR-10 | Show a PTO trend by week (or month for ranges over 26 weeks) by status, with the peak marked. | Should |
| FR-11 | Compare WFH and PTO days across all five teams by year, month and week (heat map). | Should |
| FR-12 | Filter by status, name search and a pick list of resources; default to a named set of seven people. | Must |
| FR-13 | Drill from a summary row into one person's requests. | Must |
| FR-14 | Sort request tables by any column. | Could |
| FR-15 | Explain every metric in place (info tooltips). | Should |

### Non-functional requirements

| ID | Requirement | How it is met |
| --- | --- | --- |
| NFR-01 | Data is live, not a copy. | Queries run on page open and on filter change |
| NFR-02 | Respect Salesforce security. | Each viewer's own connector login; sharing rules and field security apply |
| NFR-03 | Read-only; no changes to Salesforce. | SELECT-only queries; no write tools used |
| NFR-04 | No Salesforce data stored outside Salesforce. | Nothing written to the artifact store or browser storage except filter values |
| NFR-05 | Safe query inputs. | Parameter rules: practice enum, strict date patterns |
| NFR-06 | Traceable numbers. | Every figure marked to its dataset; logic visible in the Sources panel |
| NFR-07 | Usable on laptop and narrow screens, light and dark. | Responsive layout; tables scroll inside their cards |
| NFR-08 | No infrastructure to run or pay for. | Hosted as a Claude artifact |
| NFR-09 | Consistent time basis. | Applied-on and same-day checks in India time (UTC+5:30) |

## 5. Use cases

| ID | Actor | Goal | Main flow | Outcome |
| --- | --- | --- | --- | --- |
| UC-01 | Delivery manager | Know who is off this week | PTO tab → This week → All statuses | Summary of PTO days per person, incl. planned leave |
| UC-02 | Practice lead | Chase pending PTO approvals | PTO tab → Status: Pending approval | Timecards awaiting approval with approver named |
| UC-03 | Practice lead | Find PTO not logged on timecards | PTO tab → Status: Planned, not in timecard | Resource-weeks to follow up |
| UC-04 | Resource manager | Check PTO set up in Resource Planner | PTO tab → sort by In Resource Planner, or open a person | Timecards marked No / Partly |
| UC-05 | HR / practice lead | Monitor late leave setup | PTO tab → sort by Same-day % | Resources with amber / red rates |
| UC-06 | Practice lead | Track WFH quota | WFH tab → Sep–Dec 2026 → Total WFH days | Resources at or near 20 days highlighted |
| UC-07 | Delivery manager | See who is WFH today | WFH tab → Today → Approved | Today's approved WFH list |
| UC-08 | Approver | Clear pending WFH | WFH tab → Pending approval → open person | Requests with Assigned to |
| UC-09 | Leadership | Compare teams | Heat map → year / month / week | Relative WFH and PTO load per team |
| UC-10 | Any user | Understand a number | Point at an i icon, or open Sources | Definition and underlying query |

## 6. Solution design

### Options considered

| Option | Pros | Cons | Decision |
| --- | --- | --- | --- |
| Salesforce reports and dashboards | Native, no new tool | Cannot easily join timecards, Resource Planner schedules, exceptions and approval history; same-day and quota logic hard to express | Not chosen |
| Custom Lightning Web Component / app in Salesforce | Fully native, reusable | Needs development, deployment and admin change cycles in the org | Not chosen for this phase |
| Spreadsheet from periodic exports | Familiar | Manual, stale, data copied outside Salesforce | Not chosen |
| BI tool (e.g. Tableau) | Strong visuals | Licences, data pipeline and refresh to manage | Not chosen |
| **Claude Dashboard artifact over live SOQL** | Live data, no infrastructure, fast to change, each user's own access, logic visible to readers | Query limit of 2,000 rows; needs the Salesforce connector per user | **Chosen** |

### Chosen approach

A Claude Dashboard artifact holds 10 read-only SOQL queries (datasets), small loaders that flatten Salesforce answers, calcs that apply the business rules, and one HTML page that draws everything. Queries run in each viewer's browser through their own Salesforce connection. Full architecture and data model: see the [Technical Design & Developer Guide](02-technical-design-developer-guide.md).

### Key design decisions

| Decision | Rationale |
| --- | --- |
| Read-only, live queries | Single source of truth; no data copies or sync jobs |
| Each viewer's own Salesforce access | Salesforce security stays the control point; no shared credentials |
| Separate filters for PTO and WFH | Users compare different periods or practices without losing context |
| Business rules in calcs, not in hidden scripts | Readers can inspect exactly how each number is worked out |
| 8 hours = 1 day | Matches the standard PTO schedule |
| India time for applied-on and same-day | Matches where the teams work; avoids UTC date shifts |
| Same-day measured from Resource Planner setup, not timecards | Timecards are filled at week end, so their dates do not show when leave was requested |
| Latest approval instance only | Reflects the current state after recalls and resubmissions |
| Default to the WFH quota period (Sep–Dec 2026) and seven named people | The most common review on opening |
| Heat map counts approved and submitted PTO only | Shows committed leave, not drafts |

## 7. Development

The tracker was built iteratively in conversation with Claude: each change was described in plain language, Claude wrote or adjusted the queries and page code, and the result was checked against Salesforce before the next change. The stored page has gone through 47 saved versions; the latest dataset changes are dated 11 and 20 November 2026.

### Build stages

1. **Data discovery.** Identify where PTO, planned PTO and WFH live in Salesforce PSA, and confirm field names, picklist values and relationships (section 3 of the Technical Design & Developer Guide).
2. **PTO actuals.** Queries on timecard headers and splits; per-resource summary and request list; status mapping and approval history.
3. **Planned PTO.** Resource Planner assignments, schedules and schedule exceptions; Planned, not in timecard rows; In Resource Planner reconciliation; Setup PTO list.
4. **WFH.** Request__c queries, approval history, status sections and the 20-day quota.
5. **Behaviour metrics.** Same-day rates for PTO (from Resource Planner setup) and WFH, with traffic-light thresholds and rings.
6. **Usability.** Separate PTO / WFH filters, quick ranges, week picker, resource multi-select with defaults, drill-down, sorting, tooltips.
7. **Cross-team view.** Heat map with aggregate queries across all five practices.
8. **Hardening.** Active resources only, Archive/Delete excluded, parameter rules on every query, truncation flags, India-time dates, responsive layout.

### Tools and technologies

| Layer | Technology |
| --- | --- |
| Source system | Salesforce PSA (pse__ objects) and custom Request__c |
| Integration | Claude Salesforce MCP connector, soqlQuery tool |
| Query language | SOQL |
| Application | Claude Dashboard artifact (runtime contract 0.2.67) |
| Front end | HTML, CSS, JavaScript, d3 v7 |
| Development assistant | Claude (Anthropic) |
| Documentation | Claude Docs |

## 8. Testing

### Approach

- **Query validation:** run each SOQL query in Salesforce with sample practice and dates; confirm columns and row counts match what the loader expects.
- **Reconciliation:** compare tracker figures for a sample of resources and weeks with Salesforce records and standard reports.
- **Health checks:** after each change, the dashboard's own checks report script errors, failed queries and figures that disagree with their data.
- **Functional and UI checks:** every filter, tab, sort and drill-down, at full width and on a narrow screen, in light and dark mode.
- **Access checks:** open the tracker as a user without access to some records and confirm they see only what Salesforce allows.

### Test cases

| ID | Area | Test | Expected result |
| --- | --- | --- | --- |
| TC-01 | Filters | Change practice on the PTO tab | PTO data reloads for that practice; WFH tab unchanged |
| TC-02 | Filters | Pick From later than To | Months are swapped; range still valid |
| TC-03 | Filters | Quick range This week | Sunday–Saturday of the current week; button highlighted |
| TC-04 | PTO | Timecard of 40 hours PTO | Shows 5 days, 40 hours |
| TC-05 | PTO | Timecard with Sick Leave milestone | Counted in Sick leave column, not PTO |
| TC-06 | PTO | Saved (not submitted) timecard | Status Not submitted; excluded from trend chart |
| TC-07 | PTO | PTO in Resource Planner with no timecard | Row with status Planned, not in timecard |
| TC-08 | PTO | Timecard fully matched by a schedule | In Resource Planner = Yes; partly matched = Partly |
| TC-09 | PTO | Setup PTO created on the leave day (IST) | Marked Same day; counted in same-day % |
| TC-10 | WFH | Rejected request | Shown under Rejected; excluded from totals and quota |
| TC-11 | WFH | Request with status Archive/Delete | Not shown anywhere |
| TC-12 | WFH | Resource with 20 WFH days Sep–Dec 2026 | Summary row highlighted red |
| TC-13 | WFH | Request created after its start date | Same-day days counted (weekdays only) |
| TC-14 | Approvals | Recalled and resubmitted record | Approved on/by from the latest approval |
| TC-15 | Heat map | Pick month and week | Totals match the sum of days in that week of the month per team |
| TC-16 | Security | Invalid practice value in the saved filter parameters | Query not sent |
| TC-17 | Limits | Range returning 2,000+ rows | Data flagged as truncated |
| TC-18 | Access | Viewer without the connector | Connect prompt; no data shown |

Record the result, date and tester for each case in this table's copy for each release.

## 9. Deployment and rollout

There is no build, server or release pipeline: the tracker is live as soon as a change is saved to the artifact. Deployment is about giving people access.

1. **Publish:** the tracker is a private Claude artifact owned by the tracker owner.
2. **Share:** share the artifact link with users in the organisation.
3. **User setup:** each user connects the Salesforce connector with their own login and allows it for the tracker on first open.
4. **Access:** Salesforce administrators confirm users can read the PSA objects and `Request__c` records they need.
5. **Communicate:** send users the Application User Guide.

**Change control.** Only the owner can save changes. Before a change, read the current version; after it, check the dashboard's health report and spot-check figures (section 8). Tell users when headline numbers or definitions change. Planned change: update the WFH quota once the 2027 policy is announced in January 2027.

## 10. Risks, limitations and future enhancements

### Risks and limitations

| Risk / limitation | Impact | Mitigation |
| --- | --- | --- |
| Single owner, no other editors | Changes and fixes depend on one person | Technical Design & Developer Guide documents every component; add a backup editor |
| 2,000-row limit per query | Large ranges can be cut short | Truncation flag; narrow the dates |
| Hard-coded 2026 WFH quota | Wrong after the 2027 policy starts | Update in January 2027 |
| Practice names must match Salesforce exactly | A rename returns no data | Update filters and rules on any rename |
| Users need Salesforce access and the connector | Some users see no data | Onboarding steps in the User Guide |
| Fixed 8-hour day and India time | Part-day schedules and other time zones approximated | Constants can be changed (developer guide, section 7) |

### Future enhancements

- 2027 WFH quota once announced, ideally read from a setting rather than hard-coded.
- Multi-practice selection on the PTO and WFH tabs.
- Export of the current view to CSV for offline review.
- Upcoming-leave view (next 2–4 weeks) for staffing.
- Alerts when a resource reaches the WFH quota or a pending request ages past a threshold.

## 11. Related documents

| Document | Purpose |
| --- | --- |
| [Application User Guide](01-application-user-guide.md) | How end users use the tracker |
| [Technical Design & Developer Guide](02-technical-design-developer-guide.md) | Architecture, Salesforce data model, queries, business rules, maintenance |
| [Source](../src/) | Sanitised page code and SOQL dataset definitions |
