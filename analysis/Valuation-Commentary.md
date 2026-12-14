# Safaricom: simple valuation view

Educational exercise using public data. Not investment advice. Workings with live formulas: `data/Safaricom-Simple-Valuation-View.xlsx`.

## Method

I used a conservative, public-data approach with three simple methods, each run for a bear, base and bull case:

1. **P/E:** next-year EPS times a target P/E.
2. **EV / EBITDA:** next-year EBITDA times a target multiple, minus net debt, divided by shares.
3. **Dividend discount (Gordon growth):** next dividend divided by (cost of equity - dividend growth).

Using three methods avoids relying on one number. The assumptions sit in yellow cells so anyone can change them.

## Where the market prices Safaricom (price KES 33.75, 9 Dec 2026)

| Measure | Value |
|---|---|
| Market capitalisation | about KES 1.35 trillion |
| P/E | 14.1x |
| Dividend yield | 5.9% (payout 83%) |
| Price / Book | 5.9x |
| EV / EBITDA | 6.8x |

## Scenario results (KES per share)

| Method | Bear | Base | Bull |
|---|---|---|---|
| P/E | 24.0 | 31.7 | 40.3 |
| EV / EBITDA | 26.7 | 34.0 | 41.9 |
| Dividend discount | 16.0 | 23.6 | 36.0 |
| **Average** | **22.3** | **29.8** | **39.4** |
| vs price of 33.75 | -34% | -12% | +17% |

![Valuation range](../charts/valuation-range.png)

## Reading the results

- The base-case average sits about 12% below the current price. The price is closer to the bull case than the bear case, so the market is already expecting good results.
- The dividend method gives the lowest values. At a 15% cost of equity, today's price implies dividends growing about 8.6% a year for ever, which is demanding. It is also sensitive: a one-point change in the cost of equity moves the value a lot.
- Management's FY2027 EBIT guidance (KES 180-187B, about 23-28% above FY2026) is stronger than my base case assumes. If Safaricom meets it, the base case would look too cautious. I kept the model conservative on purpose.
- The business is strong (high margins, solid cash flow, a 5.9% dividend yield), so a value below the price does not mean a weak company. It means the price already reflects a lot of that strength.

## Key risks to the assumptions

- Ethiopia remains loss-making and carries foreign-currency debt.
- The 83% payout leaves less room to keep raising dividends.
- Cost of equity (14-17%) is my assumption, not a sourced figure.
- Target multiples are judgement calls based on the range seen in public data (about 11.5x-13.7x P/E).
- Net debt for EV ignores minority interests, and book value includes them.

## Sources

Safaricom FY2026 audited results and annual report (safaricom.co.ke); africanfinancials.com (share price 9 Dec 2026, annual report summary); stockanalysis.com (shares outstanding); marketscreener.com and simplywall.st (P/E context).
