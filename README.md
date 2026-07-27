# Mumbai City Real Estate Market Analysis — Demand, Delay & Risk Dashboard

An interactive Tableau dashboard analyzing 1,135+ RERA-registered real estate projects across Mumbai City district, uncovering where genuine buyer demand exists, which areas have the most project delays, and where legal/complaint risk is concentrated.

---

## Project Overview

Most student real estate/business dashboards stop at "here are some charts." This project instead asks three specific, decision-relevant questions a real analyst or investor would actually care about:

1. **Where is buyer demand strongest?** — measured by booking rate (units sold ÷ units available), not just raw project count.
2. **Where do builders most often miss their promised deadlines?** — flagged using revised/extended completion dates.
3. **Where is legal and complaint risk concentrated?** — using registered complaints and legal case counts per project/promoter.

The goal was to move beyond "visualizing data" into "answering a real question a decision-maker would ask."

---

## Data Source

- **RERA (Real Estate Regulatory Authority) registered projects dataset** — Mumbai City district, sourced from MahaRERA public records (via Kaggle).
- Supplementary **pin code → area name mapping**, manually compiled and verified, to make locations interpretable (e.g. "Chembur" instead of "400075").

## Tools Used

- **Tableau Public** — dashboard design, calculated fields, interactivity
- **Excel** — initial data inspection and pin code mapping table

## Key Calculated Metrics

| Metric | Logic |
|---|---|
| **Booking %** | Booked apartments ÷ Total apartments × 100, per project |
| **Delay Flag** | Marked "Delayed" if a project has a revised or extended completion date on file |
| **Risk Score** | Sum of registered complaints + legal cases per project/promoter |

## Dashboard Structure

- **Project Type Overview** — market composition (Residential vs Commercial vs Industrial)
- **Top Areas by Booking Rate** — where demand is genuinely strongest
- **Delay Analysis by Area** — proportion of on-time vs delayed projects per locality
- **Risk Ranking** — promoters/areas with the highest concentration of complaints and legal cases

All charts are cross-filtered — clicking any area updates the rest of the dashboard.

## Key Insights

*(Fill in with your actual findings once the dashboard is finalized, e.g.)*
- Which areas combine high booking rates with low delay rates (the "healthiest" markets)
- Which areas show high project volume but weak booking rates (possible oversupply)
- Any promoters or areas with notably high risk scores worth flagging

## Limitations

- Location coordinates were missing for ~28% of projects, and complaint/case data was only available for a subset of records — noted transparently rather than papered over.
- Pin-code-to-area mapping is based on Indian postal zone boundaries and may group several neighborhoods under one postal division name.

## Author

Amey Padval — [LinkedIn](https://linkedin.com/in/ameypadval99)

