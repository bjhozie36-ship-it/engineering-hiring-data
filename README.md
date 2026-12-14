---
license: cc-by-4.0
pretty_name: Weekly Engineering Hiring Data
tags:
- jobs
- hiring
- salaries
- recruiting
- startups
size_categories:
- n<1K
configs:
- config_name: companies
  data_files: data/companies-hiring.csv
- config_name: salaries
  data_files: data/salary-by-role-level.csv
- config_name: weekly_totals
  data_files: data/weekly-totals.csv
---

# Weekly engineering hiring data

Free weekly data on who is hiring software engineers: open roles, new roles in the last 7 days and published pay. It covers 358 tech companies and YC startups with open engineering roles. Built from public career pages (Greenhouse, Lever, Ashby, Workday and 9 other applicant tracking systems) by [Matrixx Hiring Signals](https://matrixx-hiring-signals.pages.dev/?utm_source=github&utm_medium=referral&utm_campaign=dataset). Updated every Monday.

## This week (2026-12-14)

| Metric | Value |
|---|---|
| Open engineering roles | 5,923 |
| New roles, last 7 days | 344 |
| Companies hiring this week | 90 |
| Roles open 30+ days | 3,089 |
| Roles open 90+ days | 1,117 |
| Median published pay | $227k |

### Startups opening the most engineering roles

| Startup | New roles | Open roles |
|---|---:|---:|
| [PointOne](https://matrixx-hiring-signals.pages.dev/companies/pointone/?utm_source=github&utm_medium=referral&utm_campaign=dataset) | 5 | 6 |
| [voize](https://matrixx-hiring-signals.pages.dev/companies/voize/?utm_source=github&utm_medium=referral&utm_campaign=dataset) | 4 | 11 |
| [Athelas](https://matrixx-hiring-signals.pages.dev/companies/athelas/?utm_source=github&utm_medium=referral&utm_campaign=dataset) | 3 | 26 |
| [Quindar](https://matrixx-hiring-signals.pages.dev/companies/quindar/?utm_source=github&utm_medium=referral&utm_campaign=dataset) | 3 | 12 |
| [Tennr](https://matrixx-hiring-signals.pages.dev/companies/tennr/?utm_source=github&utm_medium=referral&utm_campaign=dataset) | 3 | 12 |
| [Tamarind Bio](https://matrixx-hiring-signals.pages.dev/companies/tamarind-bio/?utm_source=github&utm_medium=referral&utm_campaign=dataset) | 3 | 4 |
| [FleetWorks](https://matrixx-hiring-signals.pages.dev/companies/fleetworks/?utm_source=github&utm_medium=referral&utm_campaign=dataset) | 3 | 3 |
| [ARQ](https://matrixx-hiring-signals.pages.dev/companies/arq/?utm_source=github&utm_medium=referral&utm_campaign=dataset) | 2 | 18 |
| [Checkr](https://matrixx-hiring-signals.pages.dev/companies/checkr/?utm_source=github&utm_medium=referral&utm_campaign=dataset) | 2 | 6 |
| [Datafold](https://matrixx-hiring-signals.pages.dev/companies/datafold/?utm_source=github&utm_medium=referral&utm_campaign=dataset) | 2 | 2 |

### Median pay by role family

| Role family | Median | Published ranges |
|---|---:|---:|
| Infra / platform / SRE | $214k | 724 |
| ML / AI | $260k | 638 |
| Engineering management | $271k | 260 |
| Security | $231k | 248 |
| Backend | $215k | 243 |
| Data | $225k | 164 |
| Full-stack | $210k | 153 |
| Mobile | $252k | 66 |
| Frontend | $220k | 53 |

## Files

| File | Contents |
|---|---|
| `data/weekly-totals.csv` | Headline totals, one row per week |
| `data/salary-by-role-level.csv` | 25th, 50th and 75th percentile pay by role family and seniority (cells with fewer than 3 ranges dropped) |
| `data/companies-hiring.csv` | Every company with open engineering roles: open roles, new this week, remote roles, median pay |

## Method

- Jobs are read from each company's own career page every day.
- Only software engineering roles are kept.
- "New" means posted in the last 7 days.
- Pay is the midpoint of the published range, converted to yearly USD.

Full method: https://matrixx-hiring-signals.pages.dev/methodology.html

## License and citation

CC BY 4.0. Credit "Matrixx Hiring Signals" with a link to https://matrixx-hiring-signals.pages.dev/data/.

Free tools on the same data:
- [Salary benchmark](https://matrixx-hiring-signals.pages.dev/tools/salary-benchmark/?utm_source=github&utm_medium=referral&utm_campaign=dataset)
- [Startups hiring engineers this week](https://matrixx-hiring-signals.pages.dev/startups-hiring-engineers-this-week/?utm_source=github&utm_medium=referral&utm_campaign=dataset)
- [Weekly insights](https://matrixx-hiring-signals.pages.dev/insights/?utm_source=github&utm_medium=referral&utm_campaign=dataset)
