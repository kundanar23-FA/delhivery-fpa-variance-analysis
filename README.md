# Delhivery FP&A Cost Variance Analysis

**Author:** Kundan Singh  
**Focus:** Corporate Finance & Pricing Strategy

**[Launch Interactive FP&A Variance Console →](https://kundanar23-fa.github.io/delhivery-fpa-variance-analysis/)**

---

## Why I Built This

I wanted to practice transaction-level variance analysis specifically for the logistics industry. Real General Ledger (GL) data is always locked behind NDAs, so I didn't want to just grab a generic dataset from Kaggle.

Instead, I built a 15,000-row simulated General Ledger covering FY25 and FY26. It mirrors the asset-light business model used by logistics firms like Delhivery, breaking down OPEX and CAPEX across five cost centres: Express Parcel (B2C), Part Truckload (PTL), Supply Chain Services, Cross-Border, and Corporate HQ.

---

## Technical Setup

- **Data Simulation (`dataset_generator.py`):** Generated 15,000 GL transactions across 8 GL accounts and 8 vendors in Indian Rupees (₹), with two embedded cost anomalies—a seasonal Q3 line-haul fuel spike (+20% to +40%) and a structural cloud hosting overrun (+5% to +15%)—plus vendor naming inconsistencies (`Amazon Web Serv` vs. `AWS India`) for data cleaning.
- **Interactive Web Console (`index.html`):** Built a standalone, multi-page HTML/SVG dashboard hosted live on GitHub Pages with real-time slicers for Fiscal Year, Quarter, OPEX/CAPEX Category, Cost Centre, and Vendor.
- **Variance Views:** Includes an Executive Summary with KPI cards, an automated Variance Bridge (waterfall chart), a monthly variance chart flagging breaches beyond the −5% review threshold, GL/Cost Centre/Vendor drill-downs, and a prioritised FY26 Recommendations view.

---

## Live Interactive Dashboard

The dashboard runs directly in the browser with no downloads required:

👉 **[Open Delhivery FP&A Variance Console](https://kundanar23-fa.github.io/delhivery-fpa-variance-analysis/)**

*(Pages inside the console: **Executive summary**, **Variance drivers**, and **Recommendations**)*

---

## Main Takeaways (FY25)

1. **Structural Cloud Overrun:** Cloud Hosting (Orion) ran over budget in all four quarters by ₹0.59–₹0.63 Cr, finishing **−₹2.45 Cr (−9.9%)** adverse for the year.
2. **Seasonal Q3 Fuel Spike:** Line-haul fuel & tolls stayed within ₹0.02 Cr of budget in Q1, Q2, and Q4, then spiked **−₹2.01 Cr** over budget in Q3, with October, November, and December each breaching the −5% review threshold.
3. **Cost Centre Concentration & CAPEX Control:** Express Parcel (B2C) accounted for **₹2.25 Cr (50%)** of the total overrun, while all three CAPEX accounts finished within **0.15%** of budget (−₹0.02 Cr on ₹69.99 Cr).

**Key Recommendations for FY26:**
1. **Re-base Orion Cloud Hosting:** Increase the baseline by ~10%, negotiate committed capacity, and tag spend by cost centre to close the ₹2.45 Cr structural gap.
2. **Budget Seasonality & Fuel Clauses:** Phase the line-haul budget with a seasonal Q3 uplift and add fuel-index pass-through clauses to fleet contracts (halving the Q3 overshoot protects ~₹1.0 Cr).
3. **Monthly Variance Triggers:** Flag any GL account breaching ±5% monthly and move to a rolling two-quarter forecast so overruns surface in October rather than at quarter close.
4. **Unit-Cost Tracking:** Track cost per shipment alongside total spend in Express Parcel and Cross-Border to separate volume growth from unit-cost inflation.

---

## Files in this Repo

- `index.html` – Interactive multi-page FP&A Variance Console (live on GitHub Pages).
- `executive_summary_fpa_variance.pdf` – One-page executive memo.
- `dataset_generator.py` – Python script that generated the simulated GL data.
- `Delhivery_Simulated_GL.csv` – Raw 15,000-row simulated General Ledger dataset.
