# Zepto Dark Store Supply Chain & Inventory Optimization

An end-to-end **Supply Chain & Inventory Analytics** case study modeled on Zepto's 10-minute hyperlocal quick-commerce business model. Using **Python (Pandas, NumPy)**, **SQLite**, and **Power BI**, this project diagnoses root causes of dark-store stockouts, perishable shrinkage, and vendor lead-time delays across 15 Mumbai/Navi Mumbai micro-fulfillment centers over a 60-day operational window (108,000+ SKU-day inventory logs).

---

## Business Problem
Quick-commerce platforms rely on space-constrained urban **dark stores** to deliver groceries in under 10 minutes. Balancing inventory in these micro-warehouses creates a critical operational trade-off:
* **Overstocking** perishable categories (*Fruits & Vegetables*, *Dairy, Bread & Batter*) leads to rapid spoilage and margin erosion.
* **Understocking** high-velocity staples during evening and weekend surges causes **Out-of-Stock (OOS)** events, resulting in immediate lost revenue and customer churn.

**Objective:** Segment SKUs by revenue contribution and demand volatility (ABC-XYZ), audit vendor SLA compliance, and establish dynamic Reorder Point (ROP) thresholds to maximize Unit Fill Rate while minimizing perishable wastage.

---

## Tech Stack & Architecture
* **Data Cleaning & Simulation:** Python (`Pandas`, `NumPy`, `sqlite3`) in Google Colab
* **Relational Database & Analysis:** SQLite (`CTEs`, `Window Functions`, `CASE` segmentation, Aggregations)
* **Business Intelligence & Visualization:** Power BI Desktop (Star Schema Data Modeling, DAX Measures)

### Data Model (Star Schema)
1. `dim_dark_stores`: 15 hyperlocal stores across Mumbai & Navi Mumbai clusters (`Tier-1 High Density`, `Tier-2 Residential`, `Tier-3 Emerging`) with store capacity (`sqft`) and demand multipliers.
2. `dim_products`: Cleaned catalog of Zepto SKUs with standardized INR pricing (converted from paise), estimated COGS, shelf life, perishability flags, and velocity tiers.
3. `fact_daily_inventory`: 108,000 daily stock snapshots tracking opening stock, units sold, lost sales due to stockouts, and perishable units wasted.
4. `fact_replenishment_orders`: Purchase Order (PO) logs tracking supplier lead times (in hours) and SLA breach flags across 4 regional vendors.

---

## Key Analytical Findings & KPIs

| Metric | Baseline Performance | Business Insight |
| :--- | :--- | :--- |
| **Total Realized Revenue** | **₹197.93M** | Driven heavily by Tier-1 high-density stores (*Lower Parel*, *Bandra West*, *Powai*) and recurring weekend surges. |
| **Unit Fill Rate** | **97.72%** | Strong overall availability, but localized stockouts occur during weekend demand spikes (+30% order volume). |
| **Lost Revenue (Stockouts)** | **₹5.41M** | Top 4 Tier-1 stores account for over 32% of total lost revenue due to static reorder points failing to absorb weekend surges. |
| **Perishable Wastage Cost** | **₹24.06K** | **100% of shrinkage** is concentrated in two categories: *Fruits & Vegetables* (~₹19.3K) and *Dairy, Bread & Batter* (~₹4.7K). |
| **Vendor SLA Breach Rate** | **30% – 35%** | *FreshFarm Agro Supply* (35% breach rate) and *StapleKing Wholesale* (19.98 hrs avg lead time) create replenishment bottlenecks. |

---

## Dashboard Preview

### Page 1: Network Health & Stockout Overview
*Tracks top-line KPIs, store-level lost revenue rankings, and 60-day daily sales vs. stockout trends.*
![Network Health Dashboard](screenshots/page1_network_health.png)

### Page 2: Perishable Wastage & Vendor Performance
*Pinpoints category-level shrinkage, vendor lead-time SLA breaches, and SKU-level revenue vs. stockout impact.*
![Wastage and Vendor Dashboard](screenshots/page2_wastage_vendors.png)

---

## Sample SQL Query: ABC-XYZ Inventory Segmentation
Used SQLite Common Table Expressions (CTEs) and Window Functions to classify SKUs across 9 inventory control segments:

```sql
WITH sku_metrics AS (
    SELECT 
        p.sku_id,
        p.sku_name,
        p.category,
        SUM(i.units_sold * p.selling_price_inr) AS total_revenue,
        AVG(i.customer_demand_units) AS avg_daily_demand,
        SQRT(AVG(i.customer_demand_units * i.customer_demand_units) - 
             AVG(i.customer_demand_units) * AVG(i.customer_demand_units)) AS std_daily_demand
    FROM fact_daily_inventory i
    JOIN dim_products p ON i.sku_id = p.sku_id
    GROUP BY p.sku_id, p.sku_name, p.category
),
ranked_skus AS (
    SELECT *,
        SUM(total_revenue) OVER (ORDER BY total_revenue DESC) / SUM(total_revenue) OVER () AS cum_rev_share,
        CASE WHEN avg_daily_demand > 0 THEN std_daily_demand / avg_daily_demand ELSE 0 END AS coeff_variation
    FROM sku_metrics
)
SELECT 
    CASE 
        WHEN cum_rev_share <= 0.80 THEN 'A'
        WHEN cum_rev_share <= 0.95 THEN 'B'
        ELSE 'C'
    END AS abc_class,
    CASE 
        WHEN coeff_variation <= 0.35 THEN 'X'
        WHEN coeff_variation <= 0.70 THEN 'Y'
        ELSE 'Z'
    END AS xyz_class,
    COUNT(*) AS sku_count,
    ROUND(SUM(total_revenue), 2) AS segment_revenue_inr
FROM ranked_skus
GROUP BY abc_class, xyz_class
ORDER BY abc_class, xyz_class;
```

---

## Actionable Recommendations
1. **Dynamic Weekend Safety Stock Buffers:** Increase Friday morning Reorder Points (ROP) by **20%** for **AX/AY** high-velocity SKUs in Tier-1 stores (*Lower Parel*, *Bandra West*, *Powai*) to capture weekend demand spikes and recover an estimated **22% of lost stockout revenue**.
2. **Micro-Replenishment for Short-Shelf-Life SKUs:** Shift *Fruits & Vegetables* and *Dairy* from fixed bulk restocking to smaller, daily morning replenishment cycles to cut perishable wastage costs by **15–18%**.
3. **Dark Store Shelf-Space Rationalization:** Relocate slow-moving **C-Z** SKUs from space-constrained Tier-1 dark stores to larger regional mother hubs, freeing up shelf capacity for high-turnover essentials.
4. **Vendor SLA Penalties & Dual-Sourcing:** Onboard backup local produce suppliers for zones served by *FreshFarm Agro Supply* (35% SLA breach rate) to stabilize replenishment lead times under 4 hours.

---

## Repository Structure
```text
├── notebooks/
│   └── Zepto_Supply_Chain_Analysis.ipynb   # Google Colab Python ETL, simulation & SQLite queries
├── sql/
│   └── zepto_inventory_queries.sql         # Standalone SQL queries (ABC-XYZ, Fill Rate, Vendor SLAs)
├── powerbi/
│   └── Zepto_Supply_Chain_Dashboard.pbix   # Interactive Power BI Desktop report
├── screenshots/
│   ├── page1_network_health.png            # Dashboard Page 1 screenshot
│   └── page2_wastage_vendors.png           # Dashboard Page 2 screenshot
└── README.md
```

---

## Author
**Abhishek Anil Kumar Ayinipully**  
*Data Analyst | Python • SQL • Power BI • Excel*  
[GitHub](https://github.com/Abhishek1766) • [LinkedIn](https://www.linkedin.com/in/abhishek-ayinipully-)
