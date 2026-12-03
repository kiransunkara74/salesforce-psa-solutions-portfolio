# PTO & WFH Tracker

> One live view of who is on leave or working from home, whether it is approved, and whether it was requested in time — across five delivery practices, straight from Salesforce PSA.

![Status](https://img.shields.io/badge/status-in%20production-2ea44f) ![Platform](https://img.shields.io/badge/platform-Claude%20Dashboard-8a63d2) ![Source](https://img.shields.io/badge/data-Salesforce%20PSA-00a1e0) ![Access](https://img.shields.io/badge/access-read--only-lightgrey)

![PTO tab: summary by resource and totals](assets/screenshots/pto-summary.png)

## The problem

Leave and WFH data lived in three places in Salesforce PSA — weekly PTO timecards, Resource Planner schedules, and a custom WFH request object — each with its own status and approval history. Managers had no single view of approvals, no running count against the 20-day WFH quota, no measure of same-day requests, and no way to spot PTO that was logged but never planned (or planned but never logged).

## The solution

A read-only dashboard that runs **10 live SOQL queries** through each viewer's own Salesforce connection, applies the business rules in transparent calculations, and presents three views:

| View | Highlights |
| --- | --- |
| **PTO** | Per-resource summary by leave type · approval status, approver and dates · Resource Planner vs timecard reconciliation · same-day setup rate · weekly trend with peak |
| **WFH** | Per-resource summary by status · 20-day quota tracking with red flags · same-day request rate · drill-down by status |
| **Heat map** | WFH and PTO days for all five teams by year, month and week |

## Architecture

```mermaid
flowchart TD
    SF[("Salesforce PSA<br/>timecards · assignments · schedules<br/>schedule exceptions · WFH requests · approvals")]
    CN["Salesforce MCP connector<br/>soqlQuery · each viewer's own login"]
    DS["10 datasets<br/>read-only SOQL · max 2,000 rows"]
    LD["Loaders<br/>flatten Salesforce records"]
    CA["Calcs<br/>8-hour day · India time · status mapping · same-day · quota"]
    PG["Page<br/>PTO · WFH · Heat map"]
    PR["Saved filters<br/>practice · dates · status · people"]
    SF --> CN --> DS --> LD --> CA --> PG
    PG -- filter change --> PR -- re-runs queries --> DS
```

## Key design decisions

- **Live and read-only** — no exports or copies; Salesforce stays the single source of truth.
- **Each viewer's own access** — Salesforce sharing rules apply per person; no shared credentials.
- **Transparent logic** — every number traces to its query, and the calculation code is visible to readers.
- **Validated inputs** — practice values from a fixed list and strictly formatted dates; nothing else reaches SOQL.

## Screenshots

*Names, approvers and company branding are replaced with placeholders.*

| | |
| --- | --- |
| **PTO tab** — summary by resource, leave types, same-day rate | **PTO drill-down** — weekly trend, timecards, approvals and Resource Planner setup |
| ![PTO summary](assets/screenshots/pto-summary.png) | ![PTO requests](assets/screenshots/pto-requests.png) |
| **WFH tab** — status split, 20-day quota, same-day requests | **Heat map** — WFH and PTO days across five teams |
| ![WFH tab](assets/screenshots/wfh-tab.png) | ![Heat map](assets/screenshots/heat-map.png) |

## Documentation

1. [Application User Guide](docs/01-application-user-guide.md) · [PDF](docs/01-application-user-guide.pdf)
2. [Technical Design & Developer Guide](docs/02-technical-design-developer-guide.md) · [PDF](docs/02-technical-design-developer-guide.pdf)
3. [Application Design & Development Document](docs/03-application-design-development-document.md) · [PDF](docs/03-application-design-development-document.pdf)

## Source

[`src/`](src/) holds a sanitised copy of the dashboard: the page (`index.html` — HTML, CSS and JavaScript using d3 v7 and the Claude dashboard API), the 10 SOQL dataset definitions, and default settings. Branding, employee names and record Ids are replaced with placeholders. The page runs only inside a Claude Dashboard artifact with a Salesforce connector.

## Tech stack

Salesforce PSA (Certinia) · SOQL · Claude Dashboard artifact · JavaScript · d3.js · HTML/CSS
