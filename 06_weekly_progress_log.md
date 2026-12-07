# Weekly Progress Log

## Week 1 — Research Question, Data Sourcing & Engineering BOQ
- **Attendees:** Abid Hussain (Group Lead), Muhammad Hussain Rizvi (Data Lead), Abdul Rehman Khalid (Analysis Lead), Sulaymaan Adnan (Story Lead), Abdullah Imran Lohya (Story Lead)
- **Completed:**
  - Confirmed project title and research question comparing the cheapest and most expensive urban centers in Pakistan for building a standard house grey structure.
  - Downloaded and compiled six months (June–November 2026) of PBS *Urban Inter-City Consumer Prices of Construction and Energy Items* into `raw data.xlsx` (`210 × 16`).
  - Verified the standard 5-marla single-story grey structure Bill of Quantities from Bashir & Naz (*JEAS*, 2024, p. 5).
- **Decisions:**
  - Focus on core structural materials (bricks, bajri, black pit sand, cement, and 1/2" 40-grade steel bars) so all cities are evaluated on an identical physical specification.

## Week 2 — Data Cleaning, Cost Calculation & Visualizations
- **Attendees:** Abid Hussain (Group Lead), Muhammad Hussain Rizvi (Data Lead), Abdul Rehman Khalid (Analysis Lead), Sulaymaan Adnan (Story Lead), Abdullah Imran Lohya (Story Lead)
- **Completed:**
  - Standardized `"-"` placeholders to `NaN` and cast numeric columns across all 35 cities, exporting `Cleaned Data.xlsx` (`210 × 9`).
  - Calculated 6-month average 5-marla material costs across the 31 urban centers with complete brick and sand data (`city_material_costs.csv`), finding **Nawabshah (PKR 2,365,299)** cheapest and **Islamabad (PKR 3,654,195)** most expensive (**PKR 1,288,896** gap).
  - Generated the city comparison charts (`all_cities_gap_chart.png` and `least_most_gap_chart.png`) in `ICA _Project.ipynb`.
- **Decisions:**
  - Keep `ICA _Project.ipynb` frozen once verified so all documentation and poster numbers match the exact notebook outputs.

## Week 3 — Documentation & A1 Poster Finalization
- **Attendees:** Abid Hussain (Group Lead), Muhammad Hussain Rizvi (Data Lead), Abdul Rehman Khalid (Analysis Lead), Sulaymaan Adnan (Story Lead), Abdullah Imran Lohya (Story Lead)
- **Completed:**
  - Finalized `README.md`, `01_project_charter.md`–`08_presentation_plan.md`, and the A1 print-ready poster (`poster.pdf`) featuring our repository charts.
  - Held a full-group code and chart walkthrough so all five members can explain every step during Q&A.

### Final Task Status
| Deliverable | Lead Owner(s) | Status |
|---|---|---|
| Raw data compilation & `Cleaned Data.xlsx` | Muhammad Hussain Rizvi (Data Lead) | Complete |
| Gap calculation and charts | Abdul Rehman Khalid (Analysis Lead) | Complete |
| Project documentation (`01`–`08`, `README.md`) & `poster.pdf` | Sulaymaan Adnan & Abdullah Imran Lohya (Story Leads) | Complete |
| End-to-end verification & submission packaging | Abid Hussain (Group Lead) | Complete |