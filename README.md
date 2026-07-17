
<p align="center">
  <img src="https://github.com/saayedalam/CMS-Hospital-SQL-Analysis/blob/main/images/image.png" width="100%" alt="CMS Hospital Logo">
</p>

# 🏥 Medicare-Registered Hospital Analysis (SQL + Tableau)

This project explores the landscape of U.S. hospitals registered with Medicare, focusing on hospital type, ownership, emergency services, and quality ratings. It uses SQL for data analysis and Tableau for interactive visualization.

Data was sourced from the official CMS Hospital General Information dataset and transformed into a five-dashboard Tableau story covering hospital distribution, reported emergency services, ownership, and quality ratings.

---

## 📌 Project Goals

- Analyze hospital distribution and reported quality ratings across U.S. states and territories
- Compare reported emergency service availability by state and hospital type
- Understand how hospital type and ownership interact
- Translate raw federal data into an interactive, stakeholder-friendly format

---

## 🗃️ Dataset Overview

- **Source:** [Centers for Medicare & Medicaid Services (CMS)](https://data.cms.gov/provider-data/topics/hospitals)
- **File Used:** CMS Hospital General Information
- **Scope:** All Medicare-registered hospitals in the United States
- **Key Fields:**  
  - Hospital Name  
  - State  
  - Hospital Type  
  - Hospital Ownership  
  - Emergency Services (Yes/No)  
  - Overall Quality Rating  

---

## 🧮 SQL Analysis

Using PostgreSQL, the dataset was explored and aggregated to prepare it for visualization. Highlights include:

- Hospital counts by state, type, and ownership
- Emergency service distribution across regions
- Grouped quality ratings by geography
- State-level deviation from the mean count across states and territories

📘 **Explore the full SQL notebook with 28 interview-ready queries and explanations:**  
🔗 [View the SQL Analysis Notebook](https://nbviewer.org/github/saayedalam/CMS-Hospital-SQL-Analysis/blob/cac15c757c06c62a16c2d769a65e05b3765a21d1/notebooks/02_sql_analysis.ipynb)

---

## 📊 Interactive Tableau Dashboards

🔗 **View the full dashboard story on Tableau Public:**  
[📘 CMS Hospital Dashboard Story](https://public.tableau.com/app/profile/saayed.alam/viz/CMSHospitalDataDashboardSQLAnalysisVisualization/Story1?publish=yes)

### 🔹 Dashboard Breakdown

1. **Hospital Counts and Quality Ratings by State**  
   State-level summary of hospital numbers and average CMS quality ratings.

2. **Hospital Counts and Emergency Services by State**  
   Compares hospital counts with the count and percentage reporting emergency services.

3. **Hospital Counts by Type and Ownership**  
   A matrix view comparing ownership types (e.g., government, private) across hospital facility types.

4. **Hospital Counts by Type and State**  
   Shows the distribution of hospital types across all U.S. states.

5. **Emergency Hospital Counts and Deviation by State**  
   Compares each state's count of hospitals reporting emergency services with the average count across states and territories.

---

## 🔍 Key Insights

- Texas, California, and Florida have the largest counts of hospitals reporting emergency services: **383**, **289**, and **183**, respectively.
- **97.2% of Critical Access Hospitals** and **91.4% of Acute Care Hospitals** report emergency services in this dataset.
- Reported emergency-service availability is lower among **Children's Hospitals (58.5%)** and **Psychiatric Hospitals (13.4%)**.
- Voluntary non-profit private ownership is the largest category among Acute Care, Children's, and Critical Access Hospitals; proprietary ownership is the largest category among Psychiatric Hospitals.

---

## 🧑‍💻 Tools Used

- **SQL (PostgreSQL)** — data exploration and aggregation
- **Python (Pandas)** — data scaffolding and export
- **Tableau Public** — interactive dashboarding and storytelling
- **Git & GitHub** — version control and project organization

---

## 📂 Repo Structure

```
project-root/
│
├── dashboards/         # Packaged Tableau workbook
├── data/               # Raw, processed, and dashboard-ready CSV files
├── images/             # Project visual
├── notebooks/          # Data loading, cleaning, SQL analysis, and exports
├── sql/                # PostgreSQL table-creation script
├── README.md           # This file
└── requirements.txt    # Python dependencies
```

---

## ⚠️ Limitations

- This is a descriptive analysis of a CMS dataset snapshot; it does not measure causal relationships.
- Hospital counts do not represent bed capacity, service volume, travel distance, or population-level healthcare access.
- State comparisons are not adjusted for population size or demographic differences.
- Percentage differences are descriptive and were not evaluated with statistical significance tests.
- Missing quality ratings can affect comparisons across states, hospital types, and ownership categories.

---

## 💬 Contact

Created by **Saayed Alam**
[Portfolio](https://saayedalam.me) · [LinkedIn](https://www.linkedin.com/in/saayedalam) · [GitHub](https://github.com/saayedalam)
