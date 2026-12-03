# Nordic Data Platform

A portfolio project about turning operational data into decisions. Three demos share a SQL-first approach with reproducible data preparation, checks and Power BI reporting.

| Demo | Decision it supports | Data |
| --- | --- | --- |
| ERP | Which suppliers need a delivery review, which items dominate purchasing, and where should buyers and planners investigate stock coverage? | Synthetic orders, receipts, warehouse movements and invoices |
| CRM | How much of the open sales pipeline is likely to close and how does that estimate compare with a trailing baseline? | Synthetic accounts and deals |
| Energy | When and by how much do Finnish electricity demand forecasts miss actual consumption? | Public Fingrid data in the underlying project |

## ERP report

[Download the browser report](index.html) and open it locally. It uses the portfolio scenario with seed 42 and a 31 March 2026 cutoff. It requires no sign-in or local Power BI installation.

The SQL checks reconcile quantities and purchase order balances before export. Ordered value excludes cancelled lines at the cutoff. The report shows on-time, in-full delivery (OTIF) for suppliers with at least five eligible due order lines. Days of stock cover uses the last 30 days of issue movements. The demand spike and 14-day screen are illustrative.

The ERP report and all its figures are synthetic. CRM and Energy are described here as project work. This release contains the ERP report and portfolio overview.
