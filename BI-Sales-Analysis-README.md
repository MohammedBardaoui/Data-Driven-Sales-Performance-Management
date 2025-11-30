# Business Intelligence Mini-Project: Sales Analysis Solution

## Project Overview

This README outlines the architecture and analysis plan for a Business Intelligence (BI) solution focused on sales performance analysis.

The solution is built using an ETL process to move transactional data into a dimensional data warehouse, which then serves as the source for interactive reporting.

## 1. Key Performance Indicators (KPIs)

The following KPIs were identified to analyze and monitor sales performance:

| KPI | Description |
| :--- | :--- |
| **Quantity sold of a product** | Total quantity sold. |
| **Price of products** | Unit price of each product. |
| **Sales by product category** | Contribution of each category to total sales. |
| **Sales by country** | Geographic analysis of sales performance. |
| **Sales by month** | Monthly sales volume. |
| **Sales by customer** | Customer purchase frequency/activity. |

These indicators are essential for improving sales strategies and optimizing product management.

## 2. Star Schema Components

The data warehouse employs a Star Schema centered around a single fact table: **Ventes (Sales)**.

### Fact Table: `Ventes` (Sales)

| Column | Description |
| :--- | :--- |
| `ID Vente` (Sale ID) | Primary Key |
| `ID Date` (Date ID) | Foreign Key to the Time dimension |
| `ID Produit` (Product ID) | Foreign Key to the Product dimension |
| `ID Client` (Customer ID) | Foreign Key to the Customer dimension |
| `ID Adresse` (Address ID) | Foreign Key to the Address dimension |
| `Remise` (Discount) | Discount applied to a product |
| `Quantité` (Quantity) | Quantity of product in an order |
| `Prix Total` (Total Price) | Total sales amount, including quantity and discount |

### Dimension Tables and Hierarchies

| Dimension | Key Column (PK) | Other Attributes | Hierarchy |
| :--- | :--- | :--- | :--- |
| **Date** | `ID Date` | Day, Month, Quarter, Year | Day $\to$ Month $\to$ Quarter $\to$ Year |
| **Produit** (Product) | `ID Produit` | Name, Unit Price, Category | Product Name $\to$ Category |
| **Client** (Customer) | `ID Client` | Company | N/A |
| **Adresse** (Address) | `ID Adresse` | Delivery City, Delivery Country | City $\to$ Country |

## 3. Solution Architecture Plan

The solution is organized into four main architectural tiers:

| Tier | Component/Tool | Role | Justification |
| :--- | :--- | :--- | :--- |
| **Data Source** | **MySQL** (SGBD) | Source Database named `"comptoirprod"`. | N/A |
| **Back-end Tier (ETL)** | **Talend Open Studio** | Used for Extraction, Transformation, and Loading data from the production base to the data warehouse. | Open-source, easy to use, and well-suited for academic projects. |
| **Data Warehouse Tier** | **MySQL Workbench** | Environment where the star schema is physically created and hosted. | Widely used and well-supported. |
| **Front-end Tier (Reporting)** | **Power BI** | Tool for Reporting and Visualization. | Allows for the rapid creation of interactive dashboards with a user-friendly interface. |