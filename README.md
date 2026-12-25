# 🏗️ Data Architecture

The data architecture for this project follows **Medallion Architecture**, consisting of three layers: **Bronze, Silver, and Gold**.

![Data Architecture](https://github.com/user-attachments/assets/71aedeed-68ec-4d50-ba6b-702a1d8e69ad)

### 🥉 Bronze Layer
Stores raw data as-is from the source systems. Data is ingested from CSV files into the SQL Server database.

### 🥈 Silver Layer
This layer includes data cleansing, standardization, and normalization processes to prepare data for analysis.

### 🥇 Gold Layer
Houses business-ready data modeled into a **Star Schema**, required for reporting and analytics.

---

## 📖 Project Overview

In this project, you:

- **Design the architecture:** A modern data warehouse with three layers: Bronze, Silver, and Gold.
- **Build the ETL pipelines:** Load the source files and move the data through the layers.
- **Model the data:** Create fact and dimension tables, ready for reporting.
- **Analyze it:** Answer business questions using SQL.

---

## 🚀 Project Requirements

### Building the Data Warehouse (Data Engineering)

**Objective**

Develop a modern data warehouse using SQL Server to consolidate sales data, enabling analytical reporting and informed decision-making.

**Specifications**

- **Data Sources:** Import data from two source systems (ERP and CRM) provided as CSV files.
- **Data Quality:** Cleanse and resolve data quality issues prior to analysis.
- **Integration:** Combine both sources into a single, user-friendly data model designed for analytical queries.
- **Scope:** Focus on the latest dataset only; historization of data is not required.
- **Documentation:** Provide clear documentation of the data model to support both business stakeholders and analytics teams.

### BI: Analytics & Reporting (Data Analysis)

**Objective**

Develop SQL-based analytics to deliver detailed insights into:

- Customer Behavior
- Product Performance
- Sales Trends

These insights empower stakeholders with key business metrics for strategic decision-making.

---

## 👨‍💻 Author

**Ganesh Ichchhe**

- GitHub: [ganeshichchhe03](https://github.com/ganeshichchhe03)

---

## ⭐ Future Enhancements

- Power BI Dashboards
