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
| **Booking** | Booked apartments ÷ Total apartments × 100, per project |
| **Possession delay** | Marked "Delayed" if a project has a revised or extended completion date on file |
| **Risk Score** | Sum of registered complaints + legal cases per project/promoter |

## Dashboard Structure

- **Project Type Overview** — market composition (Residential vs Commercial vs Industrial)
- **Top Areas by Booking Rate** — where demand is genuinely strongest
- **Delay Analysis by Area** — proportion of on-time vs delayed projects per locality
- **Risk Ranking** — promoters/areas with the highest concentration of complaints and legal cases

All charts are cross-filtered — clicking any area updates the rest of the dashboard.

## Key Insights

**Market composition:** Residential dominates the market at 77% of all registered projects (876 of 1,135), with Commercial (41), Mixed-use (20), and Industrial (3) making up a small remainder — confirming Mumbai City's real estate activity is overwhelmingly housing-driven.

**Strongest demand areas:** Chembur (pin 400075) leads with a ~81% average booking rate across 13 projects, and its delay rate is comparatively low (31%) — a rare combination suggesting genuinely healthy demand rather than distress-driven sales. Delisle Road/Lower Parel (400013) also stands out with a 60% booking rate, though it carries a notably high 73% delay rate — strong demand hasn't translated into on-time delivery there.

**Weakest demand areas:** Malabar Hill (400006) has the lowest average booking rate in the dataset at just 25%, followed by Grant Road (400007) at 33% and Kalbadevi (400002) at 40% — despite Grant Road having 31 projects, a large, active market. This suggests oversupply or pricing mismatch in some of South Mumbai's older, denser localities rather than a lack of construction activity.

**Delays are the norm, not the exception:** 58% of all projects in the dataset have needed a revised or extended completion date — meaning missed deadlines are more common than on-time delivery across Mumbai City as a whole. Areas like Andheri (400053) and pin 400021 show 100% delay rates among their tracked projects (small sample sizes, but a clear red flag).

**Risk is concentrated, not evenly spread:** Only 426 of 1,135 projects (37%) have any complaints or legal cases on record, and risk is heavily concentrated among a handful of large developers — Glider Buildcon Realtors, L&T Parel Project LLP, and Macrotech Developers (listed under two name variants) top the list with the highest combined complaint + legal case counts. Interestingly, several of these are large, established names — suggesting scale doesn't protect against buyer disputes.

**Practical takeaway:** The healthiest zones for a buyer or investor are ones combining high booking % with low delay rate (like Chembur) — areas with high booking but also high delay (like Delisle Road) indicate strong demand but risk on delivery timing, worth closer due diligence before purchase.

## Author

Amey Padval — [LinkedIn](https://linkedin.com/in/ameypadval99)

