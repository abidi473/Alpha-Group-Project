# Data Source and Data Dictionary

## Dataset Provenance
- **Primary Price Dataset:** `raw data.xlsx` (sheet: `Combined Data`), compiled from **Pakistan Bureau of Statistics (PBS)** — *Urban Inter-City Consumer Prices of Construction and Energy Items* (`pbs.gov.pk`).
- **Temporal Coverage:** Six consecutive months — **June 2026, July 2026, August 2026, September 2026, October 2026, and November 2026**.
- **Spatial Coverage:** All **35 Pakistani urban centers** are retained in `Cleaned Data.xlsx` (210 rows × 9 columns), while 31 urban centers have complete clay-brick and black-pit-sand series to produce numeric 5-marla grey structure totals in `city_material_costs.csv`.
- **Engineering Quantities Source:** Standard material quantities for a **5-marla (1,361.25 sq. ft. / 151.25 sq. yards)** single-story house grey structure are sourced from:  
  
## Standard 5-Marla Grey Structure Bill of Quantities (BOQ)
| Material Input | PBS Column Name | Unit in PBS Bulletin | Standard 5-Marla Quantity | Multiplier Used in Notebook |
|---|---|---|---|---|
| New First-Class Clay Bricks | `Bricks (New first class) (1000)` | PKR per 1,000 bricks | 50,000 bricks | `50` |
| Bajri / Crush (Rata) | `Bajri (rata) (per truck) (100 CFT)` | PKR per 100 CFT truck | 1,500 CFT | `15` |
| Black Pit Sand (incl. plaster) | `Sand (Black Pit) (per truck) (100 CFT)` | PKR per 100 CFT truck | 3,850 CFT | `38.5` |
| Local Cement | `Cement (local) (50kg bag)` | PKR per 50 kg bag | 525 bags | `525` |
| Mild Steel Iron Bars | `Iron bars (1/2" 40 grade) (M.S. bars) (per tonne)` | PKR per metric tonne | 3 tonnes | `3` |

## Data Dictionary — `Cleaned Data.xlsx` (210 Rows × 9 Columns)
| Column Name | Description | Data Type | Unit / Allowed Values |
|---|---|---|---|
| `Month` | Month of PBS retail price collection | String (`object`) | `June, 2026` to `November, 2026` |
| `Names of Urban Centers` | Pakistani urban center surveyed by PBS | String (`object`) | 35 urban centers |
| `Bricks (New first class) (1000)` | Retail price of 1,000 first-class fired clay bricks (`NaN` where not quoted) | Float (`float64`) | PKR per 1,000 bricks |
| `Bajri (rata) (per truck) (100 CFT)` | Retail price of crushed stone aggregate (rata) | Float (`float64`) | PKR per 100 CFT |
| `Sand (Black Pit) (per truck) (100 CFT)` | Retail price of black pit sand (`NaN` where not quoted) | Float (`float64`) | PKR per 100 CFT |
| `Cement (local) (50kg bag)` | Retail price of a local 50 kg cement bag | Float (`float64`) | PKR per 50 kg bag |
| `Iron bars (1/2" 40 grade) (M.S. bars) (per tonne)` | Retail price of 1/2-inch 40-grade M.S. steel bars | Float (`float64`) | PKR per tonne |
| `Mason (raj) (per day)` | Prevailing daily wage rate for a skilled mason | Float (`float64`) | PKR per day |
| `Labour (unskilled) (per day)` | Prevailing daily wage rate for unskilled labor | Float (`float64`) | PKR per day |

## Additional Columns in `raw data.xlsx` (Not Used in Grey-Structure Material Cost)
- `Cement Blocks (6"x8"x12") (100)` — Quoted in coastal/arid Balochistan cities (Turbat, Gawadar, Khuzdar) where clay bricks are not reported (`"-"` in 108 of 210 rows).
- `Synthetic Enamel (ICI Balti) (3.64 ltr)`, `Painter (per day)`, `Plumber (per day)`, and `Electrician (per point)` — Finishing and MEP items excluded from grey-structure material scope.
- `Petrol Super (per ltr)` and `High Speed Diesel (per ltr)` — Energy items included in the PBS construction/energy bulletin.

## Data Privacy
All records represent aggregate city-level retail market prices and daily wage rates published by PBS; no personal or household data is included.