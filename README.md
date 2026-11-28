# Google-Ads-Data-Analytics-Sales-Performance-Dashboard
An end-to-end marketing analytics project analyzing 2,600 Google Ads records (November 1–30, 2024) for a Data Analytics course campaign, paired with an interactive four-page Power BI report (marketing.pbix) and quality-audited reporting.

## Project Overview
This repository covers data auditing, cleaning, KPI modeling, and funnel visualization across awareness, lead generation, and course conversions:

* Data Quality & Flagging (quality_flag): Categorizes records into Complete Record, CR Recalculated, and specific missing-field flags (Missing Revenue Data, Missing Clicks, Sales with Missing Cost, Missing Conversions, Clicks without Impressions, and Missing engagement data) so incomplete rows can be filtered cleanly without losing raw records.  
* Full-Funnel Tracking: Monitors the progression from Impressions and Clicks (Top of Funnel) to Leads (Middle of Funnel) and Conversions (Bottom of Funnel).
* Financial & Efficiency Metrics: Evaluates ROI %, ROAS, CTR, CPM, CPC, CPL, CPA, AOV, and RPC using aggregated DAX measures over matched financial pairs. 

## Dashboard Structure
* Page 1 — Data Overview: Record quality breakdown, overall marketing funnel overview, and core profitability KPIs (ROAS and ROI).
* Page 2 — Top of Funnel (Awareness + Interest): Impressions, clicks, CTR, CPM trend over time, keyword impression/click comparison, and RPC vs. CPC performance.
* Page 3 — Middle of Funnel (Lead Generation): Total leads, click-to-lead rate, CPL, daily lead trend, and lead distribution by device and keyword.
* *Page 4 — Bottom of Funnel (Purchase / Conversion): Total conversions, lead-to-conversion rate, conversion rate KPI, CPA, AOV, daily conversion trend, and breakdowns by device and keyword.
