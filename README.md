# Marketing Campaign Performance & ROI Analysis (Tableau)

## Project Overview

This project analyzes **digital marketing campaign performance** to evaluate **spend efficiency, revenue generation, and return on investment (ROI)** across platforms, industries, and countries.

The objective is to simulate a **real-world marketing analytics use case** by combining:

* Data cleaning and preparation in **Python**
* Advanced **Tableau dashboards** using multiple visualization types
* Business-driven insights for marketing decision-making

---

## Tools & Technologies

* **Python**: pandas, numpy
* **Visualization**: Tableau Desktop / Tableau Public
* **Environment**: VS Code, Jupyter Notebook

---

## Dataset

* Source: Campaign performance dataset (marketing ads data)
* Granularity: Daily campaign-level data
* Key Fields:

  * Platform (Google Ads, Meta, TikTok, etc.)
  * Campaign type
  * Country & industry
  * Impressions, clicks, CTR, CPC
  * Ad spend, conversions, CPA
  * Revenue & ROAS

---

## Data Cleaning (Python)

Performed in Jupyter Notebook:

* Date parsing & standardization
* Numeric type corrections
* KPI validation (CTR, CPA, ROAS)
* Removal of nulls & invalid values
* Export of cleaned dataset for Tableau

Notebook:

```
notebooks/01_data_cleaning.ipynb
```

---

## Tableau Dashboards

### 📊 Dashboard A — Executive ROI Overview

**Focus:** High-level marketing performance and ROI monitoring

Includes:

* KPI cards (Ad Spend, Revenue, ROAS, Conversions)
* Spend vs Revenue trend analysis
* Platform-wise spend share (Pie)
* Geographic performance map
* Industry-level ROI comparison

![Dashboard A](dashboards/Dashboard%201.png)

---

### 📈 Dashboard B — Campaign Effectiveness & Optimization

**Focus:** Deep-dive campaign performance and optimization insights

Includes:

* Revenue vs Spend scatter plot
* Conversion-driven bubble charts
* Platform & campaign benchmarking
* Funnel-style performance breakdown
* Reference lines for performance benchmarking

![Dashboard B](dashboards/Dashboard%202.png)

---

## Tableau Workbook

The complete interactive Tableau workbook is available here:

```
dashboards/Marketing_ROI_Dashboard.twbx
```

> *(Optional)*
> You may also publish this dashboard to **Tableau Public** and add the link here:
>
> ```
> https://public.tableau.com/your-dashboard-link
> ```

---

## Key Business Insights

* Some platforms deliver higher ROAS despite lower spend
* Revenue growth does not scale linearly with ad spend
* High CTR does not always translate to high conversions
* Certain industries consistently outperform others in ROI
* Geographic performance varies significantly by platform

---

## Project Structure

```
marketing_campaign_roi/
├── data/
│   ├── raw/
│   └── processed/
├── notebooks/
│   └── 01_data_cleaning.ipynb
├── dashboards/
│   ├── Marketing_ROI_Dashboard.twbx
│   ├── Dashboard 1.png
│   └── Dashboard 2.png
├── src/
├── .gitignore
├── README.md
└── requirements.txt
```

---

## Author

**Ishita Nadar**
Data & Business Analytics
GitHub: https://github.com/Ishitanadar
