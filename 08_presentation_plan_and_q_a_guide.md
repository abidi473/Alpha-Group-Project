# Presentation Plan (5-Minute Poster Walkthrough)

## Speaking Roles
* **Primary Presenter / Spokesperson:** Muhammad Hussain Rizvi (Data Lead)
* **Co-Presenters & Q&A Support:** Abid Hussain (Group Lead), Abdul Rehman Khalid (Analysis Lead), Sulaymaan Adnan (Story Lead), Abdullah Imran Lohya (Story Lead)

## 5-Minute Walkthrough Outline
1. **Hook & Research Question (45 sec):**
   * State the research question: *Which urban center is the cheapest and which is the most expensive for the material required to build the grey structure of a standard house and how big is the gap?*
   * Share the main answer immediately: **Nawabshah (PKR 2,365,299 / PKR 2.37M)** is the cheapest and **Islamabad (PKR 3,654,195 / PKR 3.65M)** is the most expensive—a regional gap of **PKR 1,288,896 (+54.5%)**.
2. **Data Source, 5-Marla Specification & Cleaning (75 sec):**
   * Explain the PBS dataset (`raw data.xlsx`, 35 cities × 6 months = 210 rows) and the standard 5-marla single-story house quantities from Bashir & Naz (*JEAS*, 2024): 50,000 bricks, 3,850 CFT black pit sand, 1,500 CFT bajri, 525 cement bags, and 3 tonnes steel bars.
   * Explain how `Cleaned Data.xlsx` keeps all 35 cities (`210 × 9`) with `"-"` converted to `NaN`, while **Turbat, Gawadar, and Khuzdar** (which quote cement blocks instead of clay bricks) and **Mirpukhas** (which lacks black pit sand prices) evaluate to `NaN` in `city_material_costs.csv`, leaving 31 cities in the numeric ranking.
3. **City Rankings & Chart Walkthrough (90 sec):**
   * Walk through `all_cities_gap_chart.png` and `least_most_gap_chart.png` displayed on the poster.
   * Point out the 31-city mean (**PKR 2.92M**) and median (**PKR 2.86M** in Sargodha), noting how interior Sindh cities cluster at the lower end while northern cities cluster at the top.
4. **Practical Takeaways & Limitations (60 sec):**
   * Note that builders and housing programs should budget using city-specific PBS retail prices rather than a single national figure.
   * The output only takes into account the prices of 31 cities and not everywhere of Pakistan. 
   * State clearly that totals cover grey-structure core materials only (excluding finishing items, labor wages, and plot land prices) and invite questions.

## Anticipated Instructor Q&A
**Q1: Does PKR 2.37M to PKR 3.65M include labor wages, tiles, paint, and plot price?**  
**A:** No. Those totals cover the five core structural materials for a 5-marla grey structure so every city is compared on an identical physical specification. Daily mason and unskilled labor rates are preserved in `Cleaned Data.xlsx` for reference, while finishing and land costs vary by neighborhood and design.

**Q2: What happened to Turbat, Gawadar, Khuzdar, and Mirpukhas in your notebook?**  
**A:** They were not dropped from `Cleaned Data.xlsx`—all 35 PBS cities are preserved there. Because Turbat, Gawadar, and Khuzdar quote cement blocks rather than clay bricks (`"-"` converted to `NaN`) and Mirpukhas has `NaN` for black pit sand, multiplying those prices by the 5-marla clay-brick quantities naturally yields `NaN` in `city_material_costs.csv`, so the charts display the 31 cities with complete numeric totals.

**Q3: How did your group use GenAI, and can everyone explain the Python code?**  
**A:** We used Gemini and ChatGPT to locate the peer-reviewed 5-marla material quantities source, to find suitable python functions, and organize our documentation and poster around our verified notebook outputs.