# Global AI Salaries, Cost of Living & Real Purchasing Power Analysis

An interactive **Microsoft Power BI** business intelligence dashboard developed for the **Data Exploration and Visualization (908102)** course at **Al al-Bayt University**. This project evaluates global Artificial Intelligence and Data Science compensation beyond nominal USD figures by integrating **Cost of Living Indices** and **Global Inflation Rates** to measure **Real Purchasing Power**.

---

## Project Overview
Comparing raw nominal salaries across countries can be misleading because high-paying regions often carry steep living costs. This project answers a critical economic question: **Where do AI and Data Science professionals actually achieve the highest real purchasing power?**

### Key Objectives
* Analyze global AI salary distributions across experience levels (`Entry`, `Mid`, `Senior`, `Executive`) and work modes (`On-site`, `Remote`, `Hybrid`).
* Model multi-source economic datasets using a clean **Star Schema** architecture.
* Calculate **Real Purchasing Power** and **Purchasing Power Gap** using custom **DAX measures**.
* Deliver a synchronized, interactive two-page executive dashboard.

---

## Data Sources & Modeling (Star Schema)
Three distinct datasets were cleaned, standardized, and modeled in Power BI:
1. **`ds_salaries`**: Global AI/Data Science salaries, job titles, experience levels, employment types, work years, and remote ratios.
2. **`Cost_of_Living_Index_2024`** *(Bridge Table)*: Country-level cost of living index relative to the baseline, standardized via `Country_Name` to resolve many-to-many relationships.
3. **`global_inflation_data`**: Historical annual inflation rates across countries (2020–2024).

### Custom DAX Measures
* **`Avg Nominal Salary`**: Average annual compensation in USD (`$137.57K`).
* **`Real Purchasing Power`**: Cost-of-living adjusted compensation (`$315.85K`).
* **`Purchasing Power Gap`**: Net difference between real purchasing power and nominal salary (`$178.28K`).
* **`Avg Inflation Rate %`**: Mean global inflation rate across the analyzed timeframe (`14.63%`).

---

## Dashboard Pages & Visuals

### 1. Salary & Job Overview
![Salary & Job Overview](screenshots/page1_overview.png)
* **Average AI Salary by Experience Level:** Highlights clear career progression from Entry-Level (~$78K) to Executive (~$195K).
* **Job Distribution by Work Mode:** Shows market dominance of On-site (`51.21%`) and Remote (`43.75%`), with Hybrid at `5.03%`.
* **Average Salary vs. Cost of Living Index by Country:** Demonstrates a positive correlation between higher living costs and nominal compensation.
* **Synchronized Slicers:** Interactive filtering by `work_year` and `experience_level` synced across both report pages.

### 2. Purchasing Power & Inflation
![Purchasing Power & Inflation](screenshots/page2_purchasing_power.png)
* **Executive KPI Cards:** Summarizes `Avg Nominal Salary ($137.57K)`, `Purchasing Power Gap ($178.28K)`, `Avg Inflation Rate % (14.63%)`, and `Real Purchasing Power ($315.85K)`.
* **Global Inflation Rate Trend Over Years:** Tracks inflation peaking near `20%` in 2020 and declining sharply to under `10%` in 2024.
* **Nominal Salary vs. Real Purchasing Power by Country:** Reveals that countries with moderate living costs (such as Mexico, Canada, and Brazil) deliver superior real purchasing power compared to nominal-salary leaders alone.

---

## Tools & Technologies
* **Microsoft Power BI Desktop** (Power Query, Data Modeling, DAX, Sync Slicers, Accessible Tidal Theme)
* **CSV Datasets** (AI Salaries, Cost of Living Index, Global Inflation Data)

---

## Author
**Manar Abu Irsheid**  
Department of Data Science and Artificial Intelligence — Al al-Bayt University
