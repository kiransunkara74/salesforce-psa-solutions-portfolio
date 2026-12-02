# Resource Availability — Application User Guide

*Version 1.0 · December 2026 · Owner: Kiran Sunkara*

**Contents:** [1. Introduction](#1-introduction) · [2. Getting started](#2-getting-started) · [3. Filters](#3-filters) · [4. Team availability](#4-team-availability) · [5. Staff an assignment](#5-staff-an-assignment) · [6. Allocated vs actual](#6-allocated-vs-actual) · [7. Forecasted Hours](#7-forecasted-hours) · [8. Common tasks](#8-common-tasks) · [9. FAQs and troubleshooting](#9-faqs-and-troubleshooting)

## 1. Introduction

The Resource Availability tracker shows, week by week, how much free time each resource has after projects, PTO and holidays, how their timecards compare with what was allocated, and how much billable work is forecast ahead. It reads live from Salesforce PSA (Resource Planner, assignments and timecards) every time you open it.

The tracker reads Salesforce and never changes it. The only thing it can create is **draft emails in your own Gmail**, and only when you press a Generate drafts button; it never sends anything.

**Who it is for:** practice leads, resource and delivery managers, and anyone staffing projects in Retail Technology (REX), Migration, Integration & DW (MIND), Financial Services Technology (MINT), Marketing Technology (SPARK) and Managed Services.

**What it answers:**

| Question | Where |
| --- | --- |
| Who has free time in the coming weeks, and how much? | Team availability |
| Who is over-booked or fully booked, and from which week is someone free? | Team availability |
| Who has the skills and the hours for a new assignment? | Staff an assignment |
| Did people charge the hours they were allocated? | Allocated vs actual |
| Who has not filled, submitted or fixed last week's timecard? | Allocated vs actual → Timecard compliance |
| Who has repeated timecard violations? | Allocated vs actual → Timecard violations |
| How much billable work is forecast, how much is on hold, and how much of each practice is on the bench? | Forecasted Hours |

## 2. Getting started

### Before you open it

1. Make sure you can log in to Salesforce PSA.
2. In Claude, connect the **Salesforce** connector (Settings → Connectors) with your own login. Every number is read with your access, so you see only what Salesforce lets you see.
3. Optional: connect **Gmail** if you want the tracker to save follow-up emails as drafts in your mailbox. Without it you can still copy each email with the ✉ button.
4. Open the tracker link. The first time, allow it to use the connectors when Claude asks.

If a section shows "Connect" or "Allow" instead of numbers, the Salesforce connector is not connected or was declined for this tracker.

### What you see when it opens

The tracker opens on **Team availability** for the **next 8 weeks**, for the practice you last chose (REX by default). The header line sums it up: how many resources have free time in those weeks and how many available hours there are in total.

| Part | What it does |
| --- | --- |
| Header | One-line summary of free resources and available hours |
| Filters | Practice, dates, quick range, roles, show and reset. They apply to every tab (section 3). |
| Tabs | **Team availability**, **Staff an assignment**, **Allocated vs actual**, **Forecasted Hours** |
| Tab content | Totals, charts, grids and tables for that tab |

Point at or tap any **i** icon to see exactly how that number is worked out.

## 3. Filters

The filter bar at the top applies to every tab. Weeks always run Sunday to Saturday, as in Resource Planner.

| Filter | What it does | Tip |
| --- | --- | --- |
| Practice | **All five**, or one or more of REX, MIND, MINT, SPARK, Managed Services. | One practice allows longer ranges (up to 26 weeks); several allow up to 16. |
| From / To | First and last week to show. | If the range is too long, the end date moves and a note says so. |
| Quick range | **4, 8, 12 or 16 weeks** from now. | The quickest way back to a forward view. |
| Roles | Limit to one or more resource roles. **All roles** / **Clear**. | ESM and Other roles are always left out. |
| Show | Everyone; Has free time in at least one week; Fully booked every week; Over-allocated overall. | Use "Has free time" when staffing. |
| Reset | Back to the default view. | |

**Resources included** (in each tab) lets you untick people so they drop out of totals, tables and grids. **My team** ticks the default team, **Select all** / **Deselect all** act on the list as filtered.

**Codes counted as project hours** (under the Resources table) decides what counts as project work. By default every client project counts (Customer Project, Staffing, Third-Party Staffing) plus two REX internal product codes. Tick other internal codes to count them too, or press **Client projects only** to go back. **Count PTO** and **Count holidays** switch leave on or off in the availability maths.

## 4. Team availability

![Team availability](../assets/screenshots/team-availability.png)

### Totals

Resources, Capacity hours, Project hours, Non-project hours and Available hours for the chosen people and weeks.

### Weekly availability and allocations

The chart stacks the team's project, PTO, holiday and free hours each week against capacity (40 hours × resources). A bar above the dashed capacity line means the team is over-booked that week. Click a name to see one person's chart; **Show whole team** returns.

Below it, the **By resource** grid has one row per person and one cell per week (or per day with **Day**). Each cell is the hours left that week after project, PTO and holiday hours:

| Colour | Meaning |
| --- | --- |
| Red | Fully booked or over |
| Amber | Partly free |
| Green | Fully free |

Click a cell to see the person's assignments; click a name to expand their hours by code (Project, PTO, Holiday, Non-project). In Day view each weekday counts 8 hours and weekends 0, taken from each assignment's schedule as Resource Planner shows it.

### Resources table

![Resources table and assignments](../assets/screenshots/assignments.png)

| Column | Meaning |
| --- | --- |
| Capacity | 40 hours × weeks |
| PTO / Holiday | Leave hours in the weeks |
| Total available | Capacity − (PTO + holiday) |
| Project / Non-project | Hours on counted project codes / other internal and non-billable codes |
| Total booked | Project + non-project |
| Net available | Total available − total booked; below 0 means over-booked |
| Booked % | Total booked ÷ total available; over 100% shows in red |
| Weeks fully booked / First week with time | From the weekly grid |

Click a name to open **Assignments for** that person: each assignment overlapping the weeks with project, project manager, status, billable, bill rate, allocated hours (in the weeks and in total), assignment and project dates, and role.

### India public holidays

A list of India holidays with the week each falls in; those in the chosen weeks are highlighted. Each takes 8 hours off everyone whose Region is India. A holiday also logged on a timecard is counted once.

## 5. Staff an assignment

![Staff an assignment](../assets/screenshots/staff-an-assignment.png)

Finds who has both the skills and the free hours for a new assignment. It checks everyone in the **REX skills tracker** (self-ratings 0–4 on Salesforce skills) against their available hours after projects, PTO and holidays.

1. Enter **Assignment start** and **Assignment end** from the quote sheet.
2. Enter **Hours needed**, **in total** or **per week**.
3. Pick a **Minimum skill rating**: 1 Knowledge but no experience · 2 Project experience, needs oversight · 3 Handles projects without oversight · 4 Able to guide others.
4. Pick **Skill match**: has every skill picked, or at least one.
5. Type in **Skills needed** (for example LWC, Service Cloud Voice, OmniStudio) and click each skill to add it.
6. Press **Find resources**. Each person gets a verdict: **Available**, **Partly available**, **No time free** or **Missing skills**.

Pressing Find resources also sets the dashboard dates to the assignment, so Team availability shows the same weeks. **Clear** starts again. The skills list is a snapshot of the skills sheet and does not update by itself.

## 6. Allocated vs actual

![Allocated vs actual](../assets/screenshots/allocated-vs-actual.png)

Compares hours allocated in Resource Planner with hours actually charged on timecards, for **completed weeks only** (up to the most recent 13).

- **From week / To week** or quick ranges **Last week**, **Last 4**, **8** or **13 weeks**.
- **Show hours for** picks the comparison: all projects with approved timecards (PSA actuals, as the Est vs Actuals report), all projects with approved + submitted, billable only with approved + submitted (as the utilisation KPI counts billable hours), or billable only with approved.
- **Week / Day** switches the grid; **Show all projects** expands every person into their projects.

Tiles show **Allocated hours**, **Actual hours** and **Actual as % of allocated**. Each grid cell reads allocated / actual hours, marked ▼ charged less than allocated, ✓ as allocated, or ▲ charged more. PTO and Hol tags explain short weeks.

### Timecard compliance: last week

![Timecard compliance and violations](../assets/screenshots/timecard-compliance.png)

Each resource's timecards for the last full week against 40 hours, with Allocated, PTO, Holiday, Logged, Approved, Awaiting approval, Not submitted and Rejected hours, and a status:

| Status | Meaning |
| --- | --- |
| ✕ No timecard | Nothing logged |
| ✕ Not submitted | Hours saved but not sent |
| ⚠ Rejected | Needs resubmitting |
| ⚠ Awaiting approval | Submitted, not yet approved |
| ⚠ Under 40 h | Fewer than 40 hours logged |
| ✓ Complete | 40 hours or more, all approved |

Click a name to see their timecards day by day.

### Timecard violations

Uses the same records as leadership's timecard violation report: PSA's Missing Timecard list, created every Monday at 3:00 PM US Eastern for each resource whose timecard for the previous week is not in. **Still missing** have no timecard yet; **Submitted late** came in after the check; **Excused** (approved by DLT) are not counted. Three or more violations is flagged.

It follows the report's own filters (active resources with a utilisation target above 0%, not contractors, not Practice Leads, Principal Architects or Principal Consultants). **Show** picks the chosen practices or one manager's team. Quick ranges: Last 13 weeks, Last 6 months, H2 (from 1 Jul), This year, Last 52 weeks.

### Follow-up emails

Both compliance sections have a **Generate drafts** button. It saves one Gmail draft per person who needs to act (no timecard, not submitted, rejected or under 40 hours; or a violation in the chosen weeks), addressed to their Salesforce email. **Nothing is sent**: review and send the drafts from Gmail. Timecards only awaiting approval are left out, since that step is the approver's. Without Gmail connected, use the ✉ button beside a name to copy the To, Subject and Message.

## 7. Forecasted Hours

![Forecasted Hours with held requests](../assets/screenshots/forecast-with-held.png)

Shows estimated hours from Resource Planner for **future weeks only**, starting next week (up to 26 weeks for one practice, 13 for more). Quick ranges: Next week, Next 4, 8 or 13 weeks, Rest of this month, Next month, Next quarter.

**Forecast only / Forecast + held** adds resource requests where someone is held but not yet assigned.

### Billable share of capacity, by practice

One donut per practice, always for all five. Capacity = active resources × 40 hours × weeks, minus planned PTO and holidays. The donut splits that capacity into **Billable** (forecast, and held when included), **Non-billable** and **Bench** (capacity with nothing forecast). Revenue = billable hours × bill rate; **probability-weighted** revenue multiplies each held request by its opportunity's probability.

### Forecast grid

One row per person and one cell per week on the counted project codes. Cells are red when nothing is forecast, amber when partly forecast and green at 40 hours or more; leave weeks are marked PTO or Hol. Click a name or **Show projects** to see each project labelled Billable or Non-billable; an orange underline marks weeks that include held hours.

## 8. Common tasks

1. **Who can take work in the next month?** Team availability → Quick range **4 weeks** → Show **Has free time in at least one week** → sort the Resources table by Net available.
2. **When is someone next free?** Team availability → Resources table → read **First week with time**, or look along their row in the weekly grid.
3. **Is the team over-booked?** Team availability → look for bars above the dashed capacity line, and red Booked % values.
4. **Staff a new assignment:** Staff an assignment → dates, hours, rating, skills → **Find resources**.
5. **Weekly timecard chase (Monday):** Allocated vs actual → Timecard compliance → check statuses → **Generate drafts** → review and send from Gmail.
6. **Did people charge what was planned?** Allocated vs actual → **Last 4 weeks** → look for ▼ and ▲ cells → expand a name to see the project.
7. **Repeat timecard offenders:** Allocated vs actual → Timecard violations → **H2 (from 1 Jul)** → look for flagged rows (3+).
8. **Billable outlook for next quarter:** Forecasted Hours → **Next quarter** → **Forecast + held** → read each practice's billable and bench share.

## 9. FAQs and troubleshooting

| You see | Why | What to do |
| --- | --- | --- |
| "Connect" or "Allow" instead of numbers | Salesforce connector not connected or declined | Connect it under Settings → Connectors and allow it |
| A dash (—) where a number should be | Still loading, or a query failed | Wait a few seconds; reopen the page if it stays |
| "The end date was moved" | The range is longer than allowed (16 weeks, or 26 for one practice) | Narrow the range or pick one practice |
| Someone is missing | Unticked in Resources included, a role filtered out, inactive, ESM/Other role, or no scheduled weeks | Tick them, set Roles to All roles, check Practice |
| Availability looks too high | A code you consider project work is not counted | Tick it under Codes counted as project hours |
| Holiday hours look wrong | Holidays come from the India list (Region India), holiday timecards or Resource Planner, whichever is largest | Check the person's Region and the India holidays list |
| Allocated vs actual will not show this week | Only completed weeks are compared | Wait until the week ends, or use Team availability |
| Generate drafts stops with a Gmail message | Gmail not connected, declined or blocked by your organisation | Connect Gmail, or copy emails with ✉ |
| "No email address for this resource" | Their Salesforce Contact has no email | Ask your Salesforce admin to add it |
| Numbers differ from a colleague's view | Each person sees what their own Salesforce access allows | Compare with the same filters |

**Does it change anything in Salesforce?** No. It only reads. The one thing it can create is Gmail drafts, when you press the button.

**How fresh is the data?** Every query runs when you open the page or change a filter.

**Who do I contact?** Salesforce access: your Salesforce administrator. Changes to the tracker or the skills list: the tracker owner.
