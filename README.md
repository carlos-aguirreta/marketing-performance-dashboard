# 📊 Marketing Performance Dashboard — Power BI

An interactive marketing analytics dashboard built in Power BI, designed to replicate and extend a real-world executive reporting layout. The dataset is synthetic but modeled with realistic seasonality, weekday patterns, and campaign bursts to produce meaningful visualizations.

---

## 🖼️ Preview

![Dashboard Overview](screenshots/Overview.png)

---

## 📌 What This Dashboard Shows

A full-year (2023) cross-channel marketing performance report with:

- **KPI Cards** — Spend, CPM, CTR, CPC, Video Views, Impressions, Conversions, and Conversion Rate, each with a delta vs. the previous equivalent period
- **Channel Performance Table** — Impressions and CTR by channel (Programmatic, Paid Search, Paid Social, Organic) with period-over-period % change
- **Data Source Performance Table** — Breakdown by platform (Google, Meta, LinkedIn, Bing, Amazon, StackAdapt, etc.)
- **Campaign Performance Table** — Impression and CTR comparison across 8 campaigns
- **Trend Line Chart** — Monthly impressions over time, segmented by channel

![Channel Performance](screenshots/Channel_performance.png)

---

## 📁 Repository Structure

```
marketing-performance-dashboard/
├── marketing_peformance_dashboard.pbix        # Power BI file (open with Power BI Desktop)
├── data/
│   └── marketing_data_daily_enriched.csv   # Synthetic daily dataset
├── screenshots/
│   ├── overview.png
│   └── channel_performance.png
└── README.md
```

---

## 📐 DAX Measures

The dashboard uses dynamic period-over-period comparison measures. Rather than hardcoding a fixed 7-day offset, the delta is calculated based on the **actual length of the selected date range**, so the comparison always mirrors the selected period.

```dax
-- Base helper: calculates how many days are in the current selection
_Duracion Periodo =
DATEDIFF(
    MIN('marketing_data_daily_enriched'[Date]),
    MAX('marketing_data_daily_enriched'[Date]),
    DAY
) + 1

-- Example: dynamic delta for Conversions
Delta Conversions =
VAR Diff =
    [Conversions Total] -
    CALCULATE(
        [Conversions Total],
        DATEADD('marketing_data_daily_enriched'[Date], -[_Duracion Periodo], DAY)
    )
VAR Simbolo = IF(Diff > 0, "+", "")
RETURN Simbolo & FORMAT(Diff, "#,##0")
```

The same pattern is applied to Spend, Impressions, CTR, CPM, CPC, Video Views, and Conversion Rate.

---

## 🗃️ Dataset

The dataset (`marketing_data_daily_enriched.csv`) is synthetically generated with Python and includes:

| Column | Description |
|---|---|
| `Date` | Daily granularity, full year 2023 |
| `Channel` | Programmatic, Paid Search, Paid Social, Organic |
| `Data Source` | 8 platforms (Google, Meta, LinkedIn, Bing, Amazon, StackAdapt, Organic Search) |
| `Campaign` | 8 campaigns distributed across sources |
| `Spend` | Daily ad spend in USD |
| `Impressions` | Ad impressions served |
| `Clicks` | Clicks on ads |
| `Conversions` | Tracked conversion events |
| `Video Views` | Video views (Programmatic and Paid Social only) |

### Built-in data patterns
- 📈 **Upward trend** — ~30% growth from January to December
- 📅 **Monthly seasonality** — Q4 peaks (Black Friday / Holiday), summer dip
- 📆 **Weekday effect** — Weekdays outperform weekends by ~35%
- 🚀 **Campaign burst 1** — March 6–20: Paid Social & Paid Search +40%
- 🚀 **Campaign burst 2** — November 1–15: all paid channels +50%

---

## 🚀 How to Open

1. Download and install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free)
2. Clone or download this repository
3. Open `Assesment_dashboard.pbix`
4. If prompted to refresh data, point the source to `data/marketing_data_daily_enriched.csv`

---

## 🛠️ Tools Used

- **Power BI Desktop** — dashboard design and DAX measures
- **Python (pandas, numpy)** — synthetic dataset generation
- **DAX** — dynamic period-over-period KPI calculations

---

## 👤 Author

Built as part of a BI/analytics portfolio project.  
Feel free to download, explore, and adapt the dashboard for your own use.
