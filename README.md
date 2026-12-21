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

Free weekly data on who is hiring software engineers: open roles, new roles in the last 7 days and published pay. It covers 352 tech companies and YC startups with open engineering roles. Built from public career pages (Greenhouse, Lever, Ashby, Workday and 9 other applicant tracking systems) by [Hiring Signals](https://matrixx-hiring-signals.pages.dev/?utm_source=github&utm_medium=referral&utm_campaign=dataset) from Torvus Labs. Updated every Monday.

## This week (2026-12-21)

| Metric | Value |
|---|---|
| Open engineering roles | 5,642 |
| New roles, last 7 days | 338 |
| Companies hiring this week | 99 |
| Roles open 30+ days | 3,055 |
| Roles open 90+ days | 1,130 |
| Median published pay | $230k |

### Startups opening the most engineering roles

| Startup | New roles | Open roles |
|---|---:|---:|
| [AssemblyAI](https://matrixx-hiring-signals.pages.dev/companies/assemblyai/?utm_source=github&utm_medium=referral&utm_campaign=dataset) | 4 | 12 |
| [Alpaca](https://matrixx-hiring-signals.pages.dev/companies/alpaca/?utm_source=github&utm_medium=referral&utm_campaign=dataset) | 3 | 34 |
| [HappyRobot](https://matrixx-hiring-signals.pages.dev/companies/happyrobot/?utm_source=github&utm_medium=referral&utm_campaign=dataset) | 3 | 23 |
| [Quindar](https://matrixx-hiring-signals.pages.dev/companies/quindar/?utm_source=github&utm_medium=referral&utm_campaign=dataset) | 3 | 11 |
| [Multiply Labs](https://matrixx-hiring-signals.pages.dev/companies/multiply-labs/?utm_source=github&utm_medium=referral&utm_campaign=dataset) | 3 | 10 |
| [Legora](https://matrixx-hiring-signals.pages.dev/companies/legora/?utm_source=github&utm_medium=referral&utm_campaign=dataset) | 2 | 44 |
| [Overview](https://matrixx-hiring-signals.pages.dev/companies/overview/?utm_source=github&utm_medium=referral&utm_campaign=dataset) | 2 | 26 |
| [May Mobility](https://matrixx-hiring-signals.pages.dev/companies/may-mobility/?utm_source=github&utm_medium=referral&utm_campaign=dataset) | 2 | 17 |
| [Tennr](https://matrixx-hiring-signals.pages.dev/companies/tennr/?utm_source=github&utm_medium=referral&utm_campaign=dataset) | 2 | 13 |
| [Outset](https://matrixx-hiring-signals.pages.dev/companies/outset/?utm_source=github&utm_medium=referral&utm_campaign=dataset) | 2 | 4 |

### Median pay by role family

| Role family | Median | Published ranges |
|---|---:|---:|
| Infra / platform / SRE | $215k | 707 |
| ML / AI | $263k | 632 |
| Engineering management | $271k | 251 |
| Security | $233k | 245 |
| Backend | $215k | 231 |
| Data | $226k | 155 |
| Full-stack | $211k | 144 |
| Mobile | $245k | 64 |
| Frontend | $215k | 45 |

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

CC BY 4.0. Credit "Hiring Signals by Torvus Labs" with a link to https://matrixx-hiring-signals.pages.dev/data/.

Free tools on the same data:
- [Salary benchmark](https://matrixx-hiring-signals.pages.dev/tools/salary-benchmark/?utm_source=github&utm_medium=referral&utm_campaign=dataset)
- [Startups hiring engineers this week](https://matrixx-hiring-signals.pages.dev/startups-hiring-engineers-this-week/?utm_source=github&utm_medium=referral&utm_campaign=dataset)
- [Weekly insights](https://matrixx-hiring-signals.pages.dev/insights/?utm_source=github&utm_medium=referral&utm_campaign=dataset)
