# Data Quality Log

## Files Inspected
1. **Raw Dataset:** `raw data.xlsx` — **210 rows × 16 columns** (35 urban centers × 6 months).
2. **Cleaned Analytical Dataset:** `Cleaned Data.xlsx` — **210 rows × 9 columns** (all 35 urban centers retained with standardized `NaN` values and numeric price columns).
3. **City Cost Summary:** `city_material_costs.csv` — Aggregated 6-month average 5-marla grey structure material cost across the urban centers.

## Quality Checks and Results
| Check | Method / Rule | Result | Cleaning Decision |
|---|---|---|---|
| Row and column count | `df.shape` | Raw: `210 × 16`; Cleaned: `210 × 9` (all 35 cities retained) | Recorded |
| Non-numeric missing placeholders | Check `"-"` counts and column `dtypes` | `"-"` found in `Bricks` (18), `Cement Blocks` (108), `Sand` (6), and `Painter` (6) | Replaced all `"-"` with `np.nan` and converted price columns via `pd.to_numeric(..., errors="coerce")` |
| Scope column selection | Filter to core grey-structure materials + daily labor | Retained 9 columns (`Month`, `Names of Urban Centers`, 5 structural materials, 2 daily wage columns) | Dropped finishing, MEP, fuel, and `Cement Blocks` columns |
| Missing values in retained columns | `df.isna().sum()` | 18 missing brick values (**Turbat, Gawadar, Khuzdar**) and 6 missing sand values (**Mirpukhas**); 0 missing values across the other 31 cities | Kept all 35 cities in `Cleaned Data.xlsx`; omitted `NaN` totals when ranking the 31 complete clay-brick cities |
| Duplicate city-month rows | Check `(Month, Names of Urban Centers)` uniqueness | 210 unique city-month pairs (35 cities × 6 months each); 0 duplicates | No duplicate removal needed |
| Plausible price ranges | Check min/max bounds across non-null rows | Bricks: PKR 13,000–27,500; Sand: PKR 2,800–16,000; Bajri: PKR 4,500–20,000; Cement: PKR 1,430–1,650; Iron: PKR 228,000–255,000 | All values plausible |

## Cities with Missing Brick or Sand Quotes (4 of 35)
| City | Months Affected | Market Reporting Note |
|---|---|---|
| **Gawadar** | All 6 months (Jun–Nov 2026) | Clay bricks not quoted (`"-"`); local market uses cement blocks (`PKR 6,000 / 100 blocks`) |
| **Turbat** | All 6 months (Jun–Nov 2026) | Clay bricks not quoted (`"-"`); local market uses cement blocks (`PKR 6,000 / 100 blocks`) |
| **Khuzdar** | All 6 months (Jun–Nov 2026) | Clay bricks not quoted (`"-"`); local market uses cement blocks (`PKR 4,827 / 100 blocks`) |
| **Mirpukhas** | All 6 months (Jun–Nov 2026) | Black Pit Sand price missing (`"-"`) across all 6 monthly releases |

## Remaining Concerns
- Because Turbat, Gawadar, and Khuzdar rely on cement-block masonry rather than fired clay bricks, and Mirpukhas lacks black pit sand quotes, those four cities evaluate to `NaN` under the clay-brick 5-marla formula and are omitted from the 31-city ranking.
- PBS prices reflect average urban retail quotes; bulk developer discounts or outer-suburb haulage surcharges may alter actual site costs.