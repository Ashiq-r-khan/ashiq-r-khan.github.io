slug: dengue-data-to-stock-plan
title: From a dengue dashboard to a stock plan for 8 divisions
series: From my projects
date: 29 December 2026
iso: 2026-12-29
standfirst: How I went from the charts on a public dashboard to a weekly order for saline, ORS and mosquito repellent in every division of Bangladesh, and where the plan breaks.
excerpt: How I went from the charts on a public dengue dashboard to a weekly order for saline, ORS and repellent in all 8 divisions, and where the plan breaks.
---
In September 2023 the government decided to import [2 million bags of IV fluid](https://www.thedailystar.net/health/disease/news/tackling-dengue-govt-buy-2m-bags-iv-fluids-india-3423096), because saline ran short during the dengue outbreak. In October 2026 Rajshahi Medical College Hospital had been [short of saline for about two weeks](https://www.newagebd.net/post/miscellany/317744/saline-shortage-hits-rmch-patients-hard) while dengue and diarrhoea cases were rising.

A dengue forecast does not fix that by itself. A number like "12,673 admissions in two weeks" does not tell anyone how many bags to send to Khulna. So I did it in two projects. The [first one](../project.html?p=dengue) collects the data and forecasts admissions. The [second one](../project.html?p=dengue-stock) turns those forecasts into orders. This post walks through the whole chain.

::: note
Admissions, forecasts and population come from public data. **Stock, sales and lead times are simulated**, repellent demand is simulated too, and some numbers, like saline bags per patient, are my assumptions. This is a test of ordering rules, not a record of what any distributor did.
:::

## Step 1: Getting the data {#data}

The health directorate, DGHS, publishes dengue counts every day, but only as charts on a [dashboard](https://dashboard.dghs.gov.bd/). There is no export button. So I read the numbers out of the chart code in the page, one request per year from 2023 to 2026.

I saved every page untouched, with the download date in its name. The dashboard changes daily and can revise old numbers, so without a dated copy I could not trace a result back. Everything here rests on the copy from 1 October 2026.

That gave me 592,614 hospital admissions over 195 weeks, up to the week of 20 September 2026.

## Step 2: Repairing it {#repair}

The raw numbers could not go straight into a model. Some of what I found:

- The 2023 divisions were short by about 105,000 admissions. Dhaka had lost its two city corporations and Barishal reported zeros at its own peak. I rebuilt both from 176 daily press releases. That repair has [its own post](dengue-missing-admissions.html).
- 27 days have no report. I kept them as missing, because no report does not mean no patients.
- A spreadsheet had turned some age groups into dates, so ages 11 to 15 became "Nov-15". I mapped them back by rule.

Every change is written in a cleaning log with the number of cases it touched.

## Step 3: What the seasons look like {#seasons}

[[fig:dengue_years|Weekly dengue admissions in Bangladesh by year.|Hospital admissions from the DGHS dashboard, as national totals. 2026 stops at the week of 20 September, and the dashed part is my forecast for the four weeks after it.]]

There is one season a year, but it is not the same season each time. 2023 was about three times the size of 2024 or 2025. It peaked in mid September, and the next two years peaked in early November.

For stock planning this is the hard part. "Order what we sold last year" fails when the size and the timing both move.

## Step 4: Forecasting admissions {#forecast}

I forecast each division one to four weeks ahead with five models. I chose the settings on 2025 and tested on 2026, always in time order. Two simple guesses were the benchmark: repeat last week, and repeat the same week of last year.

| Forecast | Average error, 2025 | Average error, 2026 |
|---|---:|---:|
| Middle value of the five models | 60.7 | 49.3 |
| XGBoost | 53.1 | 61.6 |
| ARIMA with yearly waves | 105.4 | 44.3 |
| Repeat last week | 90.6 | 96.5 |
| Same week last year | 118.9 | 141.3 |

The error is in admissions per division and week, so lower is better. XGBoost led in 2025 and ARIMA led in 2026. No model won both years. I used the middle value of all five, which was never the best but had the lowest error over the two years together.

Each forecast also has a range that should hold the real number 80% of the time. That range matters more than the middle value in the next steps, because safety stock comes from being unsure.

## Step 5: From patients to products {#demand}

Hospitals admit patients, but distributors ship bags and sachets. I used one formula per product:

- **Saline** = admissions x 4 bags.
- **ORS** = (admissions x 5 outpatients + last week's admissions) x 10 sachets.
- **Repellent** = households x a normal weekly rate, raised when cases grow fast.

The 4, 5 and 10 are assumptions. For bags per patient I set 4, using the national treatment guideline as an anchor, and also ran 3 and 6. As a rough check, the saline formula gives 0.95 to 1.90 million bags for 2023. That is the same order of size as the 2 million bag import, which covered more than dengue.

## Step 6: How much to order {#order}

Orders go in once a week and take one week to arrive. So the stock has to last two weeks. The rule is short:

$$\text{order} = \text{expected demand} + \text{safety stock} - \text{stock in hand}$$

Safety stock is the extra for when the forecast is too low. I built it in two ways. The **range buffer** uses the forecast range, so a wide range means more extra stock. The **past error buffer** looks at how wrong the forecast was over the last 52 orders. The plan below uses the range buffer.

::: example illus Saline for Dhaka division, week of 27 September 2026
| | Bags |
|---|---:|
| Expected demand over two weeks | 39,831 |
| Safety stock | + 27,984 |
| Stock needed | 67,815 |
| Simulated stock in hand | − 37,312 |
| **Order** | **30,503** |
:::

## Step 7: Sharing it between the divisions {#allocation}

The same calculation for every division gives the plan for that week.

| Division | Saline, bags | ORS, sachets | Repellent, packets |
|---|---:|---:|---:|
| Dhaka | 30,503 | 464,734 | 1,630,463 |
| Chattogram | 14,737 | 222,176 | 1,409,631 |
| Khulna | 8,166 | 136,068 | 571,900 |
| Barishal | 7,417 | 116,916 | 300,090 |
| Rajshahi | 4,669 | 75,993 | 785,864 |
| Mymensingh | 2,892 | 47,620 | 391,392 |
| Rangpur | 2,776 | 43,827 | 734,817 |
| Sylhet | 422 | 6,276 | 385,672 |

Together that is 71,581 bags of saline.

And if there is not enough? Then every division gets the same share of its own need. With 80% of the supply, each one gets 80%, and 14,316 bags stay unmet. I thought about giving more to divisions with a higher death rate, but deaths are only published nationally, so I would have had to invent the weights.

## Step 8: Does it work? {#backtest}

I replayed 39 weeks of 2026 and let four ordering rules run side by side. Each rule could only see what was known in the week it ordered. Then I ran a second test, with an outbreak the size of 2023 that the forecast never sees coming.

[[fig:stock_rules|Share of saline demand each rule could serve.|Simulated stock, 1 week lead time, base assumptions. In the surprise outbreak admissions are 2.76 times the 2026 level while the forecasts stay as they were made.]]

**In the normal test the forecast helped, but not by much.** The two forecast rules served 99.5% and 94.3% of saline demand, against 92.4% for repeating last week. The 99.5% looks great until you see that this rule held 15,205 bags on average, against 8,565 for the other forecast rule and 8,751 for repeating last week. When I gave the rules the same average stock, the forecast with the past error buffer was only 1.3 to 2.2 points ahead of repeating last week, and most of that came from three weeks.

**In the surprise outbreak the forecast lost badly.** Repeating last week served 87.0%. The forecast rules served 63.7% and 56.5%. Repeating last week sees a surge one week later and reacts. A forecast that misses the surge keeps ordering for a normal year. The test is one sided on purpose, because in real life the forecast would be refitted as cases rose.

**And no rule can order stock that does not exist.** I also ran a 2023 sized season with weekly supply capped at the highest week of 2026 so far. This time the forecasts knew the outbreak was coming, and the best rule still fell from 99.2% to 71.6%.

## What I take from it {#lessons}

- **A better forecast is not automatically a better stock plan.** The model cut the forecast error by about half in 2026. At the same stock, that became one to two points of saline demand.
- **Compare rules at the same stock.** A rule that holds more will nearly always look better.
- **Watch last week's numbers too.** From these results I would use the forecast in a normal season and keep repeat last week as the alarm. I have not tested that combination.
- **Before a big season, supply is the question.** Once the national supply runs out, a smarter ordering rule does not help much.

It is one simulated season and it was still running when the data ended, so I would not call any of this proven. What it needs next is real stock and lead time records.

The code, all assumptions with their sources and the dashboard are on [GitHub](https://github.com/Ashiq-r-khan/Bangladesh-Dengue-Stock-Planning). You can also open the [dashboard as a PDF](../assets/reports/dengue-stock-dashboard.pdf). If you work in health supply and see something I got wrong, please tell me.
