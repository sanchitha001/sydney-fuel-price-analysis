# Sydney Fuel Price Analysis (Jan to Nov 2026)

An Excel project analysing 11 months of NSW FuelCheck data to answer two questions:

1. **When was fuel cheapest in Sydney in 2026?**
2. **Which major brand is cheapest?**

![Summary dashboard](summary.png)

## Data

- **Source:** NSW Government FuelCheck monthly price history (Jan to Nov 2026)
- **Scope:** E10 and U91, Sydney metro postcodes 2000 to 2234
- **Size:** 206,464 price records after cleaning

## Tools

Microsoft Excel: Power Query, PivotTables, PivotCharts, formulas

## Process

1. **Combined** 11 monthly files into one table with Power Query (Append Queries).
2. **Cleaned** the data:
   - kept only E10 and U91, the two fuels most drivers buy
   - kept only Sydney postcodes (2000 to 2234)
   - removed rows with blank prices
   - added Date and Month columns for grouping
3. **Analysed** with PivotTables:
   - average price by month and fuel type
   - average price and record count by brand
4. **Checked sample size:** brands with fewer than 5,000 price records were excluded. For example, Westside looked cheapest (176.7c) but had only 24 records, so its average was not reliable.
5. **Visualised** the results:
   - a line chart of monthly prices
   - a column chart of each brand's price gap to the cheapest brand, starting the axis at 0 to avoid exaggerating small differences

## Key findings

1. **Prices swung 77c/L in 2026:** lowest in June (~161c), highest in October (~238c). That is about $38 on a 50L tank.
2. **Metro Fuel was the cheapest major brand** (190.6c/L). BP was the dearest at 202.7c/L, about 12c/L more, or roughly $6 per 50L tank.
3. **U91 cost only ~2c/L more than E10** on average, so the saving from choosing E10 is small.
4. **Only brands with 5,000+ records were compared**, so every average is backed by enough data.

## Files

| File | What it is |
|---|---|
| `fuel_tracker.xlsx` | The workbook: Summary dashboard, Monthly Avg and Brands analysis, and the cleaned AllMonths table (raw monthly sheets removed to keep the file small) |
| `summary.png` | Screenshot of the Summary dashboard |

## What I learned

- Combining and cleaning many files with Power Query instead of copy-pasting
- Using PivotTables to answer business questions quickly
- Checking sample size before trusting an average
- Designing honest charts (no truncated bar-chart axes)
