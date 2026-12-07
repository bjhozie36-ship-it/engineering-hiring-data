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

Free weekly data on who is hiring software engineers: open roles, new roles in the last 7 days and published pay. It covers 360 tech companies and YC startups with open engineering roles. Built from public career pages (Greenhouse, Lever, Ashby, Workday and 9 other applicant tracking systems) by [Matrixx Hiring Signals](https://matrixx-hiring-signals.pages.dev/?utm_source=github&utm_medium=referral&utm_campaign=dataset). Updated every Monday.

## This week (2026-12-07)

| Metric | Value |
|---|---|
| Open engineering roles | 6,112 |
| New roles, last 7 days | 371 |
| Companies hiring this week | 104 |
| Roles open 30+ days | 3,137 |
| Roles open 90+ days | 1,133 |
| Median published pay | $227k |

### Startups opening the most engineering roles

| Startup | New roles | Open roles |
|---|---:|---:|
| [Astro Mechanica](https://matrixx-hiring-signals.pages.dev/companies/astro-mechanica/?utm_source=github&utm_medium=referral&utm_campaign=dataset) | 7 | 11 |
| [Vetcove](https://matrixx-hiring-signals.pages.dev/companies/vetcove/?utm_source=github&utm_medium=referral&utm_campaign=dataset) | 5 | 7 |
| [Slash](https://matrixx-hiring-signals.pages.dev/companies/slash/?utm_source=github&utm_medium=referral&utm_campaign=dataset) | 4 | 8 |
| [Method Financial](https://matrixx-hiring-signals.pages.dev/companies/method-financial/?utm_source=github&utm_medium=referral&utm_campaign=dataset) | 4 | 4 |
| [Alpaca](https://matrixx-hiring-signals.pages.dev/companies/alpaca/?utm_source=github&utm_medium=referral&utm_campaign=dataset) | 2 | 33 |
| [AssemblyAI](https://matrixx-hiring-signals.pages.dev/companies/assemblyai/?utm_source=github&utm_medium=referral&utm_campaign=dataset) | 2 | 9 |
| [Checkr](https://matrixx-hiring-signals.pages.dev/companies/checkr/?utm_source=github&utm_medium=referral&utm_campaign=dataset) | 2 | 8 |
| [Multiply Labs](https://matrixx-hiring-signals.pages.dev/companies/multiply-labs/?utm_source=github&utm_medium=referral&utm_campaign=dataset) | 2 | 7 |
| [Glimpse](https://matrixx-hiring-signals.pages.dev/companies/glimpse/?utm_source=github&utm_medium=referral&utm_campaign=dataset) | 2 | 4 |
| [Finni Health](https://matrixx-hiring-signals.pages.dev/companies/finni-health/?utm_source=github&utm_medium=referral&utm_campaign=dataset) | 2 | 2 |

### Median pay by role family

| Role family | Median | Published ranges |
|---|---:|---:|
| Infra / platform / SRE | $214k | 729 |
| ML / AI | $260k | 655 |
| Engineering management | $271k | 257 |
| Security | $230k | 253 |
| Backend | $216k | 250 |
| Full-stack | $210k | 168 |
| Data | $223k | 168 |
| Mobile | $239k | 70 |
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
