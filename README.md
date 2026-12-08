# Operations Performance Hub

An interactive service-operations dashboard that shows how I design Power BI reporting: a star-schema data model, DAX measures, a SQL reporting layer and a refresh and handover plan.

**Live demo:** https://santanuroy807.github.io/operations-performance-hub

> All figures are synthetic and generated with a fixed random seed. The project describes no real company or customer.

## What it shows

- **KPI strip:** SLA met %, tickets closed, average resolution time and open backlog, each with a change against the previous month.
- **Trend chart:** 12 months of SLA, ticket volume or resolution time, with the 95% SLA target line.
- **Team table:** nine teams across three regions, sorted so the weakest SLA appears first, with a status flag and a 12-month sparkline.
- **Region filter:** one click re-filters every number and chart on the page.
- **How it is built:** tabs covering the data model, DAX measures, SQL view and refresh setup.

## Data model

Star schema with one fact table and four dimensions.

| Table | Purpose |
| --- | --- |
| `FactTickets` | One row per ticket: opened and closed times, resolution hours, SLA flag, backlog flag |
| `DimDate` | Calendar table for time intelligence |
| `DimTeam` | Team, manager and region link |
| `DimRegion` | Region and timezone |
| `DimPriority` | Priority and SLA target hours |

## Sample DAX

```dax
SLA Met % =
DIVIDE (
    CALCULATE ( [Tickets Closed], FactTickets[SLAMet] = TRUE () ),
    [Tickets Closed]
)

SLA Met % PM =
CALCULATE ( [SLA Met %], DATEADD ( DimDate[Date], -1, MONTH ) )
```

## Sample SQL

The reporting view calculates monthly SLA per team and the previous month's value with a window function. See the "SQL layer" tab in the demo for the full query.

## Production approach

- Incremental refresh on the fact table, with failure alerts to an owner mailbox
- Row-level security by region
- Power Query steps replacing manual copy-paste work
- Handover pack: data dictionary, measure catalogue, refresh runbook and a recorded walkthrough

## Tech

Power BI, DAX, SQL, Power Query. This web version is plain HTML, CSS and JavaScript with no dependencies, so it runs on any static host.

## About me

I'm Santanu Roy, a data analyst with 7+ years of experience in Power BI, SQL, MIS reporting and automation, available for freelance and subcontract projects.

- Email: santanuroy807@gmail.com
- GitHub: [santanuroy807](https://github.com/santanuroy807)
- LinkedIn: [add your LinkedIn URL]

## Files

- `index.html`: the complete dashboard, a single self-contained file
- `README.md`: this document
