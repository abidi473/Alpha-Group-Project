# Project Charter

## Team and Project
- **Project Title:** Pakistani Housing Market: Cheapest vs Most Expensive Urban Centre for Building The Grey Structure Of a Standard House
- **Course:** Introduction to Computer Applications — Python Data Analytics
- **Team Members:**
  - **Abid Hussain (ERP: 37367)** — Group Lead
  - **Muhammad Hussain Rizvi (ERP: 36157)** — Data Lead & Spokesperson
  - **Abdul Rehman Khalid (ERP: 37290)** — Analysis Lead
  - **Sulaymaan Adnan (ERP: 36111)** — Story Lead
  - **Abdullah Imran Lohya (ERP: 36548)** — Story Lead

## Problem and Research Question
Residential construction budgets across Pakistan are frequently estimated using informal rules of thumb rather than official city-level retail price statistics. Because structural materials represent a major upfront cost of building a house, regional price differences directly affect household housing affordability. Our research question is:

> Which urban center is the cheapest and which is the most expensive for the material required to build the grey structure of a standard house and how big is the gap?

## Objectives
1. Load and inspect the multi-month Pakistan Bureau of Statistics (PBS) construction price dataset (`raw data.xlsx`, 210 rows × 16 columns across 35 urban centers) in Python using `pandas`.
2. Standardize non-numeric missing markers (`"-"`), cast price columns to numeric types, and export the cleaned dataset (`Cleaned Data.xlsx`).
3. Apply a peer-reviewed engineering Bill of Quantities (BOQ) for a standard **5-marla (1,361.25 sq. ft.)** single-story house grey structure to calculate average material costs by urban center.
4. Identify the cheapest and most expensive urban centers, quantify the exact rupee and percentage gap, and visualize the comparison clearly.
5. Document data sources, GenAI assistance, and analytical limitations transparently.

## Scope
**Included:**  
- Six months of PBS retail price observations (**June 2026 – November 2026**) across **35 urban centers** in `Cleaned Data.xlsx` (with 31 centers having complete clay-brick and sand series for the 5-marla grey structure calculation).  
- Five core structural materials required for a 5-marla single-story grey structure: new first-class clay bricks, bajri (rata), black pit sand, local cement (50 kg bag), and 1/2" 40-grade M.S. iron bars, alongside daily mason and unskilled labor wage reference columns.  
- Descriptive city rankings, cheapest-vs-most-expensive gap measurement, and clear visualizations.

**Excluded:**  
- Finishing materials (tiles, synthetic enamel paint, woodwork, electrical/plumbing fixtures), plot land acquisition costs, and municipal approval fees.  
- In-depth econometric attribution or multi-year forecasting beyond the core research question.

## Team Responsibilities
| Role | Member (ERP) | Core Focus |
|---|---|---|
| Group Lead | Abid Hussain (37367) | Overall coordination, milestone tracking, verification of deliverables |
| Data Lead & Spokesperson | Muhammad Hussain Rizvi (36157) | Dataset audit, cleaning rules, quality log, primary presentation delivery |
| Analysis Lead | Abdul Rehman Khalid (37290) | BOQ cost calculations, descriptive summary, chart generation |
| Story Lead | Sulaymaan Adnan (36111) | Narrative structure, key findings synthesis, poster layout & clarity |
| Story Lead | Abdullah Imran Lohya (36548) | Report drafting, limitations framing, Q&A preparation |

All members reviewed the code, verified numerical claims against the Excel/CSV outputs, and can explain every step of the workflow.

## Milestones
| Stage | Milestone | Completion Evidence |
|---|---|---|
| 1 | Question, scope & data audit | `01_project_charter.md`, `02_data_source_and_dictionary.md`, `03_data_quality_log.md` |
| 2 | Cleaning, BOQ calculation & charts | `ICA _Project.ipynb`, `Cleaned Data.xlsx`, `city_material_costs.csv`, chart exports |
| 3 | Final report, logs & A1 poster | `04_analysis_plan.md`–`08_presentation_plan.md`, `README.md`, `poster.pdf` |

## Success Criteria
- All reported figures match `ICA _Project.ipynb` and `city_material_costs.csv`.
- Charts and poster tables display explicit PKR units and legible labels.
- Findings answer the research question directly while stating limitations clearly.
- Every group member can explain the code, data cleaning decisions, and main findings.