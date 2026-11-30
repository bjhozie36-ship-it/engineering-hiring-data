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

Free weekly data on who is hiring software engineers: open roles, new roles in the last 7 days and published pay. It covers 373 tech companies and YC startups with open engineering roles. Built from public career pages (Greenhouse, Lever, Ashby, Workday and 9 other applicant tracking systems) by [Matrixx Hiring Signals](https://matrixx-hiring-signals.pages.dev/?utm_source=github&utm_medium=referral&utm_campaign=dataset). Updated every Monday.

## This week (2026-11-30)

| Metric | Value |
|---|---|
| Open engineering roles | 6,238 |
| New roles, last 7 days | 245 |
| Companies hiring this week | 94 |
| Roles open 30+ days | 3,176 |
| Roles open 90+ days | 1,173 |
| Median published pay | $226k |

### Startups opening the most engineering roles

| Startup | New roles | Open roles |
|---|---:|---:|
| [ARQ](https://matrixx-hiring-signals.pages.dev/companies/arq/?utm_source=github&utm_medium=referral&utm_campaign=dataset) | 9 | 17 |
| [Metriport](https://matrixx-hiring-signals.pages.dev/companies/metriport/?utm_source=github&utm_medium=referral&utm_campaign=dataset) | 7 | 7 |
| [HappyRobot](https://matrixx-hiring-signals.pages.dev/companies/happyrobot/?utm_source=github&utm_medium=referral&utm_campaign=dataset) | 6 | 20 |
| [Speak](https://matrixx-hiring-signals.pages.dev/companies/speak/?utm_source=github&utm_medium=referral&utm_campaign=dataset) | 3 | 9 |
| [Prosper](https://matrixx-hiring-signals.pages.dev/companies/prosper/?utm_source=github&utm_medium=referral&utm_campaign=dataset) | 3 | 5 |
| [Bolna AI](https://matrixx-hiring-signals.pages.dev/companies/bolna-ai/?utm_source=github&utm_medium=referral&utm_campaign=dataset) | 3 | 3 |
| [voize](https://matrixx-hiring-signals.pages.dev/companies/voize/?utm_source=github&utm_medium=referral&utm_campaign=dataset) | 2 | 12 |
| [Checkr](https://matrixx-hiring-signals.pages.dev/companies/checkr/?utm_source=github&utm_medium=referral&utm_campaign=dataset) | 2 | 9 |
| [Quindar](https://matrixx-hiring-signals.pages.dev/companies/quindar/?utm_source=github&utm_medium=referral&utm_campaign=dataset) | 2 | 9 |
| [Tennr](https://matrixx-hiring-signals.pages.dev/companies/tennr/?utm_source=github&utm_medium=referral&utm_campaign=dataset) | 2 | 9 |

### Median pay by role family

| Role family | Median | Published ranges |
|---|---:|---:|
| Infra / platform / SRE | $215k | 747 |
| ML / AI | $258k | 679 |
| Backend | $216k | 275 |
| Security | $228k | 256 |
| Engineering management | $273k | 252 |
| Data | $217k | 178 |
| Full-stack | $210k | 172 |
| Mobile | $239k | 71 |
| Frontend | $216k | 58 |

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
