# Supply Chain & Inventory Optimization | Power BI

An interactive business intelligence and decision-support project for analyzing the supply chain performance, inventory management and replenishment strategy of a fictional industrial company in 2025.

## Project Objectives

- Monitor inventory investment, inventory turnover and demand fulfillment.
- Evaluate supplier delivery reliability and lead times.
- Identify stock shortages and potential excess inventory.
- Generate product- and warehouse-level replenishment recommendations.
- Prioritize inventory items through ABC classification and Pareto analysis.

## Dashboard Preview

### 1. Supply Chain Performance

![Supply Chain Performance](Supply_Chain_Performance.png)

The operational overview includes six KPI cards, monthly demand versus fulfillment, inventory value by warehouse, on-time delivery by supplier and average supplier lead time.

### 2. Inventory Optimization & ABC Analysis

![Inventory Optimization](Inventory_Optimization.png)

The decision-support page includes four KPI cards, ABC/Pareto analysis and a detailed inventory status and replenishment recommendation table with conditional formatting.

Both pages support interactive warehouse and product category filtering.

## Key Results

The following values were displayed in the unfiltered Power BI report:

| KPI | Result |
| --- | ---: |
| Closing inventory value | €374,315 |
| Annual inventory turnover | 24.01x |
| Stockout rate | 4.92% |
| Demand fulfillment rate | 95.37% |
| On-time delivery rate | 33.68% |
| Average lead time | 11.45 days |
| Closing stock | 4,676 units |
| Safety stock | 1,766 units |
| Excess inventory value | €0 |
| Recommended reorder quantity | 7,815 units |

### Business Insights

- Supplier delivery reliability is a major improvement opportunity: the overall on-time delivery rate is 33.68%.
- Alpine Motion has the highest observed on-time delivery rate (38.36%), while Nord Industrial has the shortest average lead time (10.40 days).
- Hamburg holds the largest closing inventory value (€130,965), followed by Munich (€130,410) and Aachen (€112,940).
- No excess inventory is identified under the selected stock policy, while the model recommends replenishment for several product–warehouse combinations.
- ABC classification helps prioritize inventory control according to annual consumption value.

## Dataset and Data Model

The project uses synthetic data for 12 industrial products, four product categories, three warehouses and six suppliers, including 864 purchase orders. The semantic model contains six tables and seven active, single-direction, one-to-many relationships.

| Table | Purpose |
| --- | --- |
| Products | Product attributes, unit costs and planned lead times |
| Suppliers | Supplier master data and countries |
| Warehouses | Warehouse master data |
| Inventory | Monthly inventory movements, demand and stockout information |
| PurchaseOrders | Purchase orders, promised dates and actual receipt dates |
| Calendar | Shared date dimension |

The model follows a fact constellation design with Inventory and PurchaseOrders as fact tables and shared dimensions. Inventory is analyzed by month start, while supplier performance is analyzed by receipt date.

## Analytical Methodology

The report contains 26 DAX measures, including one supporting measure for conditional formatting.

| Metric | Calculation approach |
| --- | --- |
| Inventory Value | Latest selected month's closing stock × product unit cost, summed across items |
| Average Inventory Value | Day-weighted average inventory valuation |
| Inventory Turnover | Fulfilled-unit cost / average inventory value |
| Demand Fulfillment Rate | Fulfilled units / demand units |
| Stockout Rate | Stockout days / monitored product–warehouse days |
| On-Time Delivery Rate | Orders received on or before the promised date / total orders |
| Average Lead Time | Average days between order and receipt |
| Average Delivery Delay | Average nonnegative delivery delay across orders |
| Annual Consumption Value | Fulfilled units valued at product unit cost for 2025 |

### Inventory Policy

The replenishment model is evaluated at product–warehouse level:

- **Safety Stock:** Five days of average daily demand, rounded up.
- **Reorder Point (ROP):** Expected demand during planned lead time plus safety stock, rounded up.
- **Upper Stock Limit:** ROP plus 30 days of average daily demand, with the additional demand rounded up.
- **Reorder Quantity:** When closing stock is at or below ROP, replenish up to the upper stock limit.
- **Excess Inventory:** Positive difference between closing stock and the upper stock limit.

Inventory status is displayed as **Reorder**, **Healthy** or **Excess**, with conditional font colors.

### ABC Classification

Products are ranked by annual consumption value in descending order. Cumulative consumption percentages determine the classes:

- **A:** Cumulative value up to 80%.
- **B:** Cumulative value above 80% and up to 95%.
- **C:** Cumulative value above 95%.

The calculation uses 2025 consumption and retains warehouse filters while comparing against all products. As a result, filtering to a single category does not necessarily produce a Pareto curve ending at 100%. In the detailed table, ABC classifications can vary by warehouse.

## Tools and Skills

- Microsoft Power BI Desktop
- Power Query (ETL and data transformation)
- DAX (Data Analysis Expressions)
- Microsoft Excel
- Dimensional data modeling
- Supply chain and inventory analytics
- ABC/Pareto analysis
- KPI design and interactive data visualization
- Conditional formatting

## Repository Contents

| File | Description |
| --- | --- |
| `Supply_Chain_Inventory_Optimization.pbix` | Interactive Power BI report |
| `Inventory_Data.xlsx` | Synthetic source dataset |
| `Supply_Chain_Performance.png` | Operational dashboard preview |
| `Inventory_Optimization.png` | Inventory optimization dashboard preview |
| `README.md` | Project documentation |

## How to Use

1. Download the PBIX file and open it in Microsoft Power BI Desktop.
2. Explore both report pages using the warehouse and category slicers.
3. To refresh the data, download the Excel dataset and update the source file path in Power Query if necessary.
4. Use the inventory recommendation table to inspect product–warehouse combinations.

## Assumptions and Limitations

- All data is synthetic and intended for educational and portfolio purposes.
- The five-day safety stock buffer and 30-day additional stock target are illustrative policy assumptions, not statistically optimized parameters.
- Replenishment recommendations use physical closing stock and do not account for outstanding purchase orders, backorders, minimum order quantities or ordering costs.
- Annual inventory turnover is reported for the full 2025 dataset; shorter filtered periods should not be interpreted as annualized turnover.
- Fulfilled-unit cost is used as a proxy for consumption cost rather than audited accounting COGS.
- Inventory measures are designed for monthly analysis. Displayed KPI values and filter behavior were checked in the report, but the complete dataset and formulas have not been independently audited.

## Author

**Mert Uzunyusufoğlu**

Industrial Engineering Student | RWTH Aachen University
