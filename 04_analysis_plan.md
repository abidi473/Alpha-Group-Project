# Analysis Plan

## Research Question
> Which urban center is the cheapest and which is the most expensive for the material required to build the grey structure of a standard house and how big is the gap?

## Planned Analytical Steps
1. Load `raw data.xlsx` with `pandas` and inspect shape (`210 × 16`), column headers, and data types across all 35 urban centers.
2. Replace `"-"` markers with `np.nan`, convert price columns to numeric types, filter to the 9 relevant columns, and export `Cleaned Data.xlsx` (`210 × 9`).
3. Group by `Names of Urban Centers` to compute 6-month mean unit prices and multiply by the standard 5-marla single-story Bill of Quantities (`50` × 1,000 bricks, `15` × 100 CFT bajri, `38.5` × 100 CFT sand, `525` cement bags, `3` tonnes iron bars).
4. Rank the 31 urban centers with complete brick and sand data from highest to lowest total material cost (`city_material_costs.csv`), compute national mean, median, and standard deviation, and identify the cheapest (**Nawabshah**) and most expensive (**Islamabad**) urban centers along with the exact rupee and percentage gap.
5. Visualize the full 31-city ranking and the cheapest-vs-most-expensive comparison, then document findings and limitations clearly.

## Interpretation Rules
- Stay focused on the group's descriptive comparison question without over-claiming causal drivers or running unsupported predictive models.
- Report figures consistently in exact PKR (`PKR 2,365,299` and `PKR 3,654,195`) and PKR millions (`PKR 2.37M` and `PKR 3.65M`).
- State explicitly that totals cover **grey-structure core materials only** (excluding finishing items, labor wages, and land cost).