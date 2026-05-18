# Section 3 · Quantitative Stress Test

**Audience:** CFO, treasurer, audit committee, board financial expert. **Length:** 4–8 pages plus annex. **Tone:** numerical, transparent.

## Purpose of this section

The stress test answers a single board question: *"If we had made this allocation N years ago, what would have happened to our treasury, our earnings, and our covenants?"* Three scenarios are modelled by default: 1.0%, 2.5%, and 5.0% of treasury.

The stress test is the most-challenged section of any treasury memo. Every input must be auditable. Every formula must be replayable from the spreadsheet in `analysis/`.

## Methodology

### Inputs

For each scenario:

| Input | Source | Frequency |
|---|---|---|
| Company treasury balance, last 32 quarters | Quarterly filings | Quarterly |
| Company EBITDA, last 32 quarters | Quarterly filings | Quarterly |
| Company net debt, last 32 quarters | Quarterly filings | Quarterly |
| BTC/EUR daily close | Public oracle (CoinMetrics or Kraken) | Daily |
| Reference equity index daily close | Bloomberg or Refinitiv | Daily |
| Company share-price daily close | Helsinki Nasdaq Nordic | Daily |
| Company debt covenants (if any) | Loan agreements | One-time |

### Methodology — per scenario

For each candidate allocation percentage X (1.0%, 2.5%, 5.0%):

1. **Acquisition window.** Model the allocation as acquired in 12 equal monthly tranches starting at quarter Q-32 (8 years ago).
2. **Mark-to-market.** Re-mark the BTC position at every quarter-end using BTC/EUR daily close.
3. **Treasury impact.** Compute treasury balance under both scenarios: (a) historical reported, (b) historical reported less cash used for BTC acquisition plus BTC mark-to-market.
4. **Earnings impact.** Under IFRS 9 fair-value-through-P&L or IAS 38 fair-value-option (depending on chosen accounting policy — see Section 5), compute the quarterly fair-value gain/loss flowing through P&L. Compute EBITDA volatility (standard deviation of quarterly EBITDA) under both scenarios.
5. **Covenant impact.** Re-test each covenant trigger at every quarter-end under both scenarios. Flag any breach.
6. **Drawdown.** Identify the peak-to-trough decline of the allocation, of total treasury, and of equity book value attributable to the allocation. Report each at maximum and at the 95th-percentile worst quarter.

### Outputs to report

For each scenario:

- Allocation in absolute € at acquisition date and at current quarter.
- Cumulative gain/loss in absolute € and % through current quarter.
- Maximum quarterly drawdown in € and as % of equity.
- EBITDA volatility delta (bps).
- Number of quarters in which a covenant came within 50 bps of breach.
- Number of quarters in which a covenant breached (target: zero across all scenarios at 5%).

## Sensitivity tests

Run each scenario under three additional cuts:

1. **Acquisition timing.** Single-tranche acquisition vs 12-month DCA vs 24-month DCA — compare the cumulative outcome and the maximum drawdown.
2. **BTC volatility regime.** Re-run with BTC drawdown profile extended to 2014–2018 historical worst-case (~85% peak-to-trough). Most boards want to see the worst-realised historical experience.
3. **Currency hedging.** Re-run with EUR-denominated reporting vs USD-denominated reporting if the company has material FX exposure.

## The decision plot

Every stress test concludes with a single board-readable plot: *cumulative treasury balance over 8 years, three lines (1.0% / 2.5% / 5.0% allocation), with shaded historical drawdown bands*. If the board cannot recall any other chart from the memo, they should recall this one.

## Drafting notes

- **Every formula referenced in this section must exist in `analysis/stress-test-input-template.csv` and `analysis/stress-test-methodology.md`.** No black-box numbers.
- **Report ranges, not point estimates.** "Cumulative gain ranges from €X to €Y depending on acquisition window timing."
- **Do not assume a forward BTC return.** The stress test is backward-looking only. Forward-looking modelling belongs in a different document.
- **Use the company's actual treasury history, not the sector average.** Allocations are decisions about the company's specific balance sheet.
