# 📦 Week 1: Logistics & Supply Chain Data Collection & Cleaning

<div align="center">

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-orange?style=for-the-badge&logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Git](https://img.shields.io/badge/Git-Version%20Control-F05032?style=for-the-badge&logo=git&logoColor=white)

*Week 1 Task: Designing data collection workflows, auditing raw logistics data, and implementing data cleaning strategies.*

</div>

---

## 🎯 **Project Objective**
The objective of this Week 1 exercise is to build a foundational understanding of data integrity challenges in the logistics domain. Using Python and `pandas`, this project demonstrates how to ingest a raw supply chain dataset, profile its structure, identify "hidden" business-logic errors, and apply a systematic data cleaning pipeline to produce a reliable, analysis-ready dataset.

---

## 🔍 **Data Challenges Identified & Addressed**
Although the raw dataset appeared complete (zero missing `NaN` values), exploratory data profiling revealed critical supply chain data hygiene issues:

| Issue Found | Logistics / Business Impact | Cleaning & Handling Strategy |
| :--- | :--- | :--- |
| **🚨 Revenue Discrepancies** | Mismatch between recorded revenue and calculated `Price × Qty`. | Flagged discrepancies and derived a corrected revenue field for integrity. |
| **📦 Inventory Anomalies** | Stock levels recorded as `0` despite active sales and availability. | Imputed zero-stock values using warehouse availability metrics. |
| **🔀 Redundant Columns** | Conflicting duplicate metrics (`lead_times` vs. `lead_time`). | Renamed and separated into distinct supplier and warehouse timelines. |
| **🧹 Formatting Inconsistencies** | Mixed casing and whitespaces in categorical variables (e.g., inspection results). | Applied strict text stripping and case-normalization. |

---

## 🛠️ **Data Cleaning Workflow**
The Python pipeline executes the following sequential steps:
1. **Ingestion & Preview:** Loading raw CSV data and inspecting schemas, types, and summary statistics.
2. **Schema Standardization:** Converting column headers into clean, uniform `snake_case`.
3. **Business Logic Auditing:** Correcting systemic calculation errors in financial and inventory metrics.
4. **Text & Type Normalization:** Standardizing categorical values and optimizing data types.
5. **Exporting:** Saving the audited, clean dataset for downstream analytical tasks.

---

## 📁 **Repository Structure**
```text
📦 Supply-Chain-Cleaning-Pipeline/
│
├── 📄 supply_chain_data.csv            # Raw input dataset
├── 📄 cleaned_supply_chain_data.csv    # Cleaned, audit-ready dataset
├── 📓 supply_chain_cleaning.ipynb      # Python / Jupyter workflow
├── 📝 Logistics_Data_Report.docx       # Week 1 technical report
└── 📄 README.md                        # Project documentation
