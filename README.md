# RetailPulse India — Retail Sales & Profitability Analysis

An end-to-end retail analytics project that uses Python for data preparation and exploratory data analysis (EDA), then Microsoft Power BI to present business performance through an interactive dashboard.

## Project Overview

RetailPulse India explores retail transaction data to understand sales and profit performance across product types, sub-categories, customer segments, and geographic regions. It also examines discount patterns, freight expenses, and shipping operations to identify potential business opportunities and profitability risks.

### Problem Statement

Analyze Indian retail sales data to identify key sales and profit drivers across products, customer segments, and regions; uncover seasonal trends, pricing and discount patterns, and operational factors affecting profitability. Use these insights to support product strategy, pricing, promotions, and regional performance decisions.

## Objectives

- Identify product types, sub-categories, customer segments, and regions contributing to sales and profit.
- Examine sales and profit trends over time and investigate seasonal patterns.
- Evaluate pricing, discounts, freight expenses, and profit margins.
- Compare shipping modes using freight cost, delivery duration, and profitability measures.
- Prepare an analytical dataset for Power BI.
- Present findings through an interactive, multi-page dashboard.

## Repository Contents

```text
RetailPulse-India/
├── README.md
├── RetailPulse_India.ipynb
├── RetailPulse%20India.pbix
└── Screenshots/
    ├── overview.png
    ├── product_analysis.png
    └── regional_analysis.png
```

| File or folder | Description |
|---|---|
| `RetailPulse_India.ipynb` | Python notebook for data loading, profiling, cleaning, feature engineering, EDA, and export preparation |
| `RetailPulse India.pbix` | Power BI report containing the interactive retail analytics dashboard |
| `Screenshots/` | Dashboard previews embedded below |
| `README.md` | Project overview, methodology, setup instructions, and analytical notes |

## Dataset

**Workbook:** `INDIA_RETAIL_DATA.xlsx`  
**Worksheet:** `retails`

The dataset contains retail order, product, customer-segment, geographic, shipping, sales, and profit fields, including:

- Order and shipping dates
- Product type and product sub-category
- Customer segment
- State, city, and region
- Quantity ordered, unit price, sales, and profit
- Discount offered, freight expenses, and freight mode

The notebook inspects the dataset's actual dimensions, data types, missing values, duplicates, and date range when it is run.

> **Dataset setup:** The source Excel workbook is not included in this repository. Obtain it from the dataset provider and place it where the notebook expects it, or update the notebook's `file_path` variable. Add the original dataset source URL and license/usage terms here before publishing. Do not upload data unless redistribution is permitted.

> **Customer data note:** The dataset does not contain individual customer IDs. Customer-related analysis therefore uses the available `segment` field and does not claim to measure individual customer behavior.

## Technology Stack

- **Python**
- **Pandas** and **NumPy** — data cleaning, transformation, and calculations
- **Matplotlib** and **Seaborn** — exploratory visualizations
- **Jupyter Notebook / Google Colab** — analysis environment
- **Microsoft Power BI** — interactive dashboard and DAX measures

## Project Workflow

1. **Data loading and profiling** — load the Excel workbook and inspect its structure and quality.
2. **Data cleaning** — standardize column names, parse date fields, and review missing and duplicate records.
3. **Feature engineering** — derive shipping duration, calendar attributes, profit margin, revenue per unit, and freight as a percentage of sales.
4. **Exploratory data analysis** — analyze sales, profit, trends, products, sub-categories, customer segments, and regions.
5. **Pricing and operations analysis** — explore discount, freight, and shipping-mode patterns.
6. **Outlier and correlation analysis** — inspect selected distributions, sales outliers, and numerical relationships.
7. **Power BI preparation** — prepare a transaction-level analytical CSV for dashboard development.

## Analysis Areas

| Area | Focus |
|---|---|
| Sales performance | Overall sales, profit, quantity, distributions, and trends |
| Product performance | Product type and sub-category sales and profit |
| Customer segment | Sales, profit, quantity, and margin by segment |
| Regional performance | Region, state, and city comparisons |
| Pricing and operations | Discount, freight, shipping mode, and shipping duration |
| Outliers and correlation | IQR-based sales outliers and selected numerical correlations |

## Power BI Dashboard

The report is organized into three analytical pages.

### Page 1 — Executive Overview

- Total Sales
- Total Profit
- Total Quantity
- Profit Margin %
- Monthly sales trend
- Sales by region
- Sales by product type
- Sales vs. profit by product type

### Page 2 — Product & Customer Performance

- Sales by product type
- Profit by product type
- Sales by customer segment
- Profit margin by customer segment
- Sales by product sub-category
- Top sub-categories by profit

### Page 3 — Regional, Pricing & Operations

- Sales by region
- Top states by sales
- Profit margin by region
- Discount vs. profit
- Freight expense vs. profit
- Profit margin by shipping mode

## Dashboard Screenshots

The following previews are stored in the `Screenshots/` folder. If your local screenshot filenames differ, rename the files or update these paths.

### Executive Overview
![RetailPulse Executive Overview](Screenshots/Executive%20Overview.png)

### Product & Customer Analysis
![RetailPulse Product Analysis](Screenshots/Product%20%26%20Customer%20Performance.png)

### Regional, Pricing & Operations
![RetailPulse Regional Analysis](Screenshots/Regional%2C%20Pricing%20%26%20Operations.png)

## Core DAX Measures

The following measures are documented as part of the dashboard. Confirm that the table and column names match the model in the supplied `.pbix` file.

```dax
Total Sales =
SUM('Indian_Retail_Analytics'[sales])

Total Profit =
SUM('Indian_Retail_Analytics'[profit])

Total Quantity =
SUM('Indian_Retail_Analytics'[qtyordered])

Profit Margin % =
DIVIDE([Total Profit], [Total Sales], 0)

Average Unit Price =
AVERAGE('Indian_Retail_Analytics'[unit_price])

Average Discount =
AVERAGE('Indian_Retail_Analytics'[discount_offered])

Average Shipping Days =
AVERAGE('Indian_Retail_Analytics'[shipping_days])
```

## Run the Notebook

### Option 1 — Google Colab

1. Upload `RetailPulse_India.ipynb` to Google Colab.
2. Obtain the source Excel workbook and upload it to your Google Drive.
3. Run the notebook cells from top to bottom.
4. In the data-loading cell, update `file_path` to the actual location of the Excel workbook in your Drive.
5. Run the export section to generate `Indian_Retail_Analytics.csv`.
6. Use the generated CSV as the data source when refreshing or rebuilding the Power BI report, if that is how the report is configured.

The original notebook documentation used this example path:

```python
file_path = "/content/drive/MyDrive/INDIA_RETAIL_DATA.xlsx"
```

Change it if the workbook is stored in a different Drive folder.

### Option 2 — Local Jupyter Environment

Install the packages used by the notebook:

```bash
pip install pandas numpy matplotlib seaborn openpyxl jupyter
```

Keep the notebook and source Excel workbook in the same directory, or update the `file_path` variable to the workbook's location. Open the notebook in Jupyter and run all cells in order.

## Important Analytical Notes

- `discount_offered` is retained as supplied. The analysis does not assume its unit or subtract it from sales to calculate adjusted revenue.
- Scatter plots and correlation analysis show associations; they do not establish causation.
- Outliers are flagged for investigation and are not automatically removed.
- Profit margin is calculated as `profit / sales × 100`, with zero-sales rows handled to avoid division errors.
- Final business insights and recommendations should be based on the actual notebook outputs. Avoid unsupported numerical claims.

## Deliverables

- Python EDA notebook
- Power BI dashboard (`.pbix`)
- Dashboard screenshots

## Conclusion

RetailPulse India combines Python-based data preparation and exploratory analysis with Power BI reporting. It provides a structured view of retail sales, profitability, product and segment performance, regional patterns, and operational factors to support data-informed business decisions.

## Author

**Nishant Sandip Itankar**

- GitHub: [Nishant-Itankar](https://github.com/Nishant-Itankar)
- LinkedIn: [nishantitankar](https://linkedin.com/in/nishantitankar)
