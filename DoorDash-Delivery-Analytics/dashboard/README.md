# Power BI Dashboard

The completed interactive report is available in
[`DoorDash_Delivery_Analytics_Dashboard.pbix`](DoorDash_Delivery_Analytics_Dashboard.pbix).

## Page 1 — Executive Overview

- KPI cards: 3,280 deliveries, $26,210 recorded revenue, 31.2-minute median order time, and $23.40 median customer order value
- Monthly delivery volume and revenue combo chart with separate scales
- Year filter

## Page 2 — Operational Performance

- KPI cards: 16.5-minute median pickup wait, 12.9-minute median delivery time, and 31.2-minute median total order time
- Delivery volume by hour
- Delivery volume by weekday
- Year filter

## Page 3 — Merchant and Order Analysis

- 875 unique restaurant labels, 2,994 valid order subtotals, and $23.40 median order value
- Top 10 restaurants by completed-delivery volume
- Top restaurants by average valid order value
- Restaurant order-value ranking requires at least five valid orders
- Orders with a $0 subtotal are excluded from order-value calculations
- Year filter

## Data Model

- `Delivery_Data`: delivery-level operational records
- `Monthly_Revenue`: one row per month
- `Dim_Month`: shared month dimension used to filter both tables

Monthly revenue is intentionally kept separate from delivery-level records to
prevent duplicated revenue totals.

## Core DAX Measures

- Total Deliveries
- Total Revenue
- Median Pickup Wait
- Median Delivery Time
- Median Order Time
- Median Order Value
- Unique Restaurants
- Valid Order Count
- Average Valid Order Value

## Design

- DoorDash red: `#E32227`
- Dark navy: `#1F4E79`
- Light background: `#F7F7F7`

## Open the Report

1. Install Power BI Desktop.
2. Download the `.pbix` file.
3. Open the report and use the Year slicers to explore 2025 and 2026.
