# retail-hr-dashboard
# Mizan Retail: HR & Payroll Analytics Dashboard

A three-page Power BI dashboard on payroll, leave and workforce operations at **Mizan Retail LLC**, a fictional UAE grocery chain with stores, distribution centres and a head office. It covers **January to June 2024**.

Final project for *Data Visualization & Dashboard Design*, Tunis Business School, 2026–2027.

## Audience

The VP of Human Resources and the Head of Retail & Supply Chain Operations, who oversee store and distribution-centre staffing, overtime budgets, leave approval and exit payouts.

## Business questions

1. **Payroll and overtime:** where is payroll cost growing across cost centres and periods, and is overtime driving that growth?
2. **Leave and approval:** which teams and cost centres lose the most calendar days to leave, and where is approval slow?
3. **Headcount, attrition and settlements:** where are we losing employees, and what do exits cost in gratuity and leave encashment?

## Dashboard pages

| Page | Preview |
|---|---|
| Payroll & Overtime | ![Payroll and overtime](<img width="867" height="482" alt="page1_payroll" src="https://github.com/user-attachments/assets/48b3f2e0-d64e-4baf-86c1-9b5b1aeff2cd" />
) |
| Leave & Approval | ![Leave and approval](<img width="869" height="483" alt="page2_leave" src="https://github.com/user-attachments/assets/3957f3e6-4c8d-4c79-b9e4-0e2614ebec60" />
) |
| Headcount, Attrition & Settlements | ![Headcount, attrition and settlements](<img width="865" height="484" alt="page3_headcount" src="https://github.com/user-attachments/assets/bbcb6a16-02d6-4fdb-8c99-429c78e4fd8d" />
) |

## Key findings

- **Payroll:** total net pay is **$8.77M** over six months, stable at about $1.4–1.5M a month (-0.32% in June versus May). Overtime cost is **$397.98K** (59K hours), peaking in May.
- **Leave:** **8,331** leave days, of which 7,422 are annual leave. **51.48%** of requests were approved after the leave had started (almost all of them sick leave), while only **0.27%** took longer than the 3-day target.
- **Attrition:** **494** active employees at the end of June, **58** exits (**11.91%** attrition for the six months) and **$97.28K** paid in gratuity and leave encashment, mostly in stores.

### Recommendations

1. Review overtime rostering around peak months in the highest-cost regions.
2. Require pre-approval of planned leave and plan cover for the grades that take the most days.
3. Run retention and exit-cost reviews in stores, and investigate attrition in Supply chain.

## Data

- **Source:** findi360 HR payroll analytics dataset on Kaggle (synthetic, anonymised): <https://www.kaggle.com/datasets/findi360/hr-payroll-analytics-datasetpower-bi-excel>
- **Licence:** CC BY 4.0. Credit: findi360.
- **Tables used:** `FactPayslip` (2,999 rows), `FactLeave` (742), `DimEmployee` (553), `DimCostCentre` (47), `DimDate` (182 days).
- The raw CSV files are not included in this repository. Download them from the link above.
- `EmployeeName` was removed during preparation, so no personal identifiers are used.

## What we did

- **Data preparation (Power Query):** profiled all tables on the full data set, documented every data-quality problem and its fix, and kept every applied step.
- **Model:** two fact tables and four dimensions with one-to-many relationships, a marked date table, and 13 DAX measures, each checked against a known total.
- **Design:** one layout across the three pages: KPI cards with comparisons, two or three charts, and Insight and Action boxes.

The full write-up, including the data-quality findings, relationships, measures and design decisions, is in [`docs/Process_Document.pdf`](docs/Process_Document.pdf). The presentation is in [`docs/Final_Presentation.pdf`](docs/Final_Presentation.pdf).



## Limitations

- The dataset has no budget or target column, so comparisons use the previous month and a 3-day approval target.
- Only January to June 2024 is available, so there is no year-over-year comparison.
- Three stores opened after the sample period and have no payroll in it.

