# Sales Transactions Analytics — dbt, Snowflake & Power BI Project

![dbt](https://img.shields.io/badge/Transformation-dbt-FF694B?style=for-the-badge&logo=dbt&logoColor=white)
![Snowflake](https://img.shields.io/badge/Data%20Warehouse-Snowflake-29B5E8?style=for-the-badge&logo=snowflake&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-PBIP%20%7C%20PBIR%20%7C%20TMDL-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/Analytics-DAX%20%26%20Time%20Intelligence-0F5699?style=for-the-badge)
![RLS](https://img.shields.io/badge/Security-Row--Level%20Security%20(6%20Countries)-2E7D32?style=for-the-badge)

An end-to-end **Analytics Engineering & Business Intelligence** project built with **dbt**, **Snowflake** (`CLEANED_SALES_TRANSACTIONS.PUBLIC`), and **Power BI (PBIP)** — transforming raw sales transactions into a dimensional Star/Snowflake warehouse and delivering executive KPIs, product profitability & pricing simulations, customer segmentation, operational performance insights, and geographic sales analysis.

---

## End-to-End Pipeline Overview

```mermaid
flowchart LR
    A["Raw Sales CSV / Seed"] --> B["Snowflake (RAW & STG Views)"]
    B --> C["dbt Models (DIM_CUSTOMERS, DIM_ORDERS, DIM_PRODUCTS, DIM_STORES, FCT_TRANSACTIONS)"]
    C --> D["Power BI Semantic Model (TMDL + Dim_Date + 40+ DAX Measures + RLS)"]
    D --> E["Power BI Report (5 Interactive Pages + Custom Tooltip + Synced Filter Panels)"]
```

---

## Key Highlights & Features

- **Modern Power BI Project Format (PBIP):** Source-controlled with **PBIR** report definitions and **TMDL** semantic model definitions for clean Git diffing and collaboration.
- **Clean 10-Table Semantic Model:** Dimensional model connected to Snowflake (`FCT_TRANSACTIONS` + `DIM_ORDERS`, `DIM_CUSTOMERS`, `DIM_PRODUCTS`, `DIM_STORES`, and a dedicated `Dim_Date` marked as a Date Table with Auto Date/Time disabled).
- **Consistent App-Like UX Across All 5 Pages:** Fixed left navigation sidebar, custom icons with hover/selected states, and uniform `#0F5699` visual theme.
- **Collapsible Filter Panels & Cross-Page Sync Slicers:** Slide-out `#0F5699` Dropdown filter panels powered by **Selected Visuals** bookmarks (`Show` / `Hide` / `Clear Filters`) on every main page, with global slicers (**Year, Country, Region, Store Name**) synced across all 5 pages.
- **Dynamic Active Filters Bar:** Live DAX banner (`Active_Filters_Text`) pinned at the top of every page displaying all currently applied filters so users always have full context even when the filter panel is collapsed.
- **Row-Level Security (RLS) Ready:** 6 country-level security roles (**Australia, Canada, France, Germany, United Kingdom, United States**), complemented by **Region** and **Store Name** slicers so single-country users can still drill into regional and store-level performance.
- **Interactive Analytics:**
  - **Drillthrough Page** (`Product Details`) from product tables/visuals.
  - **What-If Parameter** (`Price Adjustment (%)`, `-100%` to `+100%` in `10%` steps) for live profit & revenue simulations.
  - **Field Parameters** (`Product Metric Selection` & `Customer Metric Selection`) for dynamic chart metric switching.
  - **Custom Report Page Tooltip** (`Category Tool Tip`) showing KPIs and weekly order trends on hover.

---

## Architecture & Data Model

The semantic model connects directly to Snowflake (`CLEANED_SALES_TRANSACTIONS.PUBLIC`) with Power Query cleansing steps (text trimming, uppercasing keys, deduplication, and region name standardization) and a dedicated DAX Date Table (`Dim_Date`) featuring a custom `Date Hierarchy` (`Year → Quarter → Month → Date`).

```mermaid
erDiagram
    FCT_TRANSACTIONS }o--|| DIM_ORDERS : "ORDER_ID (Active)"
    DIM_ORDERS }o--|| DIM_CUSTOMERS : "CUSTOMER_ID"
    DIM_ORDERS }o--|| DIM_PRODUCTS : "PRODUCT_ID"
    DIM_ORDERS }o--|| DIM_STORES : "STORE_ID"
    DIM_ORDERS }o--|| Dim_Date : "ORDER_DATE → Date"

    FCT_TRANSACTIONS {
        string TRANSACTION_ID
        string ORDER_ID
        double QUANTITY
        decimal SALES_AMOUNT
        decimal COST_AMOUNT
        decimal PROFIT
    }
    DIM_ORDERS {
        string ORDER_ID
        date ORDER_DATE
        string SALES_CHANNEL
        double DISCOUNT_PERCENTAGE
        string PAYMENT_METHOD
        string SHIPPING_METHOD
        string ORDER_STATUS
        boolean RETURN_FLAG
        string RETURN_REASON
        string SALES_REPRESENTATIVE
        double DELIVERY_DAYS
        string Delivery_Bucket
    }
    DIM_CUSTOMERS {
        string CUSTOMER_ID
        string CUSTOMER_NAME
        double CUSTOMER_AGE
        string Age_Group
        string CUSTOMER_GENDER
        string CUSTOMER_SEGMENT
    }
    DIM_PRODUCTS {
        string PRODUCT_ID
        string PRODUCT_NAME
        string PRODUCT_CATEGORY
        string PRODUCT_SUBCATEGORY
        double UNIT_PRICE
        double INVENTORY_LEVEL
    }
    DIM_STORES {
        string STORE_ID
        string STORE_NAME
        string COUNTRY
        string REGION
        string CITY
    }
    Dim_Date {
        date Date PK
        int Year
        string Quarter
        string Month_Name
        string Month_Year
        date Start_Of_Week
        date Start_Of_Month
    }
```

### Semantic Model Tables (10 Total)
| Table | Role | Highlights |
| :--- | :--- | :--- |
| `FCT_TRANSACTIONS` | Fact Table | Transaction-level quantities, sales, costs, and profit |
| `DIM_ORDERS` | Dimension | Order attributes, channels, payment/shipping, return flags & calculated `Delivery Bucket` |
| `DIM_CUSTOMERS` | Dimension | Customer demographics, segments, `Customer_ID_Name`, and sorted `Age Group` (`Under 25` to `55+`) |
| `DIM_PRODUCTS` | Dimension | Product hierarchy (Category, Subcategory, Name), unit price, and inventory levels |
| `DIM_STORES` | Dimension | Store hierarchy (`Country → Region → City → Store Name`) with RLS permissions |
| `Dim_Date` | Date Table | Marked as Date Table (`dataCategory: Time`), sorted `Month_Name` & `Quarter`, custom `Date Hierarchy` |
| `Mesures` | Measures Table | 40+ organized DAX measures (KPIs, Time Intelligence, Rolling Windows, Top-N Insights, What-If, Active Filters) |
| `Price Adjustment (%)` | What-If Parameter | `GENERATESERIES(-1, 1, 0.1)` driving `Adjusted_Price`, `Adjusted_Revenues`, and `Adjusted_Profits` |
| `Product Metric Selection` | Field Parameter | Switches between `Total Orders`, `Total Revenues`, `Total Profits`, `Total Returns`, and `Return Rate` |
| `Customer Metric Selection` | Field Parameter | Switches between `Total Customers`, `Average Revenues Per Customer` and `Average Returns Per Customer` |

---

## Dashboard Pages & Capabilities

### 1. Executive Dashboard (`Exec Dashboard`)
High-level overview designed for leadership monitoring:
- **5 Core KPI Cards:** `Total Orders`, `Total Revenues`, `Total Discounts` (actual monetary discount on non-returned orders), `Total Costs`, and `Total Profits`.
- **Revenues Trending:** Interactive line chart with drill-down across `Dim_Date`'s `Date Hierarchy` (`Year → Quarter → Month → Date`).
- **Orders by Category:** Clustered bar chart enhanced with the **`Category Tool Tip`** custom report page tooltip on hover.
- **Products Performance Matrix:** Conditional-formatted breakdown by Category & Product (Orders, Revenues, Returns, Return Rate, Unit Price, Inventory Level) supporting drillthrough to `Product Details`.
- **4 Monthly KPI Cards:** `Monthly Orders`, `Monthly Revenues`, `Monthly Profits`, and `Monthly Returns` vs. Previous Month.

### 2. Product Details (`Product Details` — Drillthrough Page)
Deep-dive product performance and pricing simulation:
- **Drillthrough Target:** Bound to `DIM_PRODUCTS[PRODUCT_NAME]`, plus direct `Product Category` & `Product Name` dropdowns inside the filter panel for standalone exploration.
- **Monthly Performance vs. Target Gauges:** Orders, Revenues, and Profits compared against dynamic `+10%` MoM targets (`Previous_Month * 1.1`).
- **What-If Price Simulation:** `Price Adjustment (%)` slider comparing `Total Profits` vs. `Adjusted Profits` over time.
- **Dynamic Metric Area Chart:** Controlled by the `Product Metric Selection` field parameter.

### 3. Customer Details (`Customer Details`)
Customer behavior, value, and demographic segmentation:
- **Top Customer KPIs:** `Total Customers`, `Orders Per Customer`, `Revenue Per Customer`, and `Average Returns Per Customer`.
- **Customers Performance Matrix + Dynamic Detail Cards:** Selecting an individual customer populates `Name`, `Total Orders`, and `Total Revenue` cards dynamically via `HASONEVALUE`, paired with a `Customer Segment` bookmark action.
- **Dynamic Customer Trend:** Line chart driven by `Customer Metric Selection` across `Date Hierarchy`.
- **Demographic Breakdown:** Donut charts for `Orders by Customer Segment` and `Orders by Customer Gender`, filterable by the custom `Age Group` buckets.

### 4. Performance Insights (`Performance Insights`)
Operational diagnostics and Top-N automated callouts:
- **7 Executive Insight Cards:** `Total Returns`, `Return Rate`, `Most Sales Representative`, `Most Used Payment Method`, `Most Sold Product`, `Most Used Shipping Method`, and `Most Common Return Reason`.
- **Channel & Fulfillment Breakdown:** Donut charts for `Orders by Sales Channel`, `Orders by Shipping Method`, and `Orders by Order Status`.
- **Yearly Shares & Delivery Performance:** `Orders by Year %`, `Returns by Year %`, and `Delivery Days by Orders` across delivery buckets.
- **Top Performers / Outliers:** `Most Returned Products` bar chart and `Most Sales Amount by Store` column chart (with Top-N filtering on `DIM_STORES[STORE_NAME]`).

### 5. Geographic Map (`Map`)
Regional and country-level sales distribution:
- **Synced Country Dropdown Header** paired with dual interactive **Shape Maps**: `Total Orders by Country` and `Total Revenues by Country`, plus slide-out filters for `Year`, `Region`, `Store Name`, `Product Category`, and `Sales Channel`.

### 6. Custom Tooltip (`Category Tool Tip` — Hidden Tooltip Page)
Compact hover card displaying `Total Orders`, `Total Revenues`, `Total Profits`, `Total Returns`, `Return Rate`, and a `Weekly Orders` area trend chart.

---

## Filter Architecture & Sync Slicers

Every main page includes an identical **Collapsible Filter Panel** (hidden by default, opened via the sidebar Filter icon, closed via the panel arrow, and reset via the sidebar Clear Filters icon) alongside a top **`Active Filters`** status banner.

| Page | Global Synced Filters 🔗 | Page-Specific Filters |
| :--- | :--- | :--- |
| **Exec Dashboard** | `Year`, `Country`, `Region`, `Store Name` | `Month`, `Product Category`, `Sales Channel` |
| **Product Details** | `Year`, `Country`, `Region`, `Store Name` | `Product Category`, `Product Name` |
| **Customer Details** | `Year`, `Country`, `Region`, `Store Name` | `Customer Segment`, `Gender`, `Age Group` |
| **Performance Insights** | `Year`, `Country`, `Region`, `Store Name` | `Sales Channel`, `Order Status`, `Payment Method`, `Shipping Method`, `Sales Rep` |
| **Map** | `Year`, `Country` *(top bar)*, `Region`, `Store Name` | `Product Category`, `Sales Channel` |

---

## Key DAX Measures Overview

- **Core Financials:** `Total_Revenues`, `Total_Costs`, `Total_Profits`, `Total_Discounts` (currency-accurate discount calculation handling both decimal and percentage scales), `Total_Orders`, `Total_Customers`, `Average_Orders_Per_Customer`, `Average_Revenue_Per_Customer`, `Return_Rate`.
- **Time Intelligence & Rolling Windows:** `YTD Revenue`, `Previous_Month_Reveneu`, `Previous_Month_Orders`, `Previous_Month_Profits`, `Previous_Month_Returns`, `Target_Revenues`, `Target_Orders`, `Target_Profits`, `10 Days_Rolling_Revenues`, `90 Days_Rolling_Profits`.
- **Dynamic Insights & UX:** `TOPN`-based leaders (`Most_Sold_Product`, `Most_Returned_Product`, `Most_Sales_Representative`, `Most_Used_Payment_Method`, `Most_Used_Shipping_Method`, `Most_Common_Return_Reason`, `Most_Sales_Amount_Store`), `HASONEVALUE` customer detail cards, and `Active_Filters_Text`.
- **What-If Pricing:** `Adjusted_Price`, `Adjusted_Revenues`, `Adjusted_Profits`.

---

## Row-Level Security (RLS)

Six country-scoped security roles are configured on `DIM_STORES[COUNTRY]`:
- `Australia` · `Canada` · `France` · `Germany` · `United Kingdom` · `United States`

Users assigned to a single-country role can immediately slice their data using the synced **`Region`** and **`Store Name`** dropdowns inside the filter panel.

---

## Screenshots

> *Add your exported Power BI screenshots into an `assets/` (or `screenshots/`) folder and link them below:*

| View | Preview |
| :--- | :--- |
| **1. Executive Dashboard & Custom Tooltip** | `![Executive Dashboard](assets/01_exec_dashboard.png)` |
| **2. Collapsible Filter Panel & Active Filters Bar** | `![Filter Panel](assets/02_filter_panel.png)` |
| **3. Product Details (Drillthrough & What-If Analysis)** | `![Product Details](assets/03_product_details.png)` |
| **4. Customer Details & Dynamic Segmentation** | `![Customer Details](assets/04_customer_details.png)` |
| **5. Performance Insights (Operations & Top-N)** | `![Performance Insights](assets/05_performance_insights.png)` |
| **6. Geographic Map & Star Schema Model** | `![Geographic Map](assets/06_map_view.png)` |

---

## Project Structure

```text
├── dbt_project.yml                                      # dbt project configuration
├── models/                                              # dbt staging, dimension, and fact SQL models
│   ├── Sources
│   ├── stg_Sales_Transactions
│   ├── Dim_Customers
│   ├── Dim_Orders
│   ├── Dim_Products
│   ├── Dim_Stores
│   └── Fct_Transactions
├── seeds/                                               # Source cleaned sales CSV seed
├── PowerBI_Dashboard/                                   # Power BI Project (PBIP)
│   ├── Sales_transactions_Power_BI.pbip                 # Power BI Project entry point
│   ├── Sales_transactions_Power_BI.Report/
│   │   ├── definition.pbir                              # Report pointer to Semantic Model
│   │   ├── definition/
│   │   │   ├── report.json                              # Report-level settings & theme
│   │   │   ├── bookmarks/                               # 16 Bookmarks (Show/Hide panels, Clear filters, Segment)
│   │   │   └── pages/                                   # 5 main pages + 1 custom tooltip page (PBIR JSON)
│   │   └── StaticResources/RegisteredResources/         # Custom theme & navigation/filter icons
│   └── Sales_transactions_Power_BI.SemanticModel/
│       ├── definition.pbism                             # Semantic Model entry point
│       ├── diagramLayout.json                           # Model View diagram layout
│       └── definition/
│           ├── model.tmdl                               # Model properties & table references
│           ├── relationships.tmdl                       # Clean star/snowflake relationships
│           ├── roles/                                   # 6 Country RLS role definitions (.tmdl)
│           └── tables/                                  # 10 Semantic Model tables & DAX measures (.tmdl)
├── .gitignore                                           # Ignores dbt artifacts & Power BI cache/local settings
└── README.md                                            # Project documentation
```

---

## How to Open & Run Locally

1. Install **Power BI Desktop** (with **Power BI Project (PBIP)** support enabled).
2. Clone this repository and switch to the dashboard branch:
   ```bash
   git clone https://github.com/ayahamedsalem-design/Sales_Transactions_dbt_Project.git
   cd Sales_Transactions_dbt_Project
   git checkout Sales_Transactions_Dashboard
   ```
3. Open **`PowerBI_Dashboard/Sales_transactions_Power_BI.pbip`** in Power BI Desktop.
4. *(Optional — Refresh Data)* Configure your Snowflake credentials (`CLEANED_SALES_TRANSACTIONS.PUBLIC`) under **Transform data → Data source settings** and click **Refresh**.
5. *(Optional — Test RLS)* Go to **Modeling → View as** and select any of the 6 country roles.

---

## Author

**Aya Hamed**  
Built with Power BI (PBIP/PBIR/TMDL), DAX, Power Query, and Snowflake.
