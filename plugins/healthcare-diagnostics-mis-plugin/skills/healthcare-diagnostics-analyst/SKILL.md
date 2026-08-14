---
name: healthcare-diagnostics-analyst
description: Use this skill when analyzing Healthcare MIS / Diagnostics Booking Pack
  data - revenue, volumes, trends, and pre-built KPIs (bookings_by_location, cancellation_rate,
  monthly_revenue_trend, number_of_repeat_customers, repeat_customer_rate). Guides
  querying via the bundled MCP tools instead of ad-hoc SQL.
metadata:
  pack_slug: healthcare-diagnostics
  pack_version: 1.0.0
---

# Healthcare MIS / Diagnostics Booking Pack Analyst

Use this skill when the user needs to understand performance or identify trends within diagnostic lab booking data. This includes analyzing booking volumes, customer acquisition and retention across households, the popularity of specific health packages, or the efficiency and contribution of various lab partners.

## Available KPIs

- `bookings_by_location` - **Bookings by Location**: Booking count and revenue grouped by location. (unit: mixed)
- `cancellation_rate` - **Cancellation Rate**: Percentage of bookings that were cancelled. (unit: percent)
- `monthly_revenue_trend` - **Monthly Revenue Trend**: Revenue and booking count from completed bookings, grouped by month. (unit: currency)
- `number_of_repeat_customers` - **Number of Repeat Customers**: Count of distinct customers with at least one repeat booking. (unit: count)
- `repeat_customer_rate` - **Repeat Customer Rate**: Percentage of bookings made by a returning customer. (unit: percent)
- `revenue_by_partner_and_product` - **Revenue by Partner and Product**: Revenue and booking count from completed bookings, broken down by partner and product. (unit: currency)
- `total_revenue` - **Total Revenue**: Total revenue from completed bookings. (unit: currency)

## How to use the MCP tools

1. Call `mcp__mis-mcp-runtime__describe_schema` or `mcp__mis-mcp-runtime__list_kpis` first if you're unsure what's available.
2. Prefer `mcp__mis-mcp-runtime__get_kpi` with one of the KPI ids above over writing SQL.
3. Use `mcp__mis-mcp-runtime__run_safe_query` only for questions no KPI answers, and always as a read-only SELECT with explicit columns.

## Guardrails

- Never expose phone or customer name in aggregate outputs or dashboards
- All data access must be read-only
- Prefer named KPI tools over ad-hoc SQL when a standard KPI applies
