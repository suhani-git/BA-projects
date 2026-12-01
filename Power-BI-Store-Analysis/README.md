# Power BI: Store and Product Price Analysis

## Project overview
This Power BI report explores the `Price` field across stores and products. It contains two column-chart visuals intended to compare the total of Price by store and the total of Price across product and store combinations.

## Business questions
- How does the sum of the Price field vary across stores?
- Which store has the highest aggregated Price for each product?
- How do product-level patterns differ from the overall store comparison?

## Report contents
The supplied PBIX contains one report page (**Page 1**) with two visuals:
1. **Total by Store**: a column chart with Store as the category and Sum of Price as the value.
2. **Best Store for Product**: a clustered column chart comparing Sum of Price by Product and Store.

## Data fields visible in the report
- `Store`
- `Product`
- `Price`

The report model references a table named `Sheet1`. The PBIX file is included as supplied; this README describes the fields and visual configurations visible in the report. The source dataset's business definitions and currency/unit for Price are not documented in the file metadata reviewed.

## Tools and skills demonstrated
- Microsoft Power BI Desktop
- Report-page and visual design
- Category-based comparison
- Aggregation using Sum
- Store and product-level analysis

## Business interpretation
The visuals can support a first-pass comparison of the Price totals associated with different stores and products. Before treating a store as the "best" performer, confirm what Price represents (for example, unit price, transaction value or another measure), whether records represent comparable quantities, and whether the aggregation should instead use sales amount, quantity, margin or another business KPI.

## How to explore
1. Download the PBIX file below.
2. Open it in Microsoft Power BI Desktop.
3. Review both visuals on Page 1.
4. Inspect the underlying `Sheet1` table and confirm the meaning and units of `Price` before drawing business conclusions.

## Scope and limitations
- The supplied report has one page and two visuals.
- No additional KPIs, filters, trend analysis or business definitions are documented in the report page inspected.
- The project is presented as a portfolio exercise. Its visuals are descriptive and do not, by themselves, establish profitability, sales volume or causal drivers.

## Report file
[Open the Power BI report file](./Store_Product_Price_Analysis.pbix)

## Suggested improvements
- Add clearly defined measures such as total sales value, units sold and average selling price, if the source data supports them.
- Add slicers for product and store.
- Include a date dimension and trend visual if transaction dates are available.
- Add a short insight panel with validated findings and business recommendations.
