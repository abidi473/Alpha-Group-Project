# Final Report: Pakistani Housing Market: Cheapest vs Most Expensive Urban Centre for Building The Grey Structure Of a Standard House

**Course:** Introduction to Computer Applications — Python Data Analytics  
**Dataset:** Pakistan Bureau of Statistics (PBS) — *Urban Inter-City Consumer Prices of Construction and Energy Items* (`pbs.gov.pk`), June–November 2026  
**Team:** Abid Hussain (37367, Group Lead), Muhammad Hussain Rizvi (36157, Data Lead & Spokesperson), Abdul Rehman Khalid (37290, Analysis Lead), Sulaymaan Adnan (36111, Story Lead), Abdullah Imran Lohya (36548, Story Lead)

---

## 1. Executive Summary
Across 31 major Pakistani urban centers with complete Pakistan Bureau of Statistics (PBS) price series between **June and November 2026**, the core material cost required to construct the grey structure of a standard **5-marla (1,361.25 sq. ft.)** single-story house ranges from **PKR 2,365,299 (PKR 2.37 million)** in **Nawabshah** to **PKR 3,654,195 (PKR 3.65 million)** in **Islamabad**. The resulting regional gap of **PKR 1,288,896 (PKR 1.29 million)** means building the exact same structural shell costs **54.5% more** in Islamabad than in Nawabshah (or **35.3% less** in Nawabshah than in Islamabad).

---

## 2. Research Question & Engineering Specification
**Research Question:**  
> Which urban center is the cheapest and which is the most expensive for the material required to build the grey structure of a standard house and how big is the gap?

To compare every urban center on a consistent physical standard, we applied the peer-reviewed Bill of Quantities (BOQ) for a **5-marla (1,361.25 sq. ft. / 151.25 sq. yards)** single-story house grey structure from Bashir & Naz (*Journal of Engineering and Applied Sciences*, 2024, p. 5):
- **Bricks (New first class):** 50,000 units (`50 × 1,000`)
- **Sand (Black Pit, including plaster sand):** 3,850 CFT (`38.5 × 100 CFT`)
- **Bajri / Crush (Rata):** 1,500 CFT (`15 × 100 CFT`)
- **Cement (Local):** 525 bags (`50 kg` per bag)
- **Iron Bars (1/2" 40-grade M.S. bars):** 3 metric tonnes

---

## 3. Data & Cleaning Methodology
1. **Raw Ingestion:** Loaded `raw data.xlsx` (`210 rows × 16 columns`), covering 35 urban centers over six months (`June, 2026` through `November, 2026`).
2. **Type Standardization:** Converted string placeholders (`"-"`) to `np.nan`, cast price columns to numeric types, and exported `Cleaned Data.xlsx` (`210 rows × 9 columns`), retaining all 35 urban centers.
3. **Handling of Incomplete Markets:** Four urban centers—**Turbat, Gawadar, and Khuzdar** (which report cement blocks rather than clay bricks) and **Mirpukhas** (which lacks black pit sand prices)—contain `NaN` values in those columns and therefore evaluate to `NaN` in the clay-brick 5-marla calculation, leaving **31 urban centers** in the numerical ranking.

---

## 4. Findings: 31-City Cost Ranking & Regional Gap
- **Cheapest Urban Center (Minimum):** **Nawabshah** — **PKR 2,365,299** (PKR 2.37M)
- **Most Expensive Urban Center (Maximum):** **Islamabad** — **PKR 3,654,195** (PKR 3.65M)
- **Cost Gap (Max − Min):** **PKR 1,288,896** (PKR 1.29M; **+54.5%** above Nawabshah)
- **31-City Mean:** **PKR 2,922,268** (PKR 2.92M)
- **31-City Median:** **PKR 2,859,740** (Sargodha, Rank 16)
- **Standard Deviation:** **PKR 355,067**

| Rank | Urban Center | Avg Material Cost (PKR) | Rank | Urban Center | Avg Material Cost (PKR) |
|---:|---|---:|---:|---|---:|
| 1 | **Islamabad** | **3,654,195** | 17 | Multan | 2,857,680 |
| 2 | Rawalpindi | 3,618,673 | 18 | Loralai | 2,842,056 |
| 3 | Abbottabad | 3,592,076 | 19 | R. Y. Khan | 2,832,524 |
| 4 | Gujranwala | 3,422,728 | 20 | D. G. Khan | 2,790,525 |
| 5 | Lahore | 3,332,689 | 21 | Jhang | 2,724,625 |
| 6 | Sialkot | 3,239,750 | 22 | Quetta | 2,678,553 |
| 7 | Peshawar | 3,111,529 | 23 | Mianwali | 2,676,731 |
| 8 | Mingora | 3,095,324 | 24 | D. M. Jamali | 2,646,795 |
| 9 | Sahiwal | 3,081,129 | 25 | Sukkur | 2,571,573 |
| 10 | Bahawalpur | 3,070,581 | 26 | Bannu | 2,553,904 |
| 11 | Attock | 3,046,833 | 27 | D. I. Khan | 2,527,909 |
| 12 | Karachi | 3,045,746 | 28 | Larkana | 2,523,719 |
| 13 | Vehari | 3,033,545 | 29 | Hyderabad | 2,489,878 |
| 14 | Faisalabad | 3,030,154 | 30 | Dadu | 2,394,300 |
| 15 | Bahawalnagar | 2,879,539 | 31 | **Nawabshah** | **2,365,299** |
| 16 | Sargodha (Median) | 2,859,740 | — | **31-City Mean** | **2,922,268** |

**Key Observations:**
1. **Substantial Regional Spread:** Constructing the same 5-marla grey structure requires **PKR 1.29M** more in material outlays in Islamabad than in Nawabshah.
2. **Geographic Clustering:** The cheapest markets cluster in interior Sindh (**Nawabshah, Dadu, Hyderabad, Larkana, Sukkur**) and southern KP (**D. I. Khan, Bannu**), whereas the most expensive markets cluster in northern Punjab, KP, and the federal capital (**Islamabad, Rawalpindi, Abbottabad, Gujranwala, Lahore, Sialkot**).

---

## 5. Practical Takeaways
- **City-Specific Budgeting:** Prospective homeowners and contractors should budget using local PBS construction price bulletins rather than a single nationwide estimate.
- **Regional Housing Finance:** Housing finance programs and mortgage caps for 5-marla construction should account for regional material cost differences across cities.

---

## 6. Limitations
1. **Grey Structure Materials Only:** Totals measure the five core structural materials and exclude finishing items (tiles, paint, woodwork, MEP fixtures), mason/unskilled labor wages, and plot land prices.
2. **Four Cities Without Clay-Brick Totals:** All 35 cities are kept in `Cleaned Data.xlsx`, but Turbat, Gawadar, Khuzdar, and Mirpukhas do not produce a clay-brick material total due to missing brick or sand prices; block-based coastal Balochistan construction requires a separate BOQ specification.
3. **Retail vs. Bulk Developer Pricing:** PBS reports average urban retail market quotes, whereas bulk developer contracts or distant suburban sites may experience discounts or extra haulage fees.