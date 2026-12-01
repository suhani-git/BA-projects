# Bike Sales Analysis Dashboard

## Project overview
This Excel project explores customer characteristics and their relationship with bike-purchase behaviour. The goal is to understand which customer groups show higher purchase rates and how age, income, marital status, occupation, region and commute distance relate to purchases.

## Business questions
- What share of customers in the dataset purchased a bike?
- How does purchase behaviour vary across age groups?
- How do income, occupation, region and household characteristics relate to purchasing?
- Does commute distance show a visible relationship with bike purchases?

## Dataset
- **1,000 customer records** in the Raw Data worksheet.
- **14 fields**, including income, age, education, occupation, number of children, home ownership, cars, commute distance, region and purchase outcome.

## Workbook contents
- **Raw Data:** customer-level dataset and calculated age-bracket field.
- **avg income:** PivotTable analysis of average income by gender and home-ownership status.
- **age bracket:** purchase counts by age bracket.
- **commute distance:** purchase counts by commute-distance category.
- **BIKE SALES DASHBOARD:** dashboard sheet with charts summarising the analysis.

## Tools and Excel skills
- Microsoft Excel
- IF-based calculated field
- PivotTables and summary tables
- Charts and dashboard layout
- Customer segmentation and descriptive analysis

## Observations from the included raw data
These are descriptive calculations from the 1,000 records, not causal findings:
- **481 customers (48.1%)** are marked as having purchased a bike.
- The purchase rate is highest in the **2–5 miles** commute group (**58.6%**) and lowest in the **10+ miles** group (**29.7%**).
- The **Middle Age 31–54** segment has a **54.6%** purchase rate, compared with **35.5%** for **Young 0–30** and **31.2%** for **Senior 55+**.
- The **Pacific** region has a **58.9%** purchase rate in this dataset.

These patterns can help frame follow-up questions for customer targeting, but they do not establish why customers purchased or did not purchase.

## Potential business application
A retail or marketing team could use these segments to form customer-targeting hypotheses, design campaign tests and decide which audiences to investigate further. Any action should be validated against current customer data, campaign costs and actual sales outcomes.

## How to explore
1. Download the workbook linked below.
2. Open it in Microsoft Excel.
3. Review **Raw Data**, the pivot-summary sheets and the **BIKE SALES DASHBOARD** sheet.
4. Refresh PivotTables if Excel prompts you.

## Review notes
- The raw-data marital-status column has an awkward header: `Marriedarital SingletatuSingle`. Consider renaming it to **Marital Status** in a cleaned copy before presenting the workbook.
- The workbook contains sample/analysis sheets alongside the 1,000-row Raw Data sheet. Use **Raw Data** as the source for full-dataset counts.
- Findings describe this dataset only and should not be generalised to all bike buyers.

## Workbook
[Download the Excel workbook](./Bike_Sales_Analysis.xlsx)
