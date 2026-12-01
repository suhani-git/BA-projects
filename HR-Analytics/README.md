# HR Analytics Dashboard

## Project overview

This Excel project analyses employee data to explore workforce composition and employee attrition. It uses PivotTables, formulas, KPI calculations and charts to summarise attrition patterns across employee and job characteristics.

## Business questions

- What proportion of employees in the dataset left the organization?
- How does attrition vary by department and job role?
- How are age group, marital status, business travel and overtime associated with attrition?
- Which workforce segments may warrant further HR investigation?

## Dataset

- 1,470 employee records in the Raw worksheet.
- 44 fields covering attrition, department, job role, demographics, business travel, overtime, satisfaction, compensation and tenure.
- The raw-data sheet has no blank cells in the initial workbook review. A helper field, CF_attrition counts, is blank for many non-attrition records by worksheet logic and should not be treated as a missing core employee attribute.

## Workbook contents

- **Raw:** employee-level dataset.
- **KPI:** PivotTable-backed summary metrics and KPI calculations.
- **Gender & Qualification:** demographic/qualification analysis and charts.
- **Age and marriage:** attrition analysis by age band and marital status.
- **Dashboard:** HR Analytics Dashboard with KPI cards and charts.
- **Sheet1:** supporting employee-data table.

## Tools and Excel skills

- Microsoft Excel
- PivotTables and PivotTable-based summaries
- GETPIVOTDATA and standard formulas
- KPI calculations
- Charts and dashboard creation
- Descriptive workforce and attrition analysis

## Observations from the included raw data

These are descriptive calculations from the 1,470 records, not causal findings:

- 237 employees are marked as having left, giving an overall attrition rate of **16.1%**.
- Attrition is **30.5%** among employees marked as working overtime, compared with **10.4%** among those not marked as working overtime.
- The **Under 25** age band has the highest attrition rate in this dataset (39.2%).
- The **Sales Representative** job role has a 39.8% attrition rate in this dataset.
- Attrition is 25.5% among single employees, compared with 12.5% among married employees.

These relationships identify groups for further investigation. They do not prove that overtime, age, role or marital status causes attrition.

## Workbook

- [Download the Excel workbook](../HR_RawData%20EXCEL%20PROJECT%202.xlsx)

## Review notes before using this as an interview demo

- The **Gender & Qualification** worksheet contains a PivotTable showing **Sum of Employee Number**. Summing employee IDs is not a meaningful employee-count measure. Change the value field to **Count of Employee Number** (or use a distinct count if appropriate) before relying on that chart.
- Check that all dashboard KPI cards and charts refresh correctly after refreshing the PivotTables.
- Keep the attrition-rate denominator clear when explaining any segment-level rate.

## Suggested next improvement

Add a concise HR action/interpretation panel to the dashboard, such as questions HR could investigate around overtime, early-career retention and role-specific attrition. Avoid presenting correlation as causation.