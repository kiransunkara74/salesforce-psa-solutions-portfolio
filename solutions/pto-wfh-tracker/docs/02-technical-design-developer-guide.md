# PTO & WFH Tracker — Technical Design & Developer Guide
<!-- {% raw %} -->

*Version 1.0 · December 2026 · Owner: Kiran Sunkara*

**Contents:** [1. Overview](#1-overview) · [2. Architecture](#2-architecture) · [3. Salesforce PSA data model](#3-salesforce-psa-data-model) · [4. Datasets](#4-datasets-live-soql-queries) · [5. Transformation layer](#5-transformation-layer-loaders-calcs-and-business-rules) · [6. Page and front end](#6-page-and-front-end) · [7. Maintaining and modifying](#7-maintaining-and-modifying) · [8. Limits, security and known issues](#8-limits-security-and-known-issues)

## 1. Overview

The PTO & WFH Tracker is a Claude **Dashboard-type artifact** that reads Salesforce PSA live through a **Salesforce MCP connector**, using 10 read-only SOQL queries. It has no backend, no stored copy of Salesforce data and never writes to Salesforce.

| Item | Value |
| --- | --- |
| Artifact type | Claude Dashboard (runtime contract 0.2.67) |
| Source system | Salesforce PSA (Certinia / FinancialForce PSA, `pse__` namespace) plus custom `Request__c` object |
| Connector | Salesforce MCP connector, tool `soqlQuery` |
| Data access | Each viewer's own Salesforce login; no shared connector configured |
| Refresh | Queries run when a page is opened (`dash/settings.updates = "viewed"`) and when a filter changes |
| Front end | One HTML file (`files/index.html`, about 1,500 lines) using d3 v7 and the `dash` API |
| Writes | None to Salesforce. Only filter values are saved in `dash/params` |
| Practices covered | Retail Technology (REX), Migration, Integration & DW (MIND), Financial Services Technology (MINT), Marketing Technology (SPARK), Managed Services |
| Default period | 1 Sep – 31 Dec 2026 (the WFH quota period) |

**Where everything lives.** A Dashboard artifact keeps its content in the artifact's database, not in published files. The type's own files (`index.html`, `artifact-type/*.js`) are fixed framework code and hold nothing of this tracker. This tracker's content is:

| Document | Holds | In this repo |
| --- | --- | --- |
| `dash/meta` | Title: "PTO & WFH Tracker" | [`src/dash-config.json`](../src/dash-config.json) |
| `dash/params` | Current filter values (practice, dates, status, resource lists, heat map year) | [`src/dash-config.json`](../src/dash-config.json) |
| `dash/settings` | `updates: "viewed"` | [`src/dash-config.json`](../src/dash-config.json) |
| `datasets/<id>` × 10 | One SOQL query each, with its connector, parameter rules and description (section 4) | [`src/datasets/`](../src/datasets/) |
| `files/index.html` | The page: HTML, CSS and all scripts (loaders, calcs, draw functions, event handlers) | [`src/index.html`](../src/index.html) |

## 2. Architecture

```mermaid
flowchart TD
    SF[("Salesforce PSA<br/>Timecard headers and splits, assignments, schedules,<br/>schedule exceptions, WFH requests (Request__c), approvals")]
    CN["<b>Salesforce MCP connector</b><br/>soqlQuery tool, run with each viewer's own Salesforce login"]
    DS["<b>Datasets (10 read-only SOQL queries)</b><br/>One query per dataset, at most 2,000 rows each<br/>Placeholders such as practice, from, to filled from filters"]
    LD["<b>Loaders</b><br/>Turn each Salesforce answer into flat rows"]
    CA["<b>Calcs (business rules)</b><br/>pto_planned, pto_setups, pto_rows, wfh_rows, hm_cells<br/>8-hour day, India time, status mapping, same-day, quota"]
    PG["<b>Page (files/index.html)</b><br/>Draw functions fill tables, tiles, charts and the heat map<br/>Tabs: PTO, WFH, Heat map"]
    PR["<b>dash/params</b><br/>Saved filter values:<br/>practice, from, to, status, people"]
    SF --> CN --> DS --> LD --> CA --> PG
    PG -- filter change --> PR
    PR -- re-runs queries --> DS
    style CN fill:#e7f0fb,stroke:#1f6feb,stroke-width:2px
```

Data flows top to bottom on every page load: Salesforce answers each SOQL query through the viewer's connector, loaders flatten the answers, calcs apply the business rules, and draw functions render the result. A filter change saves new values to `dash/params`, which re-runs only the queries whose placeholders changed. Nothing flows back to Salesforce.

## 3. Salesforce PSA data model

Every PTO and WFH record ties back to the resource (Contact). Arrows point from a record to the record it looks up.

```mermaid
flowchart BT
    PROJ["<b>Project</b><br/>pse__Proj__c<br/>pse__Project_Type__c = Paid Time Off"]
    PRAC["<b>Practice</b><br/>pse__Practice__c<br/>Name: REX, MIND, MINT, SPARK, Managed Services"]
    RES["<b>Resource</b><br/>Contact<br/>pse__Practice__c, pse__Is_Resource_Active__c"]
    TCH["<b>Timecard Header</b><br/>pse__Timecard_Header__c<br/>Status, dates, total hours, approver, notes"]
    ASG["<b>Assignment</b><br/>pse__Assignment__c<br/>PTO in Resource Planner: dates, schedule"]
    TC["<b>Timecard Split</b><br/>pse__Timecard__c<br/>Hours Sunday to Saturday, milestone = leave type"]
    REQ["<b>WFH Request</b><br/>Request__c<br/>Is_WFH_Request__c = true, WFH dates, approval status"]
    SCH["<b>Schedule</b><br/>pse__Schedule__c<br/>Weekday hours, start and end dates"]
    PI["<b>Approval History</b><br/>ProcessInstance<br/>TargetObjectId = timecard header or WFH request"]
    EXC["<b>Schedule Exception</b><br/>pse__Schedule_Exception__c<br/>Days set up via Setup PTO, CreatedDate, CreatedBy"]
    RES -->|pse__Practice__c| PRAC
    TCH -->|pse__Resource__c| RES
    TCH -->|pse__Project__c| PROJ
    ASG -->|pse__Resource__c| RES
    ASG -->|pse__Project__c| PROJ
    ASG -->|pse__Schedule__c| SCH
    TC -->|pse__Timecard_Header__c| TCH
    REQ -->|Related_To__c| RES
    EXC -->|pse__Schedule__c| SCH
    PI -->|TargetObjectId| TCH
    PI -->|TargetObjectId| REQ
    style RES fill:#e7f0fb,stroke:#1f6feb,stroke-width:2px
```

PTO actuals come from timecards on the Paid Time Off project; planned PTO comes from Resource Planner assignments and their schedules; WFH comes from the custom `Request__c` object. Approval history for both comes from the standard `ProcessInstance` object.

### Fields used, by object

| Object (API name) | Fields read | Used for | Datasets |
| --- | --- | --- | --- |
| Timecard Header (`pse__Timecard_Header__c`) | `Id`, `Name`, `pse__Resource__c`, `pse__Resource__r.Name`, `pse__Start_Date__c`, `pse__End_Date__c`, `pse__Status__c`, `pse__Total_Hours__c`, `CreatedDate`, `pse__Approver__r.Name`, `pse__Timecard_Notes__c`, `pse__Project__r.pse__Project_Type__c` | One weekly PTO timecard: status, applied on, approver, notes | pto_headers, pto_approvals (sub-query) |
| Timecard Split (`pse__Timecard__c`) | `pse__Timecard_Header__c`, `pse__Milestone__r.Name`, `pse__Start_Date__c`, `pse__End_Date__c`, `pse__Sunday_Hours__c` to `pse__Saturday_Hours__c`, `pse__Status__c`, `pse__Total_Hours__c` | Hours per day and leave type (milestone) | pto_days, hm_pto |
| Resource (`Contact`) | `Id`, `Name`, `pse__Practice__r.Name`, `pse__Is_Resource_Active__c`, `pse__Resource_Role__c` | Names, practice filter, active-only filter, role | all (via relationship) |
| Practice (`pse__Practice__c`) | `Name` | Practice filter and heat map teams | all (via relationship) |
| Project (`pse__Proj__c`) | `pse__Project_Type__c` (value Paid Time Off) | Identifies PTO timecards and assignments | pto_headers, pto_days, pto_plan, pto_plan_exc, hm_pto |
| Assignment (`pse__Assignment__c`) | `Id`, `pse__Resource__c`, `pse__Start_Date__c`, `pse__End_Date__c`, `pse__Schedule__c` | PTO planned in Resource Planner | pto_plan, pto_plan_exc (sub-query) |
| Schedule (`pse__Schedule__c`) | `pse__Start_Date__c`, `pse__End_Date__c`, `pse__Sunday_Hours__c` to `pse__Saturday_Hours__c` | Default planned hours per weekday | pto_plan |
| Schedule Exception (`pse__Schedule_Exception__c`) | `Id`, `pse__Schedule__c`, `pse__Date__c`, `pse__End_Date__c`, `CreatedDate`, `CreatedBy.Name`, `pse__Sunday_Hours__c` to `pse__Saturday_Hours__c` | Days set up with Setup PTO for Allocations; same-day checks | pto_plan_exc |
| WFH Request (`Request__c`, custom) | `Id`, `Name`, `Related_To__c` (Contact), `Related_To__r.Name`, `Related_To__r.pse__Practice__r.Name`, `Practice__c`, `Is_WFH_Request__c`, `Status__c`, `WFHStartDate__c`, `WFHEndDate__c`, `WFH_Total_Number_Of_Days__c`, `WFH_Approval_Status__c`, `Description__c`, `Manager__c`, `AssignedTo__r.Name`, `CreatedDate` | WFH requests, status, quota | wfh_requests, wfh_quota, wfh_approvals (sub-query), hm_wfh |
| Approval History (`ProcessInstance`) | `TargetObjectId`, `Status`, `CreatedDate`, `CompletedDate`, `LastActor.Name` | Submitted on, Approved on, Approved by | pto_approvals, wfh_approvals |

**Two practice fields on WFH.** The WFH tab queries filter on the request's own `Practice__c` field, while `hm_wfh` filters on `Practice__c` but groups by the resource's `Related_To__r.pse__Practice__r.Name`. If the two disagree for a request, the WFH tab and the heat map can count it differently.

**Picklist values the logic depends on:** `pse__Project_Type__c` = Paid Time Off; `pse__Status__c` and `WFH_Approval_Status__c` values Approved, Submitted, Rejected (anything else counts as Not submitted); `Status__c` = Archive/Delete (excluded); milestone names PTO and Sick Leave.

## 4. Datasets (live SOQL queries)

Each dataset is one `soqlQuery` call on the Salesforce connector, stored at `datasets/<id>` as `{title, description, source:{kind:"call", connector, tool, args:{q}, rules}, langs:{q:"sql"}}`. A `{{name}}` inside the query is replaced at run time by the filter value of that name, and only if it passes its rule in `rules`. Every query is capped at `LIMIT 2000`. Full definitions: [`src/datasets/`](../src/datasets/).

| Dataset id | Title | Salesforce object | Key filters | Parameters |
| --- | --- | --- | --- | --- |
| `pto_headers` | PTO timecards | `pse__Timecard_Header__c` | Project type = Paid Time Off; Total hours > 0; resource active; practice = param; overlaps dates | `practice`, `from`, `to` |
| `pto_days` | PTO days | `pse__Timecard__c` (timecard splits) | Same as above | `practice`, `from`, `to` |
| `pto_approvals` | PTO approval history | `ProcessInstance` | `TargetObjectId` in the PTO timecard headers above | `practice`, `from`, `to` |
| `pto_plan` | PTO planned in Resource Planner | `pse__Assignment__c` + `pse__Schedule__c` | Project type = Paid Time Off; resource active; practice; overlaps dates | `practice`, `from`, `to` |
| `pto_plan_exc` | PTO schedule exceptions | `pse__Schedule_Exception__c` | Schedule belongs to a PTO assignment above; exception overlaps dates | `practice`, `from`, `to` |
| `wfh_requests` | WFH requests | `Request__c` | `Is_WFH_Request__c = true`; `Status__c != 'Archive/Delete'`; resource active; practice; overlaps dates | `w_practice`, `w_from`, `w_to` |
| `wfh_approvals` | WFH approval history | `ProcessInstance` | `TargetObjectId` in the WFH requests above | `w_practice`, `w_from`, `w_to` |
| `wfh_quota` | WFH quota use, Sep–Dec 2026 | `Request__c` (aggregate) | As `wfh_requests`, excluding `WFH_Approval_Status__c = 'Rejected'`; start date 2026-09-01 to 2026-12-31 (hard-coded) | `w_practice` |
| `hm_pto` | PTO days for the heat map | `pse__Timecard__c` (aggregate by practice, week) | Paid Time Off; status Approved or Submitted; all five practices | `hm_from`, `hm_to` |
| `hm_wfh` | WFH days for the heat map | `Request__c` (aggregate by practice, dates) | WFH; not archived; not rejected; all five practices | `hm_from`, `hm_to` |

**Parameter rules** (stored in each dataset's `source.rules`):

| Parameter | Rule |
| --- | --- |
| `practice`, `w_practice` | `enum` of the five practice names exactly as in `pse__Practice__c.Name` |
| `from`, `to`, `w_from`, `w_to` | `pattern` `^[0-9]{4}-[01][0-9]-[0-3][0-9]$` (a date) |
| `hm_from` | `pattern` `^[0-9]{4}-01-01$` |
| `hm_to` | `pattern` `^[0-9]{4}-12-31$` |

A value that fails its rule is never sent to Salesforce. The PTO and WFH tabs use separate parameter names (`practice` vs `w_practice`, and so on) so each tab keeps its own filters and runs only its own queries.

**Example (pto_headers):**

```sql
SELECT Id, Name, pse__Resource__c, pse__Resource__r.Name,
       pse__Start_Date__c, pse__End_Date__c, pse__Status__c,
       pse__Total_Hours__c, CreatedDate, pse__Approver__r.Name,
       pse__Timecard_Notes__c
FROM pse__Timecard_Header__c
WHERE pse__Project__r.pse__Project_Type__c = 'Paid Time Off'
  AND pse__Total_Hours__c > 0
  AND pse__Resource__r.pse__Is_Resource_Active__c = true
  AND pse__Resource__r.pse__Practice__r.Name = '{{practice}}'
  AND pse__End_Date__c >= {{from}}
  AND pse__Start_Date__c <= {{to}}
ORDER BY pse__Start_Date__c
LIMIT 2000
```

## 5. Transformation layer: loaders, calcs and business rules

All logic between Salesforce and the screen lives in the first `<script>` block of `files/index.html`. **Loaders** turn each raw SOQL answer into flat rows. **Calcs** join and compute; their code is visible to readers under Sources, so they are the auditable place for business rules.

### Loaders (`dash.loader`)

Every loader parses `{totalSize, done, records}`, throws the Salesforce error message if one comes back, flattens relationship fields (for example `pse__Resource__r.Name` → `resource`) and sets `cut: true` when 2,000 rows are returned.

| Loader | Output columns |
| --- | --- |
| `pto_headers` | id, name, rid, resource, start, end, status, hours, created, approver, notes |
| `pto_days` | hid (header id), type (milestone name, default "PTO"), start, end, su…sa hours |
| `pto_approvals`, `wfh_approvals` | target, status, created, completed, actor |
| `pto_plan` | aid, rid, resource, role, sid (schedule), start, end (assignment ∩ schedule), p_from, p_to (read back from the query text), su…sa |
| `pto_plan_exc` | id, sid, from, to, created, by, su…sa |
| `wfh_requests` | id, name, rid, resource, created, start, end, days, approval, reason (HTML stripped), manager, assigned |
| `wfh_quota` | rid, resource, requests, days |
| `hm_pto`, `hm_wfh` | practice, start, end, then su…sa hours (PTO) or requests count (WFH) |

### Calcs (`dash.calc`)

| Calc | Inputs | What it produces |
| --- | --- | --- |
| `pto_planned` | pto_plan, pto_plan_exc | One row per resource per day of PTO scheduled in Resource Planner: the schedule's weekday hours, overridden by any schedule exception covering that day. |
| `pto_setups` | pto_plan, pto_plan_exc | One row per schedule exception (each "Setup PTO for Allocations"): dates, days, set-up date in IST, set up by, same-day flag and same-day days. |
| `pto_rows` | pto_headers, pto_days, pto_approvals, pto_planned | One row per PTO timecard header (days, hours, leave-type split, status, approval, In Resource Planner Yes/Partly/No), plus one row per resource-week for planned PTO with no timecard (status "Planned, not in timecard"). |
| `wfh_rows` | wfh_requests, wfh_approvals | One row per WFH request with status, approval date/actor and same-day days. |
| `hm_cells` | hm_wfh, hm_pto | Days per kind (wfh/pto) × team (5 + ALL) × month × week-of-month, with week 0 = month total and month 00 = year total. |

### Business rules

| Rule | Where | Detail |
| --- | --- | --- |
| 1 day = 8 hours | `pto_rows` (`HOURS_PER_DAY`), `pto_setups`, `hm_cells` | All PTO hours are divided by 8. |
| India time | `pto_rows`, `pto_setups`, `wfh_rows` | `CreatedDate` (UTC) + 330 minutes, then the date part. Used for Applied on and same-day checks. |
| Status mapping | `STATUS` map in `pto_rows` and `wfh_rows` | Approved → Approved, Submitted → Pending, Rejected → Rejected, anything else (e.g. Saved, blank) → Not submitted. PTO uses `pse__Status__c`; WFH uses `WFH_Approval_Status__c`. |
| Approval history | `pto_rows`, `wfh_rows` | The latest `ProcessInstance` per record by `CreatedDate`. Approved on / by are shown only when that instance is Approved or Rejected. Submitted on = its `CreatedDate`. |
| Leave type | `pto_rows` | From `pse__Milestone__r.Name` on each timecard split. "PTO" and "Sick Leave" have their own columns; everything else is Other. |
| In Resource Planner | `pto_rows` | Planned hours matched on resource + date, capped at logged hours: 0 → No, less than logged → Partly, else Yes. |
| Same-day (PTO) | `pto_setups` | A PTO day counts as same-day when its schedule exception was created (IST) on or after that day. |
| Same-day (WFH) | `wfh_rows` | Weekdays of the request on or before the IST creation date, capped at the request's day count. |
| Same-day colour | draw code | Green < 5%, amber 5–15%, red > 15%. |
| WFH quota | `wfh_quota` query + `wfh-sum` draw | 20 days per resource for requests starting 1 Sep–31 Dec 2026, excluding rejected. Row is red at ≥ 20. |
| Weeks | filter code | PTO/WFH weeks run Sunday–Saturday. Heat map weeks are days 1–7, 8–14, 15–21, 22–28, 29–end. |
| WFH days on heat map | `hm_cells` | Every Monday–Friday between start and end, times the number of requests sharing those dates. |
| Chart grain | `pto-chart` draw | Weekly; monthly when the range exceeds 26 weeks. |

## 6. Page and front end

`files/index.html` is a single file in three parts: a `<style>` block (all classes prefixed `pw-`), the HTML skeleton, and scripts. It starts with `<meta name="dash-one-writer">`, which means every element that shows data is filled only by a named `dash.draw(name, fn)` function, never by ad hoc DOM writes elsewhere.

### Layout and element ids

| Region | Element id / selector | Notes |
| --- | --- | --- |
| Header | `#top` | Logo (inline SVG data URI), title, summary line (`take`, `take-pending` draws) |
| Filter bar | `#filters` | Selects `.pw-prac`, `.pw-fm/.pw-fy`, `.pw-tm/.pw-ty`, `.pw-week`, `.pw-status`; `.pw-search`; `.pw-qbtn` quick ranges; `.pw-multi` resource picker |
| Tabs | `.pw-tab[data-tab=pto\|wfh\|heat]` | Show the matching `.pw-page[data-page=…]` |
| PTO page | `#pto-summary`, `#pto-totals`, `#pto-chart`, `.pw-pdetail` → `#pto-setups`, `#pto` | Detail panel opens when `p_person` is set |
| WFH page | `#wfh-summary`, `#wfh-chart`, `.pw-wdetail` → `.pw-wsec[data-sec=Approved\|Pending\|Not submitted\|Rejected]` | Detail panel opens when `w_person` is set |
| Heat map page | `#heatmap` | `.pw-hm-year`, `.pw-hm-month`, `.pw-hm-week`; treemap `hm`, key `hm-key` |

### Filter parameters (`dash/params`)

The `PK` map links each logical filter to a parameter name per tab, so the bar edits only the open tab's values.

| Logical filter | PTO param | WFH param | Used by |
| --- | --- | --- | --- |
| Practice | `practice` | `w_practice` | SOQL `{{…}}` |
| From / To date | `from`, `to` | `w_from`, `w_to` | SOQL `{{…}}` |
| Month/year pickers | `p_fy`, `p_fm`, `p_ty`, `p_tm` | `w_fy`, `w_fm`, `w_ty`, `w_tm` | UI only |
| Week (Sunday ISO date) | `p_week` | `w_week` | UI; overrides from/to to 7 days |
| Status | `status` | `w_status` | Client-side filter |
| Ticked resources | `pw_incl` | `w_incl` | Client-side filter (list of Contact ids) |
| Selected person | `p_person` | `w_person` | Opens the detail panel |
| Heat map | `hm_from`, `hm_to`, `hm_month`, `hm_week` | — | SOQL + client |

The name search (`.pw-search`) is held in a page variable, not a parameter, so it resets on reload.

### Defaults set in code

| Constant | Value | Effect |
| --- | --- | --- |
| `DEFAULT_PERIOD` | `[2026, 9, 2026, 12]` | Both tabs open on Sep–Dec 2026 |
| `PW_DEFAULT` | 7 Contact ids (placeholders in this public copy) | People ticked when `pw_incl`/`w_incl` is not yet set |
| Heat map year/month | Current year and month | Set on first load if not stored |
| `HM_TEAMS` | Practice name → REX, MIND, MINT, SPARK, MS | Heat map team keys |
| `HM_FIRST`, `HM_STEP`, `HM_MAXBANDS` | 10, 5, 12 | Heat map colour ranges |
| `HM_RAMP` | Green → dark red | Heat map colours |
| `sortBy` | PTO by `first_day` desc, WFH by `start` desc | Default table sort |

### Rendering flow

1. A filter or tab change calls `dash.setParams(...)` (server params) or updates a page variable (search, sort).
2. Datasets whose `{{params}}` changed re-run; their loaders and dependent calcs recompute.
3. `dash.onData` and explicit `dash.draw('<name>')` calls redraw the affected parts. The helper `shown(rows, tab)` applies status, ticked resources, search and selected person before any table or tile draws.
4. Every value-bearing element carries `data-source` (and `data-field`) marks so readers can trace each number back to its dataset in the Sources panel.

Main draw functions: `take`, `take-pending`, `tile`, `pto-sum`, `pto-sum-foot`, `pto-sd-donut`, `pto-chart`, `pto-body`, `pto-setup-body`, `wfh-sum`, `wfh-sum-foot`, `wfh-st`, `wfh-sd-donut`, `wfh-body`, `wfh-foot`, `hm`, `hm-key`, `hm-title`, `hm-total`, plus filter helpers `week-opts`, `pw-pick`, `pw-pick-sum`, `filters-for`.

## 7. Maintaining and modifying

The simplest way to change the tracker is to ask Claude in a chat, pasting the tracker link and describing the change; Claude reads and edits the database documents for you. Only editors of the artifact can save changes. The rules below apply either way.

**Golden rules**

- Edit documents in the database (`write_db`), never by publishing `index.html` as a file; the published `index.html` is the type's framework, not this page.
- Use `update` on `dash/settings` and on any dataset that is certified; a `set` replaces the whole document.
- Keep every query read-only (`SELECT` only).
- After any change, check the page's health documents `data/users/me/check` and `runs` (they report script errors, failed queries and marks that disagree with data).
- Before changing `index.html`, read its current version first: viewers' saved filter changes can make an old copy stale.

### Common changes

| Change | What to edit |
| --- | --- |
| Add a sixth practice | 1) Add the exact `pse__Practice__c.Name` to the `enum` in `rules.practice` of `pto_headers`, `pto_days`, `pto_approvals`, `pto_plan`, `pto_plan_exc`, and `rules.w_practice` of `wfh_requests`, `wfh_approvals`, `wfh_quota`. 2) Add it to the `IN (...)` lists in `hm_pto` and `hm_wfh`. 3) Add an `<option>` to `.pw-prac`. 4) Add it to `HM_TEAMS`, `HM_NAMES` and `HM_ORDER`. |
| New WFH quota period or limit (e.g. 2027) | 1) In `wfh_quota`, change the two hard-coded dates `2026-09-01` / `2026-12-31` and update its title and description. 2) In `index.html`, change the 20-day threshold in the `wfh-sum` draw and the quota column header text and tooltips. 3) Update `DEFAULT_PERIOD` if the page should open on the new period. |
| Change who is ticked by default | Edit the `PW_DEFAULT` array of Contact ids (and its comment). Users who already changed the picker keep their saved `pw_incl` / `w_incl`. |
| Change hours per day | `HOURS_PER_DAY` in `pto_rows`, the `/ 8` in `pto_setups` and in `hm_cells`, and the tooltip text that says 8 hours. |
| Change the time zone | The `+ 330 * 60000` offset in `pto_rows`, `pto_setups` and `wfh_rows`, and the "India time" tooltips. |
| Change same-day thresholds | The 5% / 15% bands in the donut and summary draw code, and the matching tooltip text. |
| Add a column to a request table | 1) Add the field to the dataset's `SELECT`. 2) Add it to the loader's row object and `columns` list. 3) Pass it through the calc (`pto_rows` or `wfh_rows`). 4) Add a `<th data-field=…>` and a cell in the `pto-body` / `wfh-body` draw. |
| Add another leave type column | Leave types come from `pse__Milestone__r.Name`. Add a field like `pto_d`/`sick_d` in `pto_rows` and a column in `pto-sum`. |
| Include inactive resources | Remove `pse__Is_Resource_Active__c = true` from each dataset (8 queries + heat map). |
| Extend the year range | Add `<option>` values to `.pw-fy`, `.pw-ty` and `.pw-hm-year`. |
| Share data with people without Salesforce access | Have a user share their Salesforce connector for this artifact (Sources panel → share). Queries then run with that person's access for every viewer. Decide this deliberately: viewers see everything that user can see. |

### Testing a change

1. Before editing a query, run it yourself in Salesforce (Developer Console or Workbench) with sample values in place of `{{…}}`.
2. Compare the columns returned with what the loader reads; a misspelt field fails silently as `null`.
3. After saving, open the tracker, check `check` = passed, and spot-check a few numbers against Salesforce reports.
4. Note old and new values of any headline figure that moved, and tell users.

## 8. Limits, security and known issues

**Security model.** Every query runs in the viewer's browser through their own Salesforce connection, so Salesforce sharing rules and field-level security apply per person. No Salesforce rows are copied into the artifact's store or browser storage. Queries are `SELECT` only, and parameter rules stop anything but a listed practice or a well-formed date from reaching SOQL. Free text from Salesforce (names, reasons, notes) is shown with `textContent`, never as HTML.

| Limit or issue | Impact | Mitigation |
| --- | --- | --- |
| `LIMIT 2000` per query | A long range or large practice can be cut short; the loader sets `cut` and the Sources panel shows the data as truncated. | Narrow the dates; or split the query by month. |
| ~2-minute wait per query | Very wide ranges may time out. | Keep ranges to a quarter or less for detail tabs. |
| WFH quota dates hard-coded | The quota column is wrong once the 2027 policy starts (announcement expected January 2027). | Update `wfh_quota` and the 20-day threshold (section 7). |
| Year pickers stop at 2027 | 2028 cannot be chosen. | Add options (section 7). |
| Practice names must match exactly | A renamed practice in Salesforce returns no rows. | Update the enum rules, `IN` lists and `HM_TEAMS`. |
| Heat map vs PTO tab totals differ | Heat map counts approved + submitted only, for whole teams, by calendar-day weeks. | Documented in the tooltips and user guide. |
| Latest approval only | When a record was recalled and resubmitted, only the newest `ProcessInstance` is used. | By design. |
| Fixed 8-hour day and IST offset | Part-day schedules and other time zones are approximated. | Change the constants (section 7). |
| Viewers without Salesforce access | See "Connect" prompts and no data. | Grant Salesforce access, or share a connector deliberately. |
| Name search not saved | Resets on reload. | By design; ticked resources and other filters are saved. |

### Ownership and decisions

| Topic | Decision |
| --- | --- |
| Owner | Kiran Sunkara is the owner. No other editors are named for now, so only the owner can save changes to the tracker. |
| 2027 WFH quota | To be announced in January 2027. Until then the quota column keeps measuring Sep–Dec 2026. Update the tracker by 31 Jan 2027 using the "New WFH quota period or limit" recipe in section 7. |
| Default people | The seven people in `PW_DEFAULT` stay ticked by default for now. |

<!-- {% endraw %} -->
