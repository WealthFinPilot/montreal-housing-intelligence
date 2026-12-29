# Montreal Housing Intelligence

**Where can a first-time buyer still afford to buy on the Island of Montreal, and on what income?**

Find this project on my portfolio: **[Montreal Housing Intelligence](https://sebastienoger.ca/projets/montreal-housing)**

![Affordability page of the Power BI report: map of the island, share of tracts within reach, trend since 2019](docs/img/report-2-affordability.png)

**[Open the interactive report](https://sebastienoger.ca/projets/montreal-housing/)** · [Method](docs/methodology.md) · [Limitations](docs/limitations.md)

On the median income of their neighbourhood, with the minimum down payment, in the second quarter of 2026:

- **a couple** passes the lending test for the median condo in **78.1 %** of the 512 census tracts that could be evaluated;
- **a person living alone** passes it in **0.8 %** of them.

<sub>Market figures on screen: Source : APCIQ par le système Centris.</sub>

## The problem

A couple finds a condo in the neighbourhood where they already rent. The price is public and so is the mortgage rate. Neither one says whether a household like theirs can still buy there.

The answer is scattered across four publishers that do not describe the same thing. Prices come in quarterly PDF reports, for 18 large sectors. Incomes come from the census, for 541 small tracts, and date from 2020. Rates move every week.

Joined carelessly, these sources give a clear and wrong answer:

- **Old incomes against today's prices.** The share of tracts within reach of a couple seems to fall from 93.2 % to 35.0 % since 2019. With incomes restated for inflation, it goes from 92.5 % to 78.1 %.
- **The usual price-to-income ratio.** Between late 2021 and late 2023 it improved, while the share of tracts within reach dropped from 82.8 % to 56.3 %. The ratio ignores interest rates.

For a buyer, that is the difference between giving up too early and committing to a loan the bank will refuse.

## What the report does

It applies the published mortgage lending rules, tract by tract, then shows where the median household passes.

![First-time buyer page: income and down payment sliders, map of the sectors within reach](docs/img/report-3-first-time-buyer.png)

Buyers enter their own income and down payment, and the map shows which neighbourhoods are within reach. A down payment below the legal minimum is refused instead of producing a number.

Two other pages follow the market since 2019 and the interest rates. [See the four pages](docs/report.md) or read [the six findings](docs/findings.md).

## My role

- **I decided** the question, the sources, the lending rules to apply, and what the figures must not be made to say.
- **I built** the Power BI report: model, measures and layout.
- **I accepted** it card by card, against values recomputed from the database.
- **An AI assistant wrote** most of the Python, SQL and dbt code, under my direction and against tests.

## How it is built

![Pipeline: four public publishers, Python, PostgreSQL, dbt, then Power BI, triggered every Monday by n8n](docs/img/pipeline-overview.png)

Python reads the sources, **PostgreSQL/PostGIS** stores them, **dbt** turns them into tested tables, and **Power BI** displays the result. n8n refreshes the database every Monday; I republish the report by hand.

The details are in [the architecture document](docs/architecture.md).

## How it is checked

- **500 automated tests**: 321 on the data, 179 on the Python code.
- **Tests that have been seen to fail.** I had values corrupted on purpose, to confirm that the right test catches them.
- **Observed, calculated or assumed**: every figure carries its status in the database.
- **Public data only.** Every source is listed with its licence in [the source matrix](docs/data-sources.md).

## How to read the results

- "78.1 % of tracts" is not "78.1 % of Montrealers". It compares two medians in each tract.
- The income required is a minimum: property tax, heating and condo fees are not included, so the real share is lower.
- Prices are known by sector, not by street.

[All 21 limitations](docs/limitations.md) state what each one forbids concluding.

## Run it yourself

You need Docker and Python 3.12 or later. The data downloads from the public sources, with no credentials. Follow [the installation guide](docs/reproduce.md).

## Licence and contact

The code is under the [MIT licence](LICENSE). The data keeps the licence of each publisher:

- Bank of Canada data is reproduced under [its terms](https://www.bankofcanada.ca/terms/). The Bank is not responsible for any use made of it here.
- Source: Statistics Canada. Reproduced and distributed on an as-is basis with the permission of Statistics Canada.
- Ville de Montréal open data is used under CC BY 4.0.
- APCIQ figures are shown for a non-commercial project and never redistributed as data. See [the terms followed](docs/apciq.md).

[sebastienoger.ca](https://sebastienoger.ca) · [GitHub](https://github.com/WealthFinPilot)
