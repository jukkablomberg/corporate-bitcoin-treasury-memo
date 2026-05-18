# Stress-Test Methodology

This file documents the input columns, the derived computations, and the output metrics for the corporate Bitcoin treasury stress test. The companion input file is `stress-test-input-template.csv`; fill that file with the company's quarterly history before running the stress test.

## Input columns

| Column | Type | Source | Notes |
|---|---|---|---|
| `quarter` | string `YYYYQX` | — | 32 quarters of history recommended (8 years) |
| `cash_eur_m` | numeric, € millions | Quarterly filings | Cash and cash equivalents at quarter-end |
| `ebitda_eur_m` | numeric, € millions | Quarterly filings | Reported EBITDA for the quarter |
| `net_debt_eur_m` | numeric, € millions | Quarterly filings | Total debt less cash |
| `share_price_eur` | numeric, € | Helsinki Nasdaq Nordic | Quarter-end close |
| `sector_index` | numeric | Bloomberg or Refinitiv | Reference sector index quarter-end close |
| `btc_eur_close` | numeric, € | CoinMetrics or Kraken | BTC/EUR quarter-end close |
| `notes` | string | — | Free text for explanatory annotations |

## Derived computations

For each quarter `t` and each candidate allocation X (1.0%, 2.5%, 5.0%):

### 1. Acquisition schedule

Allocation acquired in 12 equal monthly tranches starting at `t = -32` (8 years ago).

```
target_eur(X) = cash_eur_m(t=0) * X / 100
tranche_eur = target_eur(X) / 12
acquisition_btc(month_i) = tranche_eur / btc_eur_close(month_i)
```

Cumulative BTC acquired by quarter `t`:

```
btc_held(t) = SUM of acquisition_btc for all months <= t
```

### 2. Mark-to-market at quarter `t`

```
mtm_eur(t) = btc_held(t) * btc_eur_close(t)
cost_base_eur(t) = SUM of (tranche_eur) for all completed tranches at t
unrealised_gain_eur(t) = mtm_eur(t) - cost_base_eur(t)
```

### 3. Treasury impact

```
treasury_actual(t) = cash_eur_m(t)
treasury_pro_forma(t) = cash_eur_m(t) - cost_base_eur(t) + mtm_eur(t)
treasury_delta_pct(t) = (treasury_pro_forma - treasury_actual) / treasury_actual * 100
```

### 4. Earnings impact (Path C only — FVTPL)

```
ebitda_delta_pct(t) = unrealised_gain_eur(t) - unrealised_gain_eur(t-1)
ebitda_volatility_baseline = stdev(ebitda_eur_m over 32 quarters)
ebitda_volatility_scenario = stdev(ebitda_eur_m + ebitda_delta_eur_m over 32 quarters)
```

### 5. Drawdown analysis

For each scenario:

```
max_drawdown_pct = min over all t of (mtm_eur(t) - peak_mtm_eur(<=t)) / peak_mtm_eur(<=t)
worst_quarter_pct = min over all t of (mtm_eur(t) - mtm_eur(t-1)) / mtm_eur(t-1)
```

### 6. Covenant impact

For each covenant in the company's loan agreements, recompute the covenant ratio at every quarter-end using:

```
treasury_pro_forma(t)  -- if covenant tests cash position
net_debt(t) - delta_due_to_btc -- if covenant tests gross or net leverage
ebitda_scenario(t) -- if covenant tests interest cover
```

Flag any quarter where the scenario figure breaches or comes within 50 bps of breach.

## Output metrics per scenario

The headline outputs for the board memo:

1. Cumulative gain / loss over the 8-year window, expressed in € millions and as % of starting treasury.
2. Maximum drawdown in € and as % of equity book value at the trough.
3. EBITDA volatility delta (only under Path C).
4. Count of quarters with covenant breach risk.
5. Probability-weighted outcome — optional, requires forward-looking BTC return assumption that should not be in the memo. Backtest only.

## Sensitivity tests

Each scenario should be re-run under:

1. **Single-tranche acquisition** (rather than 12-tranche DCA). Tests whether the DCA discipline materially changes outcomes.
2. **24-month DCA**. Tests sensitivity to acquisition window length.
3. **BTC volatility regime stretched to 2014–2018 worst-case drawdown** (~85% peak-to-trough). Tests the worst historical realisation.
4. **USD-denominated** treasury for companies with material USD exposure.

## Implementation note

The stress test is intentionally implemented as a CSV plus this methodology document, not as an `.xlsx` file with embedded formulas. This is deliberate:

- The methodology is version-controlled and diffable in git.
- Contributors can propose formula changes via pull request.
- The output spreadsheet that lands in a board memo is the engagement deliverable, generated from the methodology — not the methodology itself.

For a working engagement, the methodology is implemented in Python (pandas / numpy) or Excel against the filled-in input CSV. Both are equally valid and produce identical output if the methodology is followed.
