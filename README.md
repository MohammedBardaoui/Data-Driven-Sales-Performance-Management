# Sales Data Mart Implementation & Analytics

## 💡 Project Description

This project delivers a complete Business Intelligence (BI) system for analyzing sales performance. The solution covers the entire data pipeline, from sourcing raw data in an operational MySQL database, implementing a robust ETL process via Talend Open Studio, creating a star schema data warehouse, and culminating in interactive dashboards built with Power BI.

---

## 🎯 Project Goals & Deliverables

### Key Objectives

* Design and implement a sales-focused dimensional data mart.
* Develop automated ETL pipelines for data extraction, transformation, and incremental loading.
* Create interactive dashboards featuring key performance indicators (KPIs).
* Establish a complete, documented BI infrastructure from operational source to presentation layer.

### Deliverables Summary

| Deliverable | Content/Focus | Status |
| :--- | :--- | :--- |
| **Livrable 1: Technical Design** | Requirements, Architecture Blueprint, KPI identification, Star Schema Design. | Complete |
| **Livrable 2: Data Warehouse** | Complete SQL script for the data mart (`comptoirED.sql`) and user access configuration. | Complete |
| **Livrable 3: ETL Solution** | Talend Open Studio project files for data integration and transformation jobs. | Complete |
| **Livrable 4: Analytics Dashboard** | Power BI project file (`.pbit`) with interactive visualizations and sales metrics. | Complete |

---

## 🏗️ System Architecture

The solution utilizes a standard, layered BI architecture to ensure modularity and scalability.

| Layer | Component/Tool | Primary Function | Justification (from Livrable 1) |
| :--- | :--- | :--- | :--- |
| **1. Data Source** | **MySQL** (SGBD) | Stores the operational production data (named `"comptoirprod"`). | N/A |
| **2. Back-end Tier (ETL)** | **Talend Open Studio** | Performs **E**xtraction, **T**ransformation, and **L**oading into the data warehouse. | Open-source, easy to use, and well-suited for academic projects. |
| **3. Data Warehouse Tier** | **MySQL Workbench** | Hosts the dimensional model (Star Schema) optimized for analytical queries. | Widely used and well-supported for schema creation and management. |
| **4. Front-end Tier (Reporting)** | **Microsoft Power BI** | Provides the user interface for reporting, visualization, and data analysis. | Allows for the rapid creation of interactive dashboards with a user-friendly interface. |

---

## 2. Dimensional Model (Star Schema)

The data warehouse is built around the Star Schema pattern, using the `Ventes` table as the central fact table.

### Fact Table: `Ventes` (Sales)

| Column | Description |
| :--- | :--- |
| `ID Vente` (Sale ID) | Primary Key |
| `ID Date` (Date ID) | Foreign Key to the Time dimension |
| `ID Produit` (Product ID) | Foreign Key to the Product dimension |
| `ID Client` (Customer ID) | Foreign Key to the Customer dimension |
| `ID Adresse` (Address ID) | Foreign Key to the Address dimension |
| `Remise` (Discount) | Discount applied to the product. |
| `Quantité` (Quantity) | Quantity of product in an order. |
| `Prix Total` (Total Price) | Calculated sales amount (Quantity \* Price \* (1 - Discount)). |

### Dimension Tables and Hierarchies

| Dimension | Key Column (PK) | Key Attributes | Hierarchy |
| :--- | :--- | :--- | :--- |
| **Date** | `ID Date` | Day, Month, Quarter, Year | Day $\to$ Month $\to$ Quarter $\to$ Year |
| **Produit** (Product) | `ID Produit` | Name, Unit Price, Category | Product Name $\to$ Category |
| **Client** (Customer) | `ID Client` | Company | N/A |
| **Adresse** (Address) | `ID Adresse` | Delivery City, Delivery Country | City $\to$ Country |

## 1. Key Performance Indicators (KPIs)

The following metrics are tracked and visualized in the Power BI dashboard:

* **Quantity sold of a product** (Total quantity sold)
* **Price of products** (Unit price analysis)
* **Sales by product category** (Contribution to total sales)
* **Sales by country** (Geographic performance)
* **Sales by month** (Temporal trend analysis)
* **Sales by customer** (Customer frequency/activity)

---

## 🔐 Security and Access

User roles were configured on the Data Warehouse layer to manage access:

| User | Purpose | Access Privileges |
| :--- | :--- | :--- |
| **`root`** | Database Administrator | Global access to all databases. |
| **`analyste`** | BI/Reporting User | Full privileges on the `comptoirED` Data Warehouse only. |

### Configuration Details:

```sql
-- Root user password update
ALTER USER 'root'@'localhost' IDENTIFIED BY '1234@Bi';

-- Analyst user creation
CREATE USER 'analyste'@'localhost' IDENTIFIED BY 'ED1234@';
GRANT ALL PRIVILEGES ON comptoirED.* TO 'analyste'@'localhost';
