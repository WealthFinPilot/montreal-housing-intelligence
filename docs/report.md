# The report, page by page

**[→ sebastienoger.ca/projets/montreal-housing](https://sebastienoger.ca/projets/montreal-housing/)** —
the screenshots below are stills of it. Slicers, tooltips and the down-payment
slider only do their work in the live one.

Four pages in Power BI Desktop, reading the marts in Import mode. Each page was
accepted card by card against `scripts/report_oracle.py`, which recomputes from
the database what every visual must display — a visual can have the right shape
and the wrong number, and several of them did.

Screenshots taken on **2026-09-17**, all four on 2026 Q2, condominium. The
market figures on screen are **Source : APCIQ par le système Centris**, shown
here for a non-commercial project; this repository never redistributes them as
data, and no APCIQ figure appears in any of its text files.

## Market — what the market did

![Report page 1, Market](img/report-1-market.png)

Sales, median price, days on market and months of inventory, each compared with
**the same quarter one year earlier**: a quarter-on-quarter badge would have
measured a season rather than the market on three of those four metrics. Months
of inventory uses APCIQ's own definition — inventory over the average sales of
the past 12 months — and APCIQ's own thresholds, not the North American
convention. The bar chart shows each sector's price **relative to the island
median**, so its axis does not move from one quarter to the next, and carries the
sector's rank because a re-sorted order shows position but hides movement. The
map draws 36 shapes cut to land; several of them share one published sector, and
the note on the page says so.

## Affordability — can the people living there buy there?

![Report page 2, Affordability](img/report-2-affordability.png)

The share of the island's 541 census tracts where the median household of the
selected profile clears the lending test for the median property of its sector.
The income on screen is **theoretical**: the 2020 census median restated into the
dollars of the quarter by the Montréal CPI. It is a calculated figure, it carries
its own column, and the page says so permanently. The map colours each tract by
the **shortfall in dollars**, diverging at zero, rather than by a price-to-income
ratio — for the reason in [finding 3](findings.md#3-the-price-to-income-ratio-would-have-told-the-opposite-story): the ratio contains no interest rate.

## First-time buyer — what can you buy, and where?

![Report page 3, First-time buyer](img/report-3-first-time-buyer.png)

Two what-if parameters, income and down payment, drive the whole page. The
mortgage chain is recomputed in DAX at the entered down payment — legal minimum,
insurance premium, qualifying rate, payment, required income — and reproduces the
mart to the cent on every priced row, with zero divergence. A down payment below
the legal minimum for that price is **refused**, never computed: testing legality
before looking up the premium band removes the branch instead of guarding it.

## Rates — the rhythm of the market

![Report page 4, Rates](img/report-4-rates.png)

The three Bank of Canada series the project carries, and what each one is: the
policy rate, the rate lenders advertise, and the rate actually contracted on a
high-ratio loan — the one the model prices with. The gap between the last two is
a column to subtract, not a caveat to remember. The commentary says
**association**, over a window that contains a pandemic and one full rate cycle;
the report claims no cause.
