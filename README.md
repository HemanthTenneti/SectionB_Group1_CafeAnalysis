# Café Sales Performance Analysis

Group project (Section B, Group 1): cleaning a year of transactions from a synthetic quick-service café, then analysing them in Google Sheets with pivot tables, KPIs and a dashboard.

## Project Overview
This dataset contains detailed transactional sales records for a café operating under a quick-service model from **January 2023 through December 2023**. It supports sales performance analysis, KPI development, and operational decision-making.

## File Details
- **Total Records:** 9,498 transactions
- **Primary Key:** `Transaction ID`
- **Time Period:** Jan 2023 – Dec 2023
- **Granularity:** One row per transaction

## Data Dictionary

| Column Name        | Description                                              | Data Type   |
|--------------------|----------------------------------------------------------|------------|
| **Transaction ID** | Unique identifier for each sale                         | String     |
| **Item**           | Product category (Coffee, Salad, Sandwich, etc.)        | Categorical|
| **Payment Method** | Mode of payment (Cash, Credit Card, Digital Wallet)     | Categorical|
| **Location**       | Service channel (In-store, Takeaway, Not Specified)     | Categorical|
| **Transaction Date** | Date of purchase (YYYY-MM-DD)                        | Date       |
| **Quantity**       | Number of items purchased                               | Numeric (Integer)    |
| **Price Per Unit** | Unit price in USD                                       | Numeric (Float)      |
| **Total Spent**    | Total transaction value (USD)                           | Numeric (Float)      |

## Key Insights & Statistics
- **Total Revenue:** $84,732.50  
- **Total Items Sold:** 28,697  
- **Average Order Value:** ~$8.92  
- **Top Revenue Drivers:** Salad, Sandwich, Smoothie  
- **Balanced Channels:** In-store and Takeaway revenue nearly equal  

## Dashboard Overview
![Dashboard Mockup](./Dashboard/Dashboard.jpeg)

The exported `.xlsx` dashboard lost some formatting, so [Dashboard/PLEASE_READ.md](Dashboard/PLEASE_READ.md) links to the original Google Sheet.

## Repository Contents

| Folder | What's in it |
| --- | --- |
| `Raw Data/` | The original transactions (`primary.csv`) and two backup extracts |
| `Cleaned Data/` | The cleaned workbook and [Cleaning.md](Cleaned%20Data/Cleaning.md), a step-by-step cleaning log |
| `Calculations & Pivot Tables/` | KPI calculations and pivot tables |
| `Dashboard/` | The dashboard workbook and a screenshot |
| `Documentation/` | The written report (PDF) |
| `Presentation/` | The presentation slides |

## Analysis Suggestions
1. **Revenue Trends:** Identify monthly demand stability.
2. **Product Contribution:** Analyze revenue share by item.
3. **Payment Behavior:** Compare transaction counts across payment types.
4. **Channel Performance:** Evaluate in-store vs takeaway sales.

## Data Cleaning Notes
- Missing categories standardized to “Not Specified”.
- Verified revenue calculations (Quantity × Price).
- Dates formatted for monthly and weekday analysis.

---
*Prepared for Café Sales Dashboard & KPI Analysis.*
