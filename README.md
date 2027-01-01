# Marketing Campaign Performance Dashboard

## Overview
A Power BI portfolio practice project comparing Google Ads, Facebook, Email, and Influencer campaigns.

## Files
- `data/marketing_campaign_dataset.xlsx` — Campaign Data and KPI Guide sheets.
- `data/marketing_campaign_data.csv` — CSV dataset.
- `powerbi/DAX_Measures.dax` — KPI measures.
- `powerbi/` — Save your finished `.pbix` report here.
- `docs/dashboard_reference.png` — Generated design reference, not an actual Power BI capture.
- `docs/project_interview_notes.md` — Project explanation and interview Q&A.

## Build in Power BI
1. Home → Excel workbook → select `data/marketing_campaign_dataset.xlsx`.
2. Load the `Campaign Data` sheet.
3. Create measures from `powerbi/DAX_Measures.dax` one at a time using Modeling → New measure.
4. Add KPI cards, spend/revenue by channel, channel share donut, monthly trend, campaign table, and slicers for channel, region, campaign type and date.
5. Save as `powerbi/Marketing_Campaign_Performance.pbix`.

## Data integrity note
All records are synthetic practice data, not actual company results. The design reference shows illustrative summary figures; use the values calculated by your own Power BI report if they differ. Capture a genuine screenshot from Power BI after building the report.
