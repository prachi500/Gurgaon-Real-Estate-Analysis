> **A Python-based Data Analysis project that explores the Gurgaon Real Estate market through data cleaning, exploratory data analysis (EDA), visualization, and business insights using Pandas, NumPy, Matplotlib, and Jupyter Notebook.**

## Data Cleaning Steps
- Removed duplicate rows
- Cleaned column names (lowercase, underscores)
- Converted price, area, and rate_per_sqft to numeric format
- Standardized categorical columns (status, RERA approval)

## Business Questions Answered
1. Which is the costliest flat in the dataset?
2. Which locality has the highest average price?
3. Which locality has the highest rate per square foot?
4. Do ready-to-move properties cost more than under-construction ones?
5. Do RERA-approved properties command a price premium?
6. How does area impact property price?
7. Which BHK configuration is the most expensive on average?
8. Which property type is the costliest?
9. Do certain builders consistently price higher?
10. Are larger homes always more expensive per square foot?

## Key Insights

- The costliest property in the dataset is located in **Sector 42**, with a market price of **₹122.63 Cr**.
- **Baliawas** has the highest average property price at **₹58.33 Cr**.
- **Sector 42** has the highest average rate per square foot at **₹55,989.08/sqft**.
- **Ready-to-move properties** have a higher average price (**₹4.15 Cr**) than **under-construction properties** (**₹3.96 Cr**), indicating a slight price premium for completed homes.
- **Non-RERA-approved properties** have a slightly higher average price (**₹4.08 Cr**) than **RERA-approved properties** (**₹3.86 Cr**). This difference is likely influenced by property type and locality rather than RERA approval alone.
- The correlation between **property area and price** is **0.20**, indicating a weak positive relationship. Property size alone does not strongly determine property price.
- The analysis identified **114 BHK** as the highest-priced configuration by rate per square foot. This appears to be a **data quality issue or outlier**, suggesting that the BHK field requires further validation.
- **Villas** are the costliest property type, with an average rate of **₹17,740.21 per sqft**.
- Builder analysis indicates that **M3M** and **DLF** consistently maintain premium pricing with a large number of listings, while some builders with extremely high average rates have very few records and should be interpreted cautiously.
- The correlation between **property area and rate per square foot** is approximately **0.00**, indicating that larger properties are **not necessarily more expensive on a per-square-foot basis**.

## Visuals

![Area vs Price](images/area_vs_price_scatter.png)
![Area vs Rate per Sqft](images/area_and_rate_per_sqft_scatter.png)

## How to Run
1. Clone this repository
2. Install dependencies: `pip install -r requirements.txt`
3. Open the notebooks in VS Code or Jupyter and run the cells sequentially

## Author

**Prachi Soni**

GitHub: [prachi500](https://github.com/prachi500)