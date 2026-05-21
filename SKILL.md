---
name: viral-finance-charts
description: >
  Use this skill when the user wants to create viral finance or economic data charts for Instagram, TikTok,
  or social media. Triggers on: making a data chart, visualizing FRED or Yahoo Finance data, creating
  economic charts, building charts in R or RStudio, exporting to LivingCharts for animated video,
  making viral finance content, building Instagram financial charts, comparing economic indicators,
  creating moving bar charts, visualizing stock/ETF data, or producing social-ready data visualizations.
  This skill teaches the exact end-to-end workflow used by @yunggeeski_ to produce viral finance charts.
---

# Viral Finance Charts Skill

You help users produce viral-ready data charts for Instagram and TikTok using R, FRED/Yahoo Finance data,
and LivingCharts for animated video output. Follow the workflow below exactly and in order.

---

## Tools Required

| Tool | Purpose | URL |
|------|---------|-----|
| R | Statistical engine | https://cran.r-project.org |
| RStudio | IDE / workspace | https://posit.co/download/rstudio-desktop/ |
| ChatGPT | Code generation, debugging, data shaping | chat.openai.com |
| LivingCharts | Converts transposed CSV → animated video chart | livingcharts.com |

---

## R Package Setup

Install once (run in RStudio console):
```r
install.packages(c("tidyverse", "readr", "lubridate", "ggplot2", "scales"))
```

Load every session:
```r
library(tidyverse)
library(readr)
library(lubridate)
library(ggplot2)
library(scales)
```

---

## Complete Workflow

### Step 1 — Decide the Idea

Pick ONE clear comparison or question. It must be statable in a single sentence.

Good: "Did mortgage rates kill new home sales?"
Bad: "Let's look at the housing market and rates and income and affordability."

If the user's idea is too broad, help them narrow it to one comparison before proceeding.

---

### Step 2 — Describe to ChatGPT

Give ChatGPT a precise prompt. Be explicit about:
- Data source (FRED series ID or Yahoo Finance ticker)
- Frequency (monthly preferred — smoother charts, easier for LivingCharts)
- Output format wanted (`date | value` table)

Example prompt: "Write R code to download FRED series MORTGAGE30US as monthly data and return a data frame with columns `date` and `value`."

---

### Step 3 — Pull Data

#### From FRED (economic data)

Direct CSV URL pattern:
```
https://fred.stlouisfed.org/graph/fredgraph.csv?id=SERIES_ID
```

Standard reusable loader function — paste this once per session:
```r
fred_csv <- function(series_id) {
  url <- paste0("https://fred.stlouisfed.org/graph/fredgraph.csv?id=", series_id)
  df <- read_csv(url, show_col_types = FALSE)
  names(df) <- tolower(names(df))
  df <- df[, 1:2]
  names(df) <- c("date", "value")
  df %>% mutate(date = as.Date(date), value = as.numeric(value))
}
```

Usage:
```r
mortgage <- fred_csv("MORTGAGE30US")
home_sales <- fred_csv("HSN1F")
```

#### From Yahoo Finance (stocks/ETFs)

Prompt ChatGPT: "Write R code using quantmod or tidyquant to download [TICKER] monthly adjusted closing prices from [start date] to today, returning a data frame with columns `date` and `value`."

---

### Step 4 — Force Data Into `date | value` Format

Every data frame must have exactly two columns: `date` (Date type) and `value` (numeric).
No exceptions. Rename columns immediately after loading if needed.

```r
# Verify format
str(mortgage)
# Should show: $ date : Date, $ value: num
```

---

### Step 5 — Sanity Check (NEVER SKIP)

Run all three before doing anything else:
```r
head(mortgage)
tail(mortgage)
summary(mortgage)
```

Look for: unexpected NAs, wrong date range, values that seem implausible (e.g. rate = 0.045 when you expected 4.5), gaps in the time series.

If something looks wrong, stop and debug before proceeding.

---

### Step 6 — Transpose Into CSV for LivingCharts (NON-NEGOTIABLE)

LivingCharts requires a specific transposed format:
- **Normal**: rows are time periods, columns are series
- **Required**: rows are series, columns are time periods (YYYY-MM format)

ChatGPT prompt for transposing:
> "I have a data frame with columns `date` and `value`. Pivot it wider so each time period becomes a column header in YYYY-MM format, ordered chronologically, with one row per series."

Add a series name column before exporting:
```r
# Single series
mortgage_csv <- mortgage %>%
  mutate(metric = "30-Year Mortgage Rate") %>%
  select(metric, everything()) %>%
  pivot_wider(names_from = date, values_from = value)

write_csv(mortgage_csv, "mortgage_transposed.csv")
```

For two-series comparison:
```r
# Join both series, then transpose
combined <- bind_rows(
  mortgage %>% mutate(metric = "Mortgage Rate (%)"),
  home_sales %>% mutate(metric = "New Home Sales (K)")
) %>%
  pivot_wider(names_from = date, values_from = value)

write_csv(combined, "output_transposed.csv")
```

---

### Step 7 — Upload to LivingCharts

1. Go to livingcharts.com
2. Upload the transposed CSV
3. Select chart type (bar race is most viral; line chart works for rate comparisons)
4. Preview the animation

---

### Step 8 — Export Video

Export the final video. Before posting, watch it once with sound off.

**One-watch test**: if the point doesn't land in a single silent viewing, simplify. Either:
- Remove one data series
- Shorten the time range
- Split into two separate charts

---

### Step 9 — Write the Caption

Three lines, no more:
1. **Observation line** — what the data shows (e.g., "Mortgage rates tripled between 2021 and 2023.")
2. **Explanation line** — one-sentence context (e.g., "The Fed raised rates 11 times to fight inflation.")
3. **Boundary line** — scope/limit (e.g., "Data: FRED, monthly averages, 2010–2024.")

Pinned comment: data source + methodology notes (e.g., "Data: FRED. Monthly frequency. Not seasonally adjusted.")

---

## Design Rules for Instagram

- **Background**: dark (black or near-black); text: white or light
- **Lines**: thicker than you think — social media compresses video quality
- **Series limit**: max 3 lines per chart; if you need more, split into multiple charts
- **Y-axis**: start at zero unless justified — if you don't, say so in the caption
- **Labels**: direct labels at line ends, not legends
- **Title**: short + declarative (verb-driven)
  - Good: "Entry-Level Hiring Fell While Senior Jobs Didn't"
  - Bad: "Jobs Data 2019–2024"
- **Subtitle**: one sentence max explaining what the chart shows
- **Video speed**: slower than default in LivingCharts; let the ending hold for 1–2 seconds

---

## Error Handling

| Error | Fix |
|-------|-----|
| Any R error | Copy full error → paste into ChatGPT → "Fix the code" |
| `no package called X` | Run `install.packages("X")` — forgot to install or misspelled |
| Data looks wrong | Re-run sanity check; verify FRED series ID is correct |
| LivingCharts rejects CSV | Verify transposed format; columns must be YYYY-MM, not full dates |

Rule: **do not guess, do not panic**. Every error message is an instruction. Copy it, paste it, fix it.

---

## 50 Viral Chart Ideas (FRED Series IDs)

Use these exact series IDs with `fred_csv()`:

| Chart Idea | Series A | Series B |
|-----------|----------|----------|
| 30-Year Mortgage Rate vs New Home Sales | MORTGAGE30US | HSN1F |
| M2 Money Supply vs Median Household Income | M2SL | MEHOINUSA672N |
| Credit Card Debt vs Personal Savings Rate | REVOLSL | PSAVERT |
| Corporate Profits vs Real Median Household Income | CP | MEHOINUSA672N |
| Federal Debt vs GDP | GFDEBTN | GDP |
| U.S. Home Price Index vs Real Median Household Income | CSUSHPINSA | MEHOINUSA672N |
| Fed Total Assets vs S&P 500 | WALCL | SP500 |
| Consumer Sentiment vs S&P 500 | UMCSENT | SP500 |
| National Debt vs S&P 500 | GFDEBTN | SP500 |
| Real Average Hourly Earnings vs CPI | AHETPI | CPIAUCSL |
| 10-Year Treasury Yield vs S&P 500 | GS10 | SP500 |
| Labor Force Participation vs Unemployment Rate | CIVPART | UNRATE |
| Rent of Primary Residence vs Real Wages | CUUR0000SEHA | AHETPI |
| Student Loan Debt vs College Enrollment | SLOAS | TLAENROLL |
| Oil Prices vs Gasoline Prices | DCOILWTICO | GASREGCOVW |
| Corporate Debt vs Federal Funds Rate | BCNSDODNS | FEDFUNDS |
| Home Ownership Rate vs Home Prices | RHORUSQ156N | CSUSHPINSA |
| Personal Consumption vs Disposable Income | PCE | DPIC96 |
| Trade Deficit vs Dollar Index | BOPGSTB | DTWEXBGS |
| Manufacturing Employment vs Services Employment | MANEMP | SRVPRD |
| Bank Credit vs Federal Funds Rate | TOTBKCR | FEDFUNDS |
| Median Home Price vs Median Rent | MSPUS | CUSR0000SEHA |
| Job Openings vs Hires Rate | JTSJOL | JTSHIR |
| Delinquency Rate vs Credit Card Debt | DRCCLACBS | REVOLSL |
| Velocity of Money vs Inflation | M2V | CPIAUCSL |
| Nonfarm Payrolls vs GDP Growth | PAYEMS | GDP |
| Federal Deficit vs Interest Rates | FYFSD | FEDFUNDS |
| Real Estate vs Stock Market Returns | CSUSHPINSA | SP500 |
| Healthcare Spending vs Life Expectancy | HLTHSCPCHCSA | — |
| Auto Loan Debt vs Auto Sales | DTCTHFNM | TOTALSA |
| Income Inequality (Gini) vs Corporate Profits | SIPOVGINIUSA | CP |
| Small Business Confidence vs GDP | NFIB | GDP |
| Housing Starts vs Building Permits | HOUST | PERMIT |
| Import Prices vs CPI | IR | CPIAUCSL |
| Retail Sales vs Consumer Confidence | RSXFS | UMCSENT |
| Productivity vs Real Wages | OPHNFB | AHETPI |
| Child Poverty Rate vs SNAP Enrollment | — | — |
| College Tuition vs Median Income | CUSR0000SEEB | MEHOINUSA672N |
| Agricultural Prices vs Food CPI | PPIACO | CUUR0000SAF1 |
| Gold vs Dollar Index | GOLDAMGBD228NLBM | DTWEXBGS |
| Venture Capital vs IPO Activity | — | — |
| Tax Revenue vs Federal Spending | MTSR133FMS | MTSE133FMS |
| Mortgage Delinquency vs Home Prices | DRSFRMACBS | CSUSHPINSA |
| Part-Time Employment vs Full-Time | LNS12600000 | LNS12500000 |
| Wage Growth vs Inflation | AHETPI | CPIAUCSL |
| Trucking Industry vs Retail Sales | TRUCKD11 | RSXFS |
| Business Bankruptcies vs Interest Rates | — | FEDFUNDS |
| Government Employment vs Private Employment | CES9091000001 | USPRIV |
| Broadband Adoption vs GDP | — | GDP |
| U.S. vs China GDP Growth | GDP | — |

---

## Caption Language Reference

**Use**: shows, illustrates, moved, diverged, remained stable, outpaced, lagged, tracked, peaked, declined

**Avoid**: predictions ("this means rates will..."), prescriptive language ("you should..."), emotional/hype words ("insane", "crazy", "shocking"), unsupported causal claims

**Caption template**:
```
[Observation]: [Series A] [verb] while [Series B] [verb] between [year] and [year].
[Explanation]: [One-sentence context or mechanism.]
[Boundary]: Data: FRED, monthly, [date range]. [Any methodology note.]
```
