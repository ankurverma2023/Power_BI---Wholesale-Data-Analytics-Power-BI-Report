# 📊 Power_BI---Wholesale-Data-Analytics-Power-BI-Report
End-to-end Power BI report built on a 100,000-row wholesale orders dataset covering ₹2.42T in invoice revenue across 15 product categories, 9,000 buyers, and 900 suppliers.

## 📁 Report Pages

| Page | Focus | Key Visuals |
|------|-------|-------------|
| Sales Overview | Revenue & buyer analysis | Donut, Line vs PY, Map, Bar by Buyer Type |
| Operations | Fulfilment & logistics | Funnel, Gauge, Scatter, Supplier Matrix |
| Finance & GST | Working capital & tax | Donut (partners), Stacked Bar, Line+Column |

---

## 📐 Data Model

- Single flat table: `Wholesale_Data` — 100,000 rows × 30 columns
- DateTable created via DAX `CALENDAR()` — linked to `Order_Date` (1:Many)
- DateTable marked as Date Table for full time-intelligence support

---

## 🧮 Key DAX Measures

```dax
-- Delivery Rate %
Delivery Rate % =
DIVIDE(
    COUNTROWS( FILTER( Wholesale_Data,
        Wholesale_Data[Order_Status] = "Delivered" ) ),
    COUNTROWS( Wholesale_Data ), 0
) * 100

-- YoY Growth %
YoY Growth % =
DIVIDE( [Total Invoice Revenue] - [Revenue PY], [Revenue PY], 0 ) * 100

-- Financed Orders %
Financed Orders % =
DIVIDE(
    COUNTROWS( FILTER( Wholesale_Data,
        Wholesale_Data[Working_Capital_Financed] = "Yes" ) ),
    COUNTROWS( Wholesale_Data ), 0
) * 100
```

---

## 🔧 Calculated Columns

- **Revenue_Band** — Small / Medium / Large / Enterprise tiers
- **Delivery_Speed** — Express / Standard / Slow / Very Slow
- **GST_Slab** — Nil / 5% / 12% / 18% / 28% labels
- **Status_Group** — Completed / Active / Issue macro-groups
- **Is_Financed** — 0/1 numeric flag
- **Order_Year** — Helper year column

---

## 📊 Key KPIs

| Metric | Value |
|--------|-------|
| Total Invoice Revenue | ₹2.42T |
| Total Orders | 100,000 |
| Unique Buyers | 9,000 |
| Avg Order Value | ₹24.19M |
| Delivery Rate | 60.07% |
| Avg Lead Time | 15.44 days |
| Total GST Collected | ₹355.12bn |
| Total Finance Amount | ₹514.35bn |

---

## 🛠 Tools & Technologies

- **Power BI Desktop** — report authoring
- **Power Query (M)** — data type corrections and transformation
- **DAX** — 20+ measures including time intelligence (`TOTALYTD`, `SAMEPERIODLASTYEAR`)
- **Azure Maps** — buyer state geographic distribution

---

⭐ Star this repo if you found it useful | Dataset: Wholesale_Data.csv (100K rows · 30 columns)
