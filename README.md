# Poland Apartment Market Analysis

Analysis of apartment sale and rent listings across 15 Polish cities, using Python, SQL (DuckDB) and Tableau Public.

## Live dashboards
- [Sales dashboard](https://public.tableau.com/app/profile/nima.nek/viz/firstdashboard_17962096417770/Dashboard1)
- [Rent dashboard](https://public.tableau.com/app/profile/nima.nek/viz/PolandApartmentsrentdata/Dashboard1)

## Questions
1. Which cities are the most expensive per m²?
2. How does the distance from the city centre affect the price?
3. How do rent prices compare across cities?

## Data
Source: [Apartment Prices in Poland (Kaggle)](https://www.kaggle.com/datasets/krzysztofjamroz/apartment-prices-in-poland)
Monthly listing files, merged into one sales table and one rent table.
The raw files are not included in this repository.

## Method
1. Merged the monthly CSV files with Pandas (195,568 sale rows).
2. The same listing can appear in several months, so I kept only the latest version of each listing id. This left 92,967 unique sale listings.
3. Added a price-per-m² column.
4. Used SQL (DuckDB) for aggregations by city and by distance group.
5. Built two dashboards in Tableau Public.

## Key findings
- Warsaw is the most expensive city: about 17,200 PLN/m² on average. This is roughly 2.1x Łódź (8,193) and 59% higher than Poznań (10,829).
- Warsaw alone accounts for about 34% of all sale listings.

## Limitations
- The data comes from listing prices, not final transaction prices.
- Some columns such as `condition` and `buildingMaterial` have many missing values, so I did not use them.
- The data covers only about one year, so I did not analyse long-term trends.
- Relationships such as price and distance are correlations, not proof of cause.

## Tools
Python (Pandas, Plotly), SQL (DuckDB), Tableau Public, Google Colab
