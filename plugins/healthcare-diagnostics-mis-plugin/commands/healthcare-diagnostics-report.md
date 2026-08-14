---
description: 'Healthcare MIS / Diagnostics Booking Pack Report: run every available
  KPI and summarize the results.'
allowed-tools: mcp__mis-mcp-runtime__describe_schema, mcp__mis-mcp-runtime__get_data_profile,
  mcp__mis-mcp-runtime__list_kpis, mcp__mis-mcp-runtime__get_kpi, mcp__mis-mcp-runtime__run_safe_query,
  mcp__mis-mcp-runtime__search_records
---

The Healthcare MIS / Diagnostics Booking Pack Report command provides an overview of diagnostic bookings.

1. Call get_kpi("bookings_by_location") - Bookings by Location.
2. Call get_kpi("cancellation_rate") - Cancellation Rate.
3. Call get_kpi("monthly_revenue_trend") - Monthly Revenue Trend.
4. Call get_kpi("number_of_repeat_customers") - Number of Repeat Customers.
5. Call get_kpi("repeat_customer_rate") - Repeat Customer Rate.
6. Call get_kpi("revenue_by_partner_and_product") - Revenue by Partner and Product.
7. Call get_kpi("total_revenue") - Total Revenue.
8. Summarize the results in plain business language, calling out anything unusual.
