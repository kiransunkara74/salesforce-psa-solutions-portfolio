# PTO & WFH Tracker — Application User Guide

*Version 1.0 · December 2026 · Owner: Kiran Sunkara*

**Contents:** [1. Introduction](#1-introduction) · [2. Getting started](#2-getting-started) · [3. Tabs and filters](#3-tabs-and-filters) · [4. The PTO tab](#4-the-pto-tab) · [5. The WFH tab](#5-the-wfh-tab) · [6. The Heat map tab](#6-the-heat-map-tab) · [7. FAQs and troubleshooting](#7-faqs-and-troubleshooting)

## 1. Introduction

The PTO & WFH Tracker shows who in your practice is on leave or working from home, whether it is approved, and whether it was requested in time. It reads live from Salesforce PSA every time you open it, so there is nothing to upload or refresh by hand.

The tracker is read-only. It never creates, changes or approves anything in Salesforce. To apply for leave, approve a timecard or raise a WFH request, keep using Salesforce as you do today.

**Who it is for:** practice leads, delivery and resource managers, and anyone who approves or plans around PTO and WFH in these five practices: Retail Technology (REX), Migration, Integration & DW (MIND), Financial Services Technology (MINT), Marketing Technology (SPARK) and Managed Services.

**What it answers:**

- How many PTO and WFH days each resource has taken or requested in a period, and of what type (PTO, Sick Leave, other leave).
- Which requests are approved, pending approval, rejected or not yet submitted, and who approved them and when.
- Who is close to or over the 20-day WFH quota for September–December 2026.
- How often leave and WFH are raised on the same day instead of in advance.
- Whether PTO set up in Resource Planner matches what was logged on timecards.
- How WFH and PTO compare across the five teams, by month and week (heat map).

## 2. Getting started

### Before you open it

1. Make sure you can log in to Salesforce PSA (the org the tracker reads from).
2. In Claude, connect the **Salesforce** connector (Settings → Connectors) with your own Salesforce login. The tracker runs every query with your access, so you only see records Salesforce already lets you see.
3. Open the tracker link you were given. The first time, Claude may ask you to allow the tracker to use the connector. Choose to allow it.

If a section shows a "Connect" or "Allow" message instead of numbers, your connector is not connected or was declined for this tracker. Connect or allow it and the page loads on its own.

### What you see when it opens

The page opens on the **PTO** tab, for **Retail Technology (REX)**, covering **September–December 2026** (the WFH quota period). It shows a default set of seven people; you can tick anyone else in the practice under **Resources** (section 3).

| Part | What it shows |
| --- | --- |
| Header | Title, plus a one-line summary: PTO days logged, WFH days requested and how many are awaiting approval, for the current filters. |
| Filter bar | Practice, dates, week, quick ranges, status, name search and resource picker. It controls only the tab that is open. |
| Tabs | **PTO**, **WFH** and **Heat map**. |
| Tab content | Summary tables, totals tiles, charts and request lists for the chosen tab. |

Look for the small **i** icons next to headings. Point at or tap one to see exactly how that number is worked out.

## 3. Tabs and filters

Switch views with the three tabs under the filter bar: **PTO**, **WFH** and **Heat map**. The PTO and WFH tabs each remember their own filters, so narrowing WFH to one week does not change what PTO shows. The label "Filters for PTO" or "Filters for WFH" tells you which tab you are changing. The Heat map has its own Year, Month and Week pickers (section 6).

| Filter | What it does | Tip |
| --- | --- | --- |
| Practice | Picks one of the five practices: REX, MIND, MINT, SPARK or Managed Services. | Only one practice at a time on PTO and WFH; use the Heat map to compare all five. |
| From / To | Picks a span of whole months (month and year, 2024–2027). | If To is before From, the tracker swaps them for you. |
| Week | Narrows the months to one week, Sunday to Saturday, as in Resource Planner. | Leave it blank to see the whole month range. |
| Quick range | **Today**, **This week** or **Last week** in one click. | The button stays highlighted while that range is active. |
| Status | All statuses, Approved, Pending approval, Rejected, Not submitted, or Planned, not in timecard (PTO only). | Totals and tiles follow this filter. |
| Resource (search) | Type part of a name to narrow every table, tile and chart on the tab. | When the search leaves one person, the charts switch to that person. |
| Resources (picker) | Tick or untick people in the practice. **Select all** / **Deselect all** for the whole list. | Seven people are ticked by default; tick others to add them. |

A request is included when any of its days fall inside the chosen dates. Days, hours and totals count only the days that fall inside the dates, not the whole request.

**Sorting:** click any column heading in a request table to sort by it; click again to reverse. By default the newest dates are at the top.

**Drill-down:** click a resource's name in a summary table to open their individual request list. Click the name again, or **Close**, to go back to everyone.

## 4. The PTO tab

![PTO tab](../assets/screenshots/pto-summary.png)

PTO comes from weekly timecards on the **Paid Time Off** project in Salesforce, plus PTO scheduled in **Resource Planner**. One day of leave is counted as 8 hours.

### PTO summary by resource

One row per person for the chosen dates. Click a name to open their requests.

| Column | Meaning |
| --- | --- |
| PTO / Sick leave / Other leave (days) | Days by leave type, from the milestone on each timecard. Other covers types such as Sabbatical. |
| Total days | All leave days logged on timecards. |
| Timecards | Number of weekly PTO timecards. |
| Pending approval | Timecards submitted and waiting for a decision. |
| Planned, not in timecard (days) | PTO scheduled in Resource Planner that nobody has logged on a timecard yet. |
| PTO set up (days) | Days put into Resource Planner with "Setup PTO for Allocations". |
| Set up same day (days) / Same-day % | Days set up on or after the leave day itself (India time). Green below 5%, amber 5–15%, red above 15%. Rows with any same-day setup are highlighted. |

### Totals tiles

PTO requests, PTO days logged, PTO hours logged, Pending approval, Planned not in timecard, Resources on PTO, and an **Applied same day** ring. In the ring, the small coloured segment is the same-day share and the dark green part is leave set up in advance.

### PTOs trend chart

Columns show PTO days per week (or per month when the range is longer than 26 weeks), stacked by Approved, Pending approval and Planned. The line joins each period's total, and the tallest column is marked **Peak**. Not-submitted and rejected timecards are left out of the chart. Narrow the Resource search to one person to see just their trend.

### One person's PTO (after clicking a name)

![One person's PTO: trend, timecards and Resource Planner setup](../assets/screenshots/pto-requests.png)

**PTO set up in Resource Planner** lists each Setup PTO for Allocations entry: PTO dates, days, set up on, notice, and set up by. Rows set up on or after the leave day are marked Same day.

**PTO requests** lists one row per weekly timecard:

| Column | Meaning |
| --- | --- |
| Leave type | PTO, Sick Leave, or another milestone; Planned (Resource Planner) for planned-only rows. |
| PTO dates / Days / Hours | Only the days inside the chosen dates. |
| Applied on | When the timecard was created (India time). |
| Submitted on | When it was sent for approval. |
| Timecard status | Approved, Pending, Rejected, Not submitted (saved but not sent), or Planned, not in timecard. |
| In Resource Planner | Yes, Partly or No: whether the same PTO is scheduled there. |
| Approved on / Approved by | From the approval history: who actually approved or rejected, and when. |
| Approver | Who the timecard is assigned to for approval. |
| Timecard / Notes | Timecard number and the notes on it. |

### Common tasks

1. **See who is off next week:** PTO tab → Quick range **This week** (or pick the week) → Status **All statuses** → read the summary table.
2. **Chase pending approvals:** Status **Pending approval** → the request list shows each timecard and its Approver.
3. **Find PTO not logged on timecards:** Status **Planned, not in timecard (PTO)**.
4. **Check late leave setup:** sort the summary by Same-day % and open anyone shown in red.

## 5. The WFH tab

![WFH tab](../assets/screenshots/wfh-tab.png)

WFH comes from WFH requests in Salesforce (the Request object). Requests marked Archive/Delete and inactive resources are always left out.

### WFH summary by resource

One row per person with their WFH days in the chosen dates. Click a name to open their requests.

| Column | Meaning |
| --- | --- |
| Approved / Pending approval / Not submitted (days) | WFH days by status. Rejected requests are not counted. |
| Total WFH days | The three statuses added together. |
| Requests | Number of WFH requests. |
| Same-day (days) / Same-day % | WFH days requested on or after that day (India time). Green below 5%, amber 5–15%, red above 15%. |
| Quota (20 days) | Days used against the 20-day quota for 1 Sep–31 Dec 2026. Rows turn red when the total reaches 20. |

The quota column always measures September–December 2026, whatever dates you pick. The 2027 quota will be announced in January 2027; until then the tracker does not show one for 2027.

### WFH requests by status

Tiles for **Approved** and **Pending approval** show the count, the share of all requests as a bar, and the days. The **Applied same day** ring shows the share of WFH days raised on or after the day itself. These follow the Resource search, so you can see one person's split.

### One person's WFH (after clicking a name)

Requests are grouped into four tables: **Approved**, **Pending approval**, **Not submitted** and **Rejected**. Each has the same columns:

| Column | Meaning |
| --- | --- |
| Request | Request number in Salesforce. |
| Applied on | When the request was created (India time). |
| WFH start / WFH end / Days | Dates and number of WFH days on the request. |
| Approved on / Approved by | From the approval history. |
| Assigned to | Who the request is currently with. |
| Manager | The manager named on the request. |
| Reason | The description entered with the request. |

When you look at one person, their requests read oldest to newest unless you click a column to sort.

### Common tasks

1. **Check who is near the quota:** WFH tab → leave dates at Sep–Dec 2026 → sort by Total WFH days or look for red rows.
2. **See today's WFH:** Quick range **Today** → Status **Approved**.
3. **Find requests stuck with an approver:** Status **Pending approval** → open the person → read Assigned to.

## 6. The Heat map tab

![Heat map](../assets/screenshots/heat-map.png)

The Heat map compares WFH and PTO across all five teams at once. It ignores the practice, status and resource filters; it has its own **Year**, **Month** and **Week** pickers.

1. Pick a **Year** (2024–2027).
2. Pick a **Month**, or **All months** for the whole year. It opens on the current month.
3. Optionally pick a **Week** of that month: Week 1 is days 1–7, Week 2 days 8–14, Week 3 days 15–21, Week 4 days 22–28, Week 5 the 29th to month end. These are calendar-day weeks, not the Sunday–Saturday weeks used on the PTO and WFH tabs.

Each team gets one box, split into WFH and PTO. A box's size follows its number of days. Its colour shows the range the days fall in: 0–10, then every 5 days (10–15, 15–20 …), shaded from green to dark red, up to 12 ranges. The key under the map lists the ranges. A team with no days keeps a thin box so it stays visible. Point at a box to see its exact number. The line above the map gives the total WFH and PTO days across the five teams.

Counting rules differ slightly from the other tabs:

- **WFH** counts every Monday–Friday of each request, leaving out rejected, archived or deleted requests.
- **PTO** counts approved and submitted timecards only, at 8 hours a day. Saved and rejected timecards, and PTO only planned in Resource Planner, are left out.
- Active resources only, all members of each team (not just the people ticked under Resources).

## 7. FAQs and troubleshooting

| You see | Why | What to do |
| --- | --- | --- |
| "Connect" or "Allow" instead of numbers | The Salesforce connector is not connected, or was declined for this tracker. | Connect it under Settings → Connectors and allow it when asked. |
| A dash (—) where a number should be | Data is still loading, or the query failed. | Wait a few seconds. If it stays, reopen the page; if it still fails, report it with the section name. |
| Someone is missing | They are not ticked under Resources, are inactive in Salesforce, belong to another practice, or have nothing in the chosen dates. | Tick them under Resources and check Practice and dates. |
| Numbers differ from a colleague's view | Each person sees records their own Salesforce access allows. | Compare with the same filters; differences are usually access. |
| A timecard shows "Not submitted" | It is saved in Salesforce but not sent for approval. | Ask the resource to submit it. |
| PTO shows "In Resource Planner: No" | The leave is on a timecard but was never set up in Resource Planner. | Ask for "Setup PTO for Allocations" to be done. |
| Heat map totals differ from the PTO tab | The Heat map counts approved and submitted timecards only, for the whole team, by calendar-day weeks. | Expected; see section 6. |
| A large range loads slowly or looks cut short | Each query returns at most 2,000 records. | Narrow the dates or pick a single week. |

**Is any data stored by the tracker?** No. Nothing from Salesforce is saved in the tracker; it is read fresh each time you open the page. Only your filter choices are remembered.

**Can I change or approve a request here?** No. The tracker only reads. Make changes in Salesforce and reopen the page to see them.

**Why is a date one day off from Salesforce?** "Applied on" and same-day checks use India time (UTC+5:30), so a request created late at night elsewhere can fall on the next day.

**Who do I contact?** For access to Salesforce records, contact your Salesforce administrator. For changes to the tracker itself, contact the tracker owner.
