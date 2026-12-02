# Resource Availability — Technical Design & Developer Guide
<!-- {% raw %} -->

*Version 1.0 · December 2026 · Owner: Kiran Sunkara*

**Contents:** [1. Overview](#1-overview) · [2. Architecture](#2-architecture) · [3. Data model](#3-salesforce-psa-data-model) · [4. Datasets](#4-datasets) · [5. Transformation layer](#5-transformation-layer-loaders-calcs-and-business-rules) · [6. Page and front end](#6-page-and-front-end) · [7. Maintaining](#7-maintaining-and-modifying) · [8. Limits and security](#8-limits-security-and-known-issues)

## 1. Overview

Resource Availability is a Claude **Dashboard-type artifact** that reads Salesforce PSA live through a **Salesforce MCP connector** with 30 read-only SOQL queries, plus one attached skills file. Its only write is optional: on a button press it saves Gmail drafts through the **Gmail** connector.

| Item | Value |
| --- | --- |
| Artifact type | Claude Dashboard (runtime contract 0.2.67) |
| Source system | Salesforce PSA (`pse__` namespace): Est vs Actuals, assignments, schedules, timecards, resource requests, missing timecards, contacts |
| Connectors | Salesforce (`soqlQuery`, read only); Gmail (`create_draft`, optional, on button press) |
| Data access | Each viewer's own logins; no shared connector |
| Refresh | Queries run on page open and when a filter changes |
| Front end | One HTML file (`files/index.html`, about 3,400 lines) using d3 v7 and the `dash` API |
| Tabs | Team availability · Staff an assignment · Allocated vs actual · Forecasted Hours |
| Practices | REX, MIND, MINT, SPARK, Managed Services |
| Default view | Team availability, next 8 weeks, REX |

| Document | Holds | In this repo |
| --- | --- | --- |
| `dash/meta` | Title | [`src/dash-config.json`](../src/dash-config.json) |
| `dash/params` | Saved filter values: practices, dates per tab, roles, counted codes, PTO/holiday switches, unticked people, skill search | [`src/dash-config.json`](../src/dash-config.json) |
| `datasets/<id>` × 31 | 30 SOQL queries and 1 file (`skills`) | [`src/datasets/`](../src/datasets/) |
| `files/index.html` | Page: HTML, CSS, 30 loaders, 16 calcs, draw functions, Gmail drafting | [`src/index.html`](../src/index.html) |

## 2. Architecture

```mermaid
flowchart TD
    SF[("Salesforce PSA<br/>Est vs Actuals, assignments, schedules, timecards,<br/>resource requests, missing timecards, contacts")]
    CN["<b>Salesforce MCP connector</b><br/>soqlQuery tool, run with each viewer's own login"]
    DS["<b>Datasets (30 live SOQL queries + 1 file)</b><br/>Read-only queries, at most 2,000 rows each<br/>Skills sheet snapshot attached as a file"]
    LD["<b>Loaders (30)</b><br/>Flatten each Salesforce answer into rows"]
    CA["<b>Calcs (16 business rules)</b><br/>weekly, summary, team_weekly, daily, act_w, fc_rows …<br/>40-hour week, holidays counted once, held requests"]
    PG["<b>Page (files/index.html)</b><br/>Team availability · Staff an assignment<br/>Allocated vs actual · Forecasted Hours"]
    PR["<b>dash/params</b><br/>Saved filters: practices, weeks,<br/>roles, codes, people"]
    GM["<b>Gmail (optional)</b><br/>create_draft only, never sends"]
    SF --> CN --> DS --> LD --> CA --> PG
    PG -- filter change --> PR
    PR -- re-runs --> DS
    PG -. on click .-> GM
    style CN fill:#e7f0fb,stroke:#1f6feb,stroke-width:2px
    style GM stroke-dasharray: 4 3
```

On page open and on every filter change, the open tab's queries run through the viewer's Salesforce connection; loaders flatten the answers, calcs apply the rules and draw functions render them. Filter changes are saved to `dash/params` and re-run only the queries whose placeholders changed. Gmail is the only outward path, used solely when someone presses Generate drafts.

## 3. Salesforce PSA data model

Every hour in the tracker ties back to a resource (Contact). Arrows point to the record each one looks up.

```mermaid
flowchart BT
    PRAC["<b>Practice</b><br/>pse__Practice__c"]
    REG["<b>Region</b><br/>pse__Region__c<br/>India region gets the India holiday list"]
    RR["<b>Resource Request</b><br/>pse__Resource_Request__c<br/>Held, not yet assigned; bill rate, probability"]
    MT["<b>Missing Timecard</b><br/>pse__Missing_Timecard__c<br/>Week, entered date, hours late, DLT decision"]
    RES["<b>Resource</b><br/>Contact<br/>Role, practice, region, email, utilization target"]
    ASG["<b>Assignment</b><br/>pse__Assignment__c<br/>Billable, bill rate, status, role, schedule"]
    TC["<b>Timecard Split</b><br/>pse__Timecard__c<br/>Hours per day, status, billable flag"]
    EVA["<b>Est vs Actuals</b><br/>pse__Est_Vs_Actuals__c<br/>Weekly estimated hours + actuals"]
    SCH["<b>Schedule</b><br/>pse__Schedule__c<br/>Weekday hours"]
    PROJ["<b>Project</b><br/>pse__Proj__c<br/>Type, name, dates, project manager"]
    EXC["<b>Schedule Exception</b><br/>pse__Schedule_Exception__c<br/>Dated weekday hours"]
    RES --> PRAC
    RES --> REG
    RR --> RES
    MT --> RES
    ASG --> RES
    ASG --> PROJ
    ASG --> SCH
    EXC --> SCH
    EVA --> RES
    EVA --> ASG
    EVA --> PROJ
    TC --> RES
    TC --> PROJ
    style RES fill:#e7f0fb,stroke:#1f6feb,stroke-width:2px
```

Most numbers come from Est vs Actuals, the weekly estimate rows behind Resource Planner. Timecards give actuals and leave, assignments and their schedules give day-level hours and bill rates, resource requests give held work, and missing-timecard records give violations.

### Fields used, by object

| Object (API name) | Fields read | Used for |
| --- | --- | --- |
| Est vs Actuals (`pse__Est_Vs_Actuals__c`) | `pse__Resource__c`, `pse__Project__c`, `pse__Assignment__c`, `pse__Time_Period_Type__c` (= Week), `pse__Start_Date__c`, `pse__End_Date__c`, `pse__Estimated_Hours__c`, `pse__Actual_Hours__c`, `pse__Assignment__r.pse__Is_Billable__c`, `pse__Assignment__r.pse__Bill_Rate__c`, assignment and project dates | Allocated (estimated) and PSA actual hours per week; forecast; roster; week list |
| Assignment (`pse__Assignment__c`) | `Id`, `Name`, `pse__Resource__c`, `pse__Project__c`, `pse__Start_Date__c`, `pse__End_Date__c`, `pse__Bill_Rate__c`, `pse__Is_Billable__c`, `pse__Role__c`, `pse__Status__c`, `pse__Scheduled_Hours__c`, `CurrencyIsoCode`, `pse__Schedule__c` | Assignment details, Day view schedules |
| Schedule (`pse__Schedule__c`) | `pse__Start_Date__c`, `pse__End_Date__c`, `pse__Sunday_Hours__c` … `pse__Saturday_Hours__c` | Hours per weekday |
| Schedule Exception (`pse__Schedule_Exception__c`) | `pse__Schedule__c`, `pse__Date__c`, `pse__End_Date__c`, weekday hours | Overrides for date ranges |
| Timecard Split (`pse__Timecard__c`) | `pse__Resource__c`, `pse__Project__c`, `pse__Start_Date__c`, `pse__Total_Hours__c`, `pse__Status__c`, `pse__Billable__c` | Actuals, leave and holidays, last week's compliance |
| Project (`pse__Proj__c`) | `Id`, `Name` (holiday codes matched by `%Holiday%`), `pse__Project_Type__c`, `pse__Start_Date__c`, `pse__End_Date__c`, `pse__Project_Manager__r.Name` / `.Email` | Code classification (client, internal, PTO, holiday), assignment details |
| Resource (`Contact`) | `Id`, `Name`, `FirstName`, `Email`, `pse__Is_Resource__c`, `pse__Is_Resource_Active__c`, `pse__Resource_Role__c`, `pse__Start_Date__c`, `pse__Practice__r.Name`, `pse__Region__r.Name`, `pse__Utilization_Target__c`, `ContactType__c` | Filters, capacity, emails, violation filters |
| Resource Request (`pse__Resource_Request__c`) | `Id`, `Name`, `pse__Resource__c`, `pse__Resource_Held__c`, `pse__Assignment__c` (= null), `OpportunityName__c`, `Billable__c`, `pse__Requested_Bill_Rate__c`, `pse__Opportunity_Probability__c`, `pse__Start_Date__c`, `pse__End_Date__c`, `pse__SOW_Hours__c` | Held hours and revenue in the forecast |
| Missing Timecard (`pse__Missing_Timecard__c`) | `pse__Resource__c`, `Manager__c`, `pse__Start_Date__c`, `CreatedDate`, `pse__Date_Timecard_Entered__c`, `Timecard_Still_Missing__c`, `Hrs_Late__c`, `DLTApprovalStatus__c`, `DLTApprovalReason__c` | Timecard violations |
| Practice / Region (`pse__Practice__c`, `pse__Region__c`) | `Name` | Practice filter; India holidays for Region India |

**Picklist and naming values the logic depends on:** project types Customer Project, Staffing, Third-Party Staffing (client) and Paid Time Off; holiday projects contain "Holiday" in the name; timecard statuses Approved, Submitted, Saved, Rejected; resource roles ESM and Other excluded; Practice Lead, Principal Architect and Principal Consultant excluded from violations; contact type containing "Contract" excluded from violations.

## 4. Datasets

Each dataset is one `soqlQuery` call stored at `datasets/<id>`, capped at `LIMIT 2000`, except `skills`, which is an attached file. Every resource query applies the same base filter: active resource, role not `ESM` or `Other`, practice in `{{practices}}`, and not in `{{excluded}}` (people unticked in the picker). Full definitions: [`src/datasets/`](../src/datasets/).

**Date filtering.** Dates are passed as numbers, not strings: `CALENDAR_YEAR(date) = {{x_year}} AND DAY_IN_YEAR(date) >= {{x_day}}`. Numeric parameters with `minimum`/`maximum` rules (year 2000–2100, day 1–366) are strict to validate, so no free text can reach SOQL. Each tab has its own prefix: none for Team availability, `a_` for Allocated vs actual, `fc_` for Forecasted Hours, `mt_` for Timecard violations, `hol_to_` for the holiday window.

**Codes counted as project hours.** Project-hour queries share one clause: not Paid Time Off, project name not like `%Holiday%`, and project type in `{{project_types}}` (default Customer Project, Staffing, Third-Party Staffing) or project Id in `{{project_ids}}` (extra internal codes ticked).

### Team availability

| Dataset | Object | Returns |
| --- | --- | --- |
| `weeks` | `pse__Est_Vs_Actuals__c` | Distinct week starts in range |
| `roster` | `pse__Est_Vs_Actuals__c` | Everyone with scheduled weeks (incl. unticked), name, role, practice, region |
| `detail` | `pse__Est_Vs_Actuals__c` | Hours per person and code over the weeks, with assignment and project dates |
| `weekly_proj` | `pse__Est_Vs_Actuals__c` | Project hours per person per week (counted codes) |
| `weekly_leave` | `pse__Est_Vs_Actuals__c` | PTO and holiday-code hours per person per week |
| `holiday_tc` | `pse__Timecard__c` | Holiday timecard hours per person per day |
| `assignments` | `pse__Assignment__c` | Assignments overlapping the weeks: project, PM, dates, bill rate, billable, status, role, scheduled hours |
| `asg_hours` | `pse__Est_Vs_Actuals__c` | Allocated and actual hours per assignment in the weeks |
| `person_weeks` | `pse__Est_Vs_Actuals__c` | Hours per code and week for expanded people |
| `day_asg` | `pse__Assignment__c` + `pse__Schedule__c` | Weekday schedule hours for the Day view |
| `day_exc` | `pse__Schedule_Exception__c` | Schedule exceptions for the Day view |
| `counted_projects` | `pse__Proj__c` | Project Ids that count as project hours |
| `pto_switch` | `pse__Proj__c` | One row while Count PTO is on |
| `hol_switch` | `pse__Est_Vs_Actuals__c` | One row while Count holidays is on |

### Staff an assignment

| Dataset | Source | Returns |
| --- | --- | --- |
| `skills` | Attached file (not published) | Self-ratings (0–4) on Salesforce skills for the team |

### Allocated vs actual

| Dataset | Object | Returns |
| --- | --- | --- |
| `act_w_all` | `pse__Est_Vs_Actuals__c` | Estimated and actual hours per person, project and completed week, with billable flag |
| `act_w_bill` | `pse__Est_Vs_Actuals__c` | Allocated hours on billable assignments per completed week |
| `act_tc` | `pse__Timecard__c` | Approved and submitted hours per person, project, day, billable flag and status |
| `act_day_asg`, `act_day_exc` | `pse__Assignment__c`, `pse__Schedule_Exception__c` | Schedules for the Day view of completed weeks |
| `act_leave` | `pse__Timecard__c` | PTO and holiday timecard hours per day |
| `act_people` | `Contact` | Name, first name, email, role, start date, practice (for emails and My team) |
| `tc_lastwk`, `tc_lastwk_det` | `pse__Timecard__c` | Last week's hours by status, and by project, status and day (`LAST_WEEK`) |
| `alloc_lastwk` | `pse__Est_Vs_Actuals__c` | Last week's allocated project hours |
| `tc_miss` | `pse__Missing_Timecard__c` | PSA missing-timecard records with manager, dates, hours late and DLT decision, using the leadership report's filters |

### Forecasted Hours

| Dataset | Object | Returns |
| --- | --- | --- |
| `fc_w` | `pse__Est_Vs_Actuals__c` | Estimated hours per person, project, assignment and future week, with billable flag and bill rate |
| `fc_prac` | `pse__Est_Vs_Actuals__c` | Forecast hours per assignment for all five practices (donuts) |
| `fc_people` | `Contact` | Active resources in all five practices (capacity) |
| `fc_leave` | `pse__Est_Vs_Actuals__c` | Planned PTO and holiday hours per person and week |
| `fc_held` | `pse__Resource_Request__c` | Held requests not yet assigned: hours, requested bill rate, billable, opportunity and probability |

**Example (`weekly_proj`):**

```sql
SELECT pse__Resource__c rid, pse__Start_Date__c wk, SUM(pse__Estimated_Hours__c) hrs
FROM pse__Est_Vs_Actuals__c
WHERE pse__Time_Period_Type__c = 'Week'
  AND pse__Resource__r.pse__Is_Resource_Active__c = true
  AND pse__Resource__r.pse__Resource_Role__c NOT IN ('ESM', 'Other')
  AND pse__Resource__r.pse__Practice__r.Name IN {{practices}}
  AND (CALENDAR_YEAR(pse__Start_Date__c) > {{from_year}}
       OR (CALENDAR_YEAR(pse__Start_Date__c) = {{from_year}} AND DAY_IN_YEAR(pse__Start_Date__c) >= {{from_day}}))
  AND (CALENDAR_YEAR(pse__Start_Date__c) < {{to_year}}
       OR (CALENDAR_YEAR(pse__Start_Date__c) = {{to_year}} AND DAY_IN_YEAR(pse__Start_Date__c) <= {{to_day}}))
  AND pse__Project__r.pse__Project_Type__c != 'Paid Time Off'
  AND (NOT pse__Project__r.Name LIKE '%Holiday%')
  AND (pse__Project__r.pse__Project_Type__c IN {{project_types}} OR pse__Project__c IN {{project_ids}})
  AND pse__Resource__c NOT IN {{excluded}}
GROUP BY pse__Resource__c, pse__Start_Date__c
HAVING SUM(pse__Estimated_Hours__c) > 0
ORDER BY pse__Resource__c, pse__Start_Date__c
LIMIT 2000
```

## 5. Transformation layer: loaders, calcs and business rules

**Loaders** (30, one per SOQL dataset) parse Salesforce's `{totalSize, done, records}` answer, raise any Salesforce error, flatten relationship fields, convert hours to numbers, and flag truncation at 2,000 rows. **Calcs** (16) hold every business rule; their code is visible to readers in the Sources panel.

### Calcs (`dash.calc`)

| Calc | Inputs | Produces |
| --- | --- | --- |
| `roster_size` | roster | Active resources in the chosen practices, before anyone is unticked |
| `range` | weeks | Number of weeks, first and last week start |
| `india_holidays` | weeks, hol_switch | India holiday list (8 h each) with whether each falls in the chosen weeks |
| `weekly` | detail, weekly_proj, weekly_leave, weeks, holiday_tc, india_holidays | Available hours per person per week: 40 − project − PTO − holiday |
| `summary` | detail, weekly | Per person: capacity, PTO, holiday, available, project, non-project, booked, net available, booked % |
| `totals` | summary | Team totals, overall and by role |
| `team_weekly` | weekly, summary | Per week: project, PTO, holiday, free and over-booked hours, capacity |
| `daily_codes` | day_asg, day_exc, weeks | Hours per assignment per day from its schedule, overridden by exceptions |
| `daily` | daily_codes, counted_projects, pto_switch, hol_switch, holiday_tc, india_holidays, detail, weeks | Available hours per person per day (8 on weekdays, 0 at weekends) |
| `act_w` | act_w_all, act_w_bill, act_tc, counted_projects | Allocated vs actual per person, project and completed week, for all four views |
| `act_d` | act_day_asg, act_day_exc, act_tc, counted_projects, act_w | Allocated vs actual per day |
| `act_leave_days` | act_leave, india_holidays, detail | PTO and holiday hours per person and day |
| `act_totals` | act_w | Allocated and actual totals, overall and by role |
| `fc_rows` | fc_w | Forecast hours per person, project and week with billable flag and revenue |
| `fc_held_w` | fc_held | Held request hours spread evenly over working days, per week, with revenue |
| `fc_leave_w` | fc_leave, fc_people, india_holidays | Planned PTO and holidays per person and future week |

### Business rules

| Rule | Detail |
| --- | --- |
| Week | Sunday to Saturday, as in Resource Planner. Dates snap to whole weeks. |
| Capacity | 40 hours × weeks per person (`HOURS_PER_WEEK`); Day view 8 hours per weekday, 0 at weekends. |
| Available | Capacity − (PTO + holiday). Net available = available − (project + non-project). Below 0 = over-booked. |
| Booked % | (Project + non-project) ÷ available; over 100% in red. |
| Project vs non-project | Project = counted codes (client project types by default, plus ticked Ids). Non-project = every other code except PTO and holidays. |
| Holidays, counted once | The largest of: holiday timecards (approved or submitted), holiday code in Resource Planner, and for Region India the India holiday list at 8 hours. |
| PTO / holiday switches | `pto_switch` and `hol_switch` return one row while counted, none when unticked; calcs read them so leave drops out cleanly. |
| Availability grid colours | Red fully booked or over · amber partly free · green fully free. |
| Allocated vs actual | Completed weeks only (`pse__End_Date__c < TODAY`), up to 13. Four views: all projects approved (PSA actual), all projects approved + submitted, billable approved + submitted (utilisation KPI basis), billable approved. |
| Timecard compliance | Last full week vs 40 h. Status precedence: no timecard → not submitted → rejected → awaiting approval → under 40 h → complete. |
| Timecard violations | `pse__Missing_Timecard__c` records; excused (DLT approved) not counted; still missing vs submitted late; 3+ flagged. Report filters: utilisation target > 0, not contractors, not Practice Lead / Principal Architect / Principal Consultant. Up to 52 weeks. |
| Forecast | Future weeks only, starting next week; up to 26 weeks for one practice, 13 for more. Revenue = billable hours × assignment bill rate. |
| Held requests | Held and not yet assigned; hours spread evenly over working days; revenue at requested bill rate; probability-weighted uses the opportunity probability. |
| Forecast capacity | Active resources × 40 × weeks − planned PTO − holidays. Bench = capacity with nothing forecast. |
| Forecast grid colours | Red nothing forecast · amber partly · green ≥ 40 h. |
| Skills match | Rating ≥ chosen minimum on every skill (or any, by choice); verdict Available, Partly available, No time free or Missing skills against hours needed. |
| Range limits | Availability: 16 weeks (26 for one practice). |

## 6. Page and front end

`files/index.html` is one file: a `<style>` block (classes prefixed `ra-`), the HTML skeleton and scripts. It opens with `<meta name="dash-one-writer">`, so every element that shows data is filled only by a named `dash.draw` function. `PAGE_DRAWS` lists which draws belong to each tab, so switching tabs redraws only that tab.

### Layout

| Region | Ids / selectors |
| --- | --- |
| Header and filters | `#filters`: practice buttons, From/To, quick range, roles picker, Show, Reset |
| Tabs | `data-tab`: `availability`, `find`, `actuals`, `forecast` |
| Team availability | `#totals`, `#weeks` (chart + By resource grid), `#people` (Resources table, codes picker), `#breakdown` (assignments), India holidays list |
| Staff an assignment | `#find`: dates, hours, rating, match, skill search, results |
| Allocated vs actual | `#act-all` (grid), `#tc-compliance`, `#tc-missed` |
| Forecasted Hours | `#fc-donuts-card`, `#forecast` |

### Filter parameters (`dash/params`)

| Parameter | Meaning |
| --- | --- |
| `practices` | Chosen practices (list) |
| `from_date`, `to_date`, `from_year`/`from_day`, `to_year`/`to_day` | Team availability weeks, as ISO dates and as numeric year + day-of-year for SOQL |
| `a_from…`, `a_to…`, `a_view`, `agrain`, `a_excl`, `a_mail` | Allocated vs actual weeks, view, Week/Day, unticked people, email panel |
| `fc_from…`, `fc_to…`, `fc_held`, `fc_excl` | Forecast weeks, include held, unticked people |
| `mt_from…`, `mt_to…` | Timecard violation weeks |
| `hol_to_year`, `hol_to_day` | End of the holiday window |
| `project_types`, `project_ids` | Codes counted as project hours |
| `pto_types`, `hol_period`, `hol_status` | PTO and holiday switches |
| `role`, `roles`, `show` | Role filter and Show filter |
| `excluded`, `expanded`, `person`, `pm_aid` | Unticked people, expanded rows, selected person, opened assignment |
| `team_done` | Practices whose default team has already been applied |
| `f_start`, `f_end`, `f_hours`, `f_unit`, `f_min`, `f_mode`, `f_skills`, `f_run` | Staff an assignment inputs |

### Constants set in code

| Constant | Value | Purpose |
| --- | --- | --- |
| `HOURS_PER_WEEK` / `HOURS_PER_DAY` | 40 / 8 | Capacity |
| `MAX_WEEKS` / `MAX_WEEKS_ONE_PRACTICE` | 16 / 26 | Range limits |
| `MT_MAX_WEEKS` | 52 | Violation range limit |
| `PRACTICES` | The five practice names | Practice buttons and all-practice queries |
| `CLIENT_TYPES` | Customer Project, Staffing, Third-Party Staffing | Default counted codes |
| `NO_ID`, `NO_TYPE`, `NO_PERSON` | Dummy Ids / value | Keep every `IN (...)` list non-empty, since SOQL rejects an empty list |
| `HOLIDAYS` | 15 India holidays, Nov 2026 – Oct 2027 | India holiday list |
| `MY_TEAM` | Contact Ids per practice (placeholders in this copy) | Default team (My team button) |
| `A_CONTRACTORS` | Contact Ids (placeholders in this copy) | Left out of Allocated vs actual by default |
| `setDefaults` | `nextWeeks(8)` | Opening range |

### Gmail drafting

`makeDrafter` powers both Generate drafts buttons. On click it gets `claude.use('mcp')`, then for each person calls `mcp.callTool('Gmail', 'create_draft', { to, subject, body })`, one at a time, and lists each saved draft with a link. Known connector errors (not connected, declined, needs reauth, blocked by policy and so on) stop the run with a plain message (`GEN_STOP`); other failures are listed per person. Nothing is ever sent. The ✉ button is a no-connector fallback that shows To, Subject and Message with Copy buttons.

### Rendering flow

1. A filter change calls `dash.setParams`; datasets whose `{{params}}` changed re-run.
2. Loaders reshape answers; dependent calcs recompute.
3. The open tab's draws (`PAGE_DRAWS`) redraw; every value carries `data-source` / `data-field` marks so each number traces to its dataset.

## 7. Maintaining and modifying

The easiest path is to ask Claude in a chat with the tracker link and describe the change. Only editors can save changes. Golden rules: edit the database documents (`write_db`), never publish `index.html` as a file; keep queries `SELECT` only; read the current `index.html` before changing it; after any change, check `data/users/me/check` and `runs`.

| Change | What to edit |
| --- | --- |
| Extend the India holiday list (list ends Oct 2027) | Add `{ date, name }` entries to `HOLIDAYS` in the `india_holidays` calc. |
| Add a practice | Add it to `PRACTICES`, the practice buttons, and the hard-coded `IN (...)` lists in `fc_held`, `fc_leave`, `fc_people` and `fc_prac`. |
| Change default counted codes | `CLIENT_TYPES` and the default `project_ids`; the **Client projects only** button resets to these. |
| Change My team or contractors | Edit `MY_TEAM` (practice → Contact Ids) and `A_CONTRACTORS`. Clear `team_done` in `dash/params` to re-apply a team default. |
| Refresh the skills list | Upload the new export of the skills sheet as the `skills` file and update its `updated` stamp and description. |
| Change capacity per week | `HOURS_PER_WEEK` (several calcs declare it locally; change each) and `HOURS_PER_DAY`, plus tooltip text. |
| Change range limits | `MAX_WEEKS`, `MAX_WEEKS_ONE_PRACTICE`, `MT_MAX_WEEKS`, and the 13-week cap in the Allocated vs actual tab. |
| Change email wording | The subject and body builders next to each `makeDrafter` call. |
| Change violation filters | The `tc_miss` query (kept identical to the leadership report on purpose). |
| Exclude more roles | The `NOT IN ('ESM', 'Other')` clause, present in every resource query. |

**Testing a change:** run the edited query in Salesforce with sample numbers in place of each `{{…}}`; compare columns with its loader; open the tracker and spot-check a person's week against Resource Planner and a timecard report.

## 8. Limits, security and known issues

**Security model.** Salesforce queries run with each viewer's own login, so sharing rules apply per person, and all are `SELECT` only. Numeric and list parameter rules keep free text out of SOQL. The only write is Gmail drafts, in the clicking user's own mailbox, on an explicit button press; nothing is sent. Salesforce data is not copied into the store; data values are shown with `textContent`.

**Personal data.** The `skills` file holds named self-ratings and is visible to everyone who can open the tracker (it is not included in this repository). `act_people` and `tc_miss` read work email addresses to address drafts.

| Limit or issue | Impact | Mitigation |
| --- | --- | --- |
| `LIMIT 2000` per query | Wide ranges or all five practices can truncate | Narrow weeks or practices; truncation is flagged |
| India holiday list hard-coded to Oct 2027 | Later holidays missed for Region India | Extend `HOLIDAYS` |
| Skills file is a snapshot (4 Nov 2026), REX only | Staffing search misses newer ratings and other practices | Refresh the file; add other practices' sheets |
| Practice names hard-coded in forecast queries | A rename or new practice is missed there | Update the four `fc_` queries |
| Holiday = largest of three sources | Partial-day holidays may be rounded up | By design, to avoid double counting |
| Violations depend on PSA's Monday check | Weeks before the check show nothing | Expected |
| Gmail drafting needs the Gmail connector and permission | Button stops with a message | Use the ✉ copy fallback |
| Many datasets per tab | First load of a tab can take several seconds | Only the open tab's data loads |

### Related documents

- [Application User Guide](01-application-user-guide.md)
- [Application Design & Development Document](03-application-design-development-document.md)
- [Source](../src/)

<!-- {% endraw %} -->
