# Supermarket Sales Analysis Dashboard

| **Analyst:** Anmol Kumar | **Tool used:** Microsoft Excel |
| ------------------------ | ------------------------------ |

## 1. Project overview

Supermarket management had sales data only as a raw dataset, which made it hard to find top-performing products, compare outlets and see sales patterns. I built an interactive Excel dashboard that shows overall sales, which categories earn the most, how outlet types compare and whether item visibility is related to sales. I built it as a project for the **Sapphire IQ Data Analytics Internship**.

## 2. Dataset

- **Source:** BlinkIT Grocery Data
- **Size:** 8,523 records (each row is one item in one outlet)
- **Key fields:** Item Type, Item Fat Content, Item Visibility, Outlet Type, Outlet Location Type, Outlet Size, Sales, Rating
- The data has no currency or date field, so sales are shown as plain numbers

## 3. Data preparation

- **Fat content:** The raw column had 5 spellings (Low Fat, LF, low fat, Regular, reg). I standardised them into a new column with two values: Low Fat and Regular.
- **Zero visibility:** 526 records have zero visibility. I kept them as recorded and show them as their own band in the visibility analysis.
- **Missing weights:** 1,463 Item Weight values are blank. I left them as they are because no objective needs weight.
- **Outliers:** I used the IQR rule as the primary check and a z-score threshold as the secondary check, both with editable parameters.

## 4. KPI definitions

- **Total Sales** = sum of Sales
- **Average Sales** = Total Sales / number of records
- **Average Item Visibility** = average of Item Visibility
- **Sales Contribution %** = sales of a group / Total Sales
- **Correlation (r)** = correlation between Item Visibility and Sales

## 5. Dashboard preview

![Supermarket Sales Analysis Dashboard](supermarket_dashboard_long_vertical.png)

**Dashboard features**

- Dropdown filters for Outlet Type, Outlet Location and Item Fat Content
- KPI cards and auto-updating key takeaways
- Category performance and visibility-vs-sales charts
- Statistical summary (quartiles, coefficient of variation, IQR fences, correlation)
- Outlet comparison and category contribution by outlet type
- Top and bottom sales records

## 6. Key findings

1. **Overall sales:** Total sales are 1,201,681, averaging 140.99 per record.
2. **Four categories bring in half the sales:** Fruits and Vegetables, Snack Foods, Household and Frozen Foods generate 50.6%. Fruits and Vegetables is the highest (178,124) and Seafood the lowest (9,078).
3. **One outlet type leads on volume:** Supermarket Type1 contributes 65.5% of sales and Type3 the lowest at 10.9%. Average sales per record are nearly identical across outlet types (139.80 to 141.68).
4. **Visibility does not relate to sales:** The correlation is r = -0.001, so there is essentially no linear relationship in this data.
5. **Low Fat dominates:** Low Fat items make up 64.6% of sales and Regular items 35.4%.

Also worth noting: sales per record range from 31.29 to 266.89 (median 143.01, standard deviation 62.28). There are no IQR outliers, and 14 records fall beyond 2 standard deviations.

## 7. Recommendations

1. **Protect stock in the top four categories.** They account for half of all sales, so running out of these items would matter most.
2. **Look at record count, not only average sales.** Outlet types earn almost the same per record, so Type1's larger share comes from having more records. Check the number of outlets and items behind each type before comparing performance.
3. **Do not rely on visibility alone to raise sales.** The data shows no linear link, so test any shelf-placement change on a small scale first.
4. **Review low-selling categories.** Check whether Seafood's low total comes from a small range or weak demand before changing its shelf space.

## 8. Limitations

- There is no date field, so trends and seasonality cannot be analysed.
- There is no currency field, so sales cannot be read as a money value.
- There are no cost or profit fields, so profitability is unknown.
- The dashboard describes what happened. It does not forecast future sales.

## Workbook structure

| Sheet | Purpose |
|---|---|
| Dashboard | Management view with filters, KPIs, charts and takeaways |
| Analysis | All calculations, organised by Objectives 1 to 4 |
| Notes | How to use, assumptions and data quality notes |
| BlinkIT Grocery Data | Source data plus one cleaned column |

**Excel skills used:** SUMIFS, SUMPRODUCT, QUARTILE, CORREL, data validation dropdowns and charts.

## Files

- [Supermarket_Sales_Analysis_Dashboard(V.2).xlsx](Supermarket_Sales_Analysis_Dashboard%28V.2%29.xlsx): the dashboard workbook
- [Project_Brief_Sapphire_IQ.pdf](Project_Brief_Sapphire_IQ.pdf): the original project brief from Sapphire IQ

## Author

| **Anmol Kumar**, Data Analyst | [LinkedIn](https://www.linkedin.com/in/anmol-kumar-245493425) | [Portfolio](https://anmolswebiste.lovable.app) |
| ----------------------------- | ------------------------------------------------------------- | ---------------------------------------------- |
