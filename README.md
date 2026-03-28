# Blinkit Sales Dashboard - Power BI

**An interactive Power BI dashboard that breaks down Blinkit's sales data across outlet types, product categories, and locations.**

---

## Project Title
 Blinkit Retail Intelligence Dashboard for Sales Optimization & Decision Support
---

## Brief One Line Summary
Built a Power BI dashboard on Blinkit grocery data to analyze outlet performance, product trends, and customer behavior.

---

## Overview
I built this dashboard to get a clear picture of how Blinkit performs across different outlet types and cities. The idea was simple take raw sales data and turn it into something visual and actionable. It covers everything from total revenue and item counts to how customer ratings vary by outlet size. It's designed so that anyone technical or not can explore the data using filters without touching a single formula.

---

## Problem Statement
Blinkit operates outlets across Tier 1, 2, and 3 cities, selling across dozens of product categories. Looking at raw data alone, it's hard to tell which outlet formats are actually driving revenue, whether low-fat products sell better than regular ones, or how outlet size affects overall performance. The goal was to answer these questions visually rather than digging through rows of data manually.

---

## Dataset
- **Source:** Blinkit grocery sales dataset (publicly available)
- **Size:** ~8,500 rows
- **Key fields:** Item Type, Fat Content, Outlet Size, Outlet Location Type, Outlet Type, Item MRP, Sales, Rating, Item Visibility
- **Coverage:** Outlets across Tier 1, 2, 3 locations — Grocery Stores and Supermarket Types 1, 2, 3

---

## Tools and Technologies
- Power BI Desktop — dashboard building and report design
- Power Query — data cleaning and transformation
- DAX — custom KPI measures
- Excel / CSV — raw data source

---

## Methods
Started by loading the data into Power Query — cleaned null values, fixed data types, and standardized a few inconsistent category labels (like "LF" and "low fat" both meaning the same thing). Then set up the data model and wrote DAX measures for the four main KPIs: Total Sales, Average Sales, Item Count, and Average Rating. Chart types were picked based on what made the most sense for each question — donuts for share breakdowns, bar charts for category comparisons, a line chart for outlet growth over the years. Added slicers so the whole report responds dynamically when filtering by location, size, or item type.

---

## Key Insights
- Tier 3 cities generate the most sales overall — surprising given the assumption that Tier 1 would lead
- Supermarket Type 1 is the strongest outlet format by a large margin in total revenue
- Low-fat products outsell regular ones across most categories, useful signal for inventory planning
- Fruits & Vegetables and Snack Foods are consistently the top-performing item types
- Average customer rating stays around 3.9–4.0 across all outlet types with very little variation
- A clear spike in outlet openings around 2018 shows up in the trend line

---

## Dashboard / Output

File: `BLINKIT_DASHBOARD.pbix`

Visuals included:
- KPI cards — Total Sales, Average Sales, Number of Items, Average Rating
- Donut chart — Sales split by Fat Content
- Bar chart — Sales by Item Type
- Stacked bar — Fat Content by Outlet Tier
- Line chart — Outlet establishment trend over the years
- Donut + bar — Outlet Size and Location Type distribution
- Summary matrix — All key metrics compared across Outlet Types

---

## How to Run this Project?

1. Download and install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) — it's free
2. Clone or download this repo
3. Open `BLINKIT_DASHBOARD.pbix` in Power BI Desktop
4. No database setup or credentials needed — all data is embedded in the file
5. Use the slicers on the left to filter by Outlet Location Type, Outlet Size, or Item Type

---

## Results & Conclusion
The dashboard answered most of the questions I started with. Tier 3 outlets and Supermarket Type 1 are clearly the biggest revenue drivers. The fat content and item type breakdowns give a solid picture of what customers are actually buying. Overall it's a useful reference for anyone who wants to understand outlet-level performance without running queries or scrolling through spreadsheets.

---

## Future Work
- Connect to a live data source so the report refreshes automatically
- Add delivery time and profit margin as additional metrics
- Build a forecasting page using Power BI's built-in analytics
- Publish to Power BI Service for easier sharing with stakeholders

---

## Author & Contact
**Heet Rathod**
- Email: heetrathod9802@gmail.com
- LinkedIn: www.linkedin.com/in/heetrathod9802
- GitHub: https://github.com/HeetRathod
