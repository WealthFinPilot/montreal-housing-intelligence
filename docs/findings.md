# What it found

Every figure below is a **share, a count, a rate or a change**. None is a price.
That is a rule, not modesty: the market figures come from APCIQ, the repository's
text never distributes them, and a price-to-income ratio multiplied by a published
census income would give the price back. The rule and the check that enforces it
are in [`docs/limitations.md`](limitations.md) section 4; what the dashboard
shows, and under which terms, is in [`docs/apciq.md`](apciq.md) section 1.

All figures were measured against the live database on 2026-09-14. Those of
sections 1, 4 and 5 were measured again on 2026-12-29, after the missing weeks of
the contracted rate had arrived (section 5).

## 1. On a median income, one person is shut out almost everywhere

Share of the island's census tracts where the **median household of that
profile** clears the lending test for **the median property of its sector**,
with the minimum down payment and no other capital — 2026 Q2:

| Property type | Tracts evaluated | Couple | All households | One person |
|---|---|---|---|---|
| Condominium | 512 | **78.1 %** | 31.8 % | **0.8 %** |
| Single-family | 395 | 4.3 % | 5.3 % | 0.0 % |
| Plex | 317 | 0.6 % | 0.3 % | 0.0 % |

In **99.2 % of census tracts**, a single person on their neighbourhood's median
income cannot buy their sector's median condominium.

Two things this table does **not** say. It is not "X % of Montrealers": it
compares two medians per tract, never a population. And it is **optimistic**:
the lending test counts property tax, heating and condo fees, and this model has
none of the three, so the real share is lower.

## 2. Three quarters of the apparent collapse is a frozen income

The only income published below the metropolitan level is the 2021 census, for
income year 2020. Read as is, the condominium share for a couple falls from
**93.2 % to 35.0 %** between 2019 Q2 and 2026 Q2. Restated into dollars of each
quarter by the Montréal CPI, it falls from **92.5 % to 78.1 %**.

The market did deteriorate — the 2022 Q2 break survives the restatement, at
**−9.6 points in a single quarter** — but most of the fall shown in 2020 dollars
is six years of inflation applied to prices and not to incomes. The report
displays the restated figure, calls it a **theoretical** median income on screen,
and keeps the 2020 reading one tooltip away.

## 3. The price-to-income ratio would have told the opposite story

| Condominium · couple | Qualifying rate | Median price-to-income | Tracts within reach |
|---|---|---|---|
| 2021 Q4 | 5.25 % | *(baseline)* | 82.8 % |
| 2023 Q4 | 7.59 % | **−4.5 %** | **56.3 %** |

The standard affordability ratio **improved** while a quarter of the island's
tracts dropped out of reach. A ratio is a division and contains no interest
rate. That is why the report's map colours the **income shortfall** in dollars,
which passes through the qualifying rate, rather than the ratio.

## 4. A sector average hides most of the answer

APCIQ publishes prices for 18 sectors; incomes vary within them. **58.4 % of the
variance in tract median income sits inside a sector**, not between sectors.
Consequence on 2026 Q2, condominium, couple: in **14 of the 17 sectors** with a
published price, some tracts are within reach and others are not — at one and
the same price. A model at sector grain would have issued one verdict per sector
and been wrong on a large part of each.

## 5. Which rate series you pick moves the answer by nearly two points

The Bank of Canada publishes a **posted** 5-year rate, the one banks advertise,
and a **contracted** 5-year rate for high-ratio mortgages — exactly the loan a
buyer with the minimum down payment takes. On 2026 Q2: **6.090 % against
4.256 %, a 1.83-point gap.** The model computes on the contracted rate and keeps
both on the same row.

That contracted series is weekly, but since June 2026 it has reached the project
**in batches, months late**. Nothing came after 2026-06-02 until 12 weeks arrived
together on 2026-09-28, then 13 more on 2026-12-21. The late weeks moved the
2026 Q2 rate from 4.247 % to 4.256 %, and the plex share for a couple from 0.9 %
to 0.6 %: [limitation 10](limitations.md) says what that forbids.

## 6. What the sources turned out to be

- **APCIQ's quarterly figures are a vintage.** Its published 12-month total is
  smaller than the sum of its own four quarters, and at island level it is
  **never** larger — 0 windows out of 78. Summing four quarters does not
  reproduce APCIQ's annual figure, so the 12-month figures live in a separate
  table that no slicer can add up.
- **Four editions contradict themselves.** Three of them have active-listing
  counts that reconcile nowhere. They are loaded with their verdict attached
  rather than refused, because refusing them would destroy the only trace of
  the defect.
- **The island is census division 2466** — 16 subdivisions for 16
  municipalities. It is delimited by a published code, with no spatial join.
- **In the census income table, "not applicable" prints the digit `0`.** Read
  naïvely it produces 18 404 median incomes of 0 $ per measure on the
  Montréal CMA; only the symbol column separates them from genuine zeros.
