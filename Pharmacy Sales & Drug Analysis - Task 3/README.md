# Pharmacy Sales & Drug Analysis

## Project Overview
This project analyses pharmacy sales data for the year 2025 to identify top-selling medicines, monthly revenue trends, month-on-month growth, and differences between branded and generic medicines.

The objective is to use data analysis techniques to understand sales performance and provide practical suggestions for pharmacy inventory management.

**Dataset:** `pharmacy_sales_2025.csv`  
**Tool Used:** Google Sheets  
**Project Type:** Healthcare Sales Data Analysis  
**Data Source:** VirtualWorks Internship Practice Dataset

## Dataset Description
The dataset contains 480 sales records covering 12 months of 2025 and 20 medicines.

It includes the following columns:

- Month
- Month Name
- Medicine
- Category
- Type (Branded or Generic)
- Units Sold
- Unit Price (INR)
- Revenue

**Revenue Calculation:**

`Revenue = Units Sold × Unit Price`

The dataset is synthetic practice data created by VirtualWorks. It does not contain actual pharmacy, hospital, or patient records.

## Project Objectives
1. Calculate total revenue for each medicine.
2. Identify the top 10 medicines by units sold and revenue.
3. Analyse monthly sales and revenue trends.
4. Calculate month-on-month revenue growth.
5. Compare branded and generic medicines by sales volume and revenue.
6. Identify important findings and recommend stocking strategies.

## Workbook Structure

The Excel workbook contains six worksheets:

| Worksheet | Description |
|---|---|
| `pharmacy_sales_2025` | Original sales data with calculated revenue |
| `ByMedicine` | Medicine-level revenue, units and ranking analysis |
| `Top 10` | Top 10 medicines by units sold and revenue |
| `By Month` | Monthly totals and month-on-month growth |
| `Branded vs Generic` | Comparison of branded and generic medicines |
| `Suggestions` | Key findings and stocking recommendation |

## Key Results

### Overall Sales Performance

- Total sales records: 480
- Total units sold: 464,109
- Total revenue: ₹25,03,385.08
- Highest-selling medicine by units: Paracetamol 650 mg tablet
- Highest-revenue medicine: Cough syrup 100 ml (dextromethorphan)

### Monthly Revenue Analysis

- Highest revenue month: December — ₹2,36,089.99
- Lowest revenue month: April — ₹1,92,285.90
- Best month-on-month revenue growth: December — 9.25%
- Lowest month-on-month revenue growth: February — -6.96%
- January-to-December revenue growth: 8.70%

### Branded vs Generic Analysis

| Metric | Branded | Generic |
|---|---:|---:|
| Units Sold | 211,907 | 252,202 |
| Share of Units | 45.66% | 54.34% |
| Revenue | ₹16,24,628.99 | ₹8,78,756.09 |
| Share of Revenue | 64.90% | 35.10% |
| Weighted Average Price | ₹7.67 | ₹3.48 |

## Key Findings

1. **Generic medicines have higher sales volume.** Generic medicines account for 54.34% of total units sold, compared with 45.66% for branded medicines.

2. **Branded medicines generate higher revenue.** Branded medicines contribute 64.90% of total revenue, while generic medicines contribute 35.10%. This indicates a higher revenue contribution from branded products despite their lower sales volume.

3. **December recorded the highest monthly revenue.** December generated ₹2,36,089.99, while April recorded the lowest monthly revenue of ₹1,92,285.90.

## Stocking Recommendation

The pharmacy should maintain sufficient stock of generic medicines because they have higher sales volume. It should also maintain adequate branded medicine stock because branded products contribute a larger share of total revenue.

Stock levels should be reviewed regularly based on monthly demand, seasonal trends, and medicine expiry dates to reduce stock shortages and wastage.

## Limitations

- The dataset is synthetic practice data and may not represent actual pharmacy sales.
- The analysis covers only the year 2025.
- The dataset does not contain customer, patient, or prescription information.
- Revenue analysis does not include operating costs, discounts, taxes, or profit margins.
- Stocking suggestions are based on sales volume and revenue patterns, not actual inventory or supplier data.

## Conclusion

This project demonstrates how spreadsheet-based data analysis can help identify top-performing medicines, understand monthly revenue trends, and compare branded and generic sales.

The findings can support basic inventory planning and sales monitoring. However, real-world stocking decisions should also consider current inventory, expiry dates, supplier availability, and actual customer demand.

---

**Project completed as part of the VirtualWorks Healthcare Data Analytics Internship practice task.**
