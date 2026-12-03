# Hotel Bookings Analytics Capstone

## Project Overview
End-to-end data analytics capstone analyzing **119,390 hotel booking records (2015–2017)** using Python, SQL, and Power BI to uncover revenue drivers, operational bottlenecks, and root causes behind high booking cancellations. Includes a 3-page interactive Power BI dashboard, a detailed analytical report, and a presentation deck.

## Tech Stack
- **Data Cleaning & Analysis:** Python (Pandas, NumPy), SQL, Microsoft Excel
- **Business Intelligence:** Power BI (DAX, Data Modeling, Slicers)
- **Documentation & Presentation:** Microsoft PowerPoint, Microsoft Word

## Key Metrics (Dashboard Snapshot)
- **Total Bookings:** ~119K (235K guests; 3.43 avg. nights stay; 104-day avg. lead time)
- **Total Revenue:** 42.72M (reported dashboard units)
- **Cancellation Rate:** 37.04% (~44K of 119K bookings)
- **Average Daily Rate (ADR):** 101.83 (~105 City Hotel vs. ~95 Resort Hotel)
- **Repeat Guest Rate:** 3.19%

## Dashboard Structure (3 Pages)
1. **Executive Overview** — Headline KPIs, monthly booking/revenue trends, and City vs. Resort hotel comparison.
2. **Customer & Booking Analysis** — Market segments, distribution channels (Online TA vs. Direct), lead time, and guest/stay mix.
3. **Operations & Performance** — Room type allocation, deposit types, booking changes, special requests, and geographic spread.

## Key Insights & Recommendations
1. **Curb Cancellations:** Tighten deposit rules and send pre-arrival reminders on long-lead bookings—46% of bookings occur >90 days out and 87.65% carry no deposit.
2. **Shift Share to Direct:** Grow Direct bookings (currently ~11%) vs. Online TA (~47%) through member rates and direct-booking perks to protect margins.
3. **Optimize Peak Pricing:** July and August generate ~34% of revenue from ~23% of bookings; test higher peak ADRs and minimum-stay rules.
4. **Lift Low-Season Demand:** Target January, November, and December (~6K–7K bookings/month) with group, corporate, and seasonal packages.
5. **Increase Repeat Stays:** Introduce return-guest incentives to lift the 3.19% repeat rate and reduce acquisition costs.

## Limitations & Next Steps
- Figures reflect dashboard-level aggregations/rounding; cross-tabulating **Cancellation Rate** against **Deposit Type**, **Channel**, and **Lead Time** is the primary follow-up analysis.

## Repository Contents
- `Hotel_Booking_Analytics.pptx` & analytical report — Presentation deck and detailed findings report.
- `dashboard_screenshots/` — Visual walkthrough of all three Power BI report pages.
- `dataset/` — Source booking data used for analysis. *(The `.pbix` file is kept locally due to file size and can be demonstrated live.)*
