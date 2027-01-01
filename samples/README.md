# Sample LinkedIn exports

Made-up LinkedIn Campaign Manager exports for Brindlecrew, a fictional software company selling to trade businesses in the US, in a layout close to Campaign Manager's download (a few title lines, then the header row). No real company, person or account is in them.

| File | What it is | Dates |
|---|---|---|
| `linkedin/campaigns_2026-09-01_2026-11-26.csv` | Campaign results with objective, cost type, budget, spend, impressions, clicks, CTR, CPC, CPM, conversions and leads | 1 September to 26 November 2026 |
| `linkedin/ads_2026-09-01_2026-11-26.csv` | Ad results by campaign with spend, impressions, clicks, CTR, conversions, leads and video views | 1 September to 26 November 2026 |
| `linkedin/conversions.csv` | Conversion settings: type, enabled, attribution, click and view windows, campaigns attached | as of 26 November 2026 |
| `linkedin/demographics_2026-09-01_2026-11-26.csv` | Spend and results by job seniority, job title and company for two campaigns (estimates, so rows do not add up to the campaign totals) | 1 September to 26 November 2026 |

Three more folders belong to `linkedin-cost-per-lead-check`. What a good answer must find is in `tests/expected-answers.md`.

| Folder | What it is |
|---|---|
| `cost-per-lead-check/case/` | Brindlecrew: four lead campaigns with form opens, ads, seniority and CRM counts. Leads cost too much |
| `cost-per-lead-check/offer-or-form/` | Tallowmere Safety, made up: one demo campaign beside three checklist campaigns with forms of the same length, two of them with hardly any leads |
| `cost-per-lead-check/quiet/` | Oakmere Rota, made up: two campaigns that are near their target |

Try: "Audit my LinkedIn ads, the exports are in samples/linkedin/", "Where am I wasting money on LinkedIn?" "Is my LinkedIn conversion tracking right?" or "Here are the files in samples/cost-per-lead-check/case. Why do my leads cost too much?"
