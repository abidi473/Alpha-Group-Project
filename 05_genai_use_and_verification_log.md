# GenAI Use and Verification Log

## Team Disclosure
Our group used Generative AI (Gemini and ChatGPT) during the project for three specific support tasks: (1) locating a peer-reviewed engineering source for standard 5-marla house grey structure material quantities, (2) organizing the final report, project logs, and A1 poster layout around our verified Python notebook outputs. Every Python cell was executed locally on `raw data.xlsx`, and every number in our submission was verified directly against `Cleaned Data.xlsx` and `city_material_costs.csv`.

## Activity Record
| Date | Task | AI Assistance | Human Verification | Outcome |
|---|---|---|---|---|
| 2026-11-20 | Source standard 5-marla material quantities | Suggested academic engineering literature specifying standard 5-marla single-story grey structure BOQ quantities | **Abid Hussain** (Group Lead) and **Muhammad Hussain Rizvi** (Data Lead) researched trustworthy datasource to find the exact quantities (50,000 bricks, 3,850 CFT sand, 1,500 CFT bajri, 525 cement bags, 3 tonnes steel) | Accepted and cited in notebook and report |
| 2026-11-24 | Debug `"-"` string cleaning in `pandas` | Explained `.replace("-", np.nan)` with `pd.to_numeric(..., errors="coerce")` | **Muhammad Hussain Rizvi** (Data Lead) ran the code on `raw data.xlsx` and verified that all 35 cities were preserved in `Cleaned Data.xlsx` with numeric price types | Accepted after verification |
| 2026-12-03 | Vectorized BOQ calculation & city sorting | Explained `pandas` Series multiplication and `.sort_values(by="Total Material Cost")` | **Abdul Rehman Khalid** (Analysis Lead) cross-checked Nawabshah (`PKR 2,365,299`) and Islamabad (`PKR 3,654,195`) 
| 2026-12-07 | Draft A1 poster & `.md` project documentation | Structured the A1 poster (`poster.pdf`) and `.md` logs (`01`–`08`, `README.md`) and flagged a `23.65M` vs `2.37M` decimal typo in a draft note | **Sulaymaan Adnan**, **Abdullah Imran Lohya** (Story Leads), and **Abid Hussain** (Group Lead) checked every table and figure against `city_material_costs.csv` | Accepted after full team review |

## Verification Checklist
- [x] No personal or confidential data was entered into GenAI tools.
- [x] Engineering source quantities were verified directly in the cited *JEAS (2024)* paper.
- [x] All Python code in `ICA _Project.ipynb` was executed and understood by the team.
- [x] All numerical claims match `Cleaned Data.xlsx` and `city_material_costs.csv`.
- [x] GenAI assistance is transparently disclosed.
- [x] All five group members can explain the code, data cleaning, and results.