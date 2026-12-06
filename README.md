# Tariff Announcements and the Canadian Dollar: An Event Study

Live dashboard: https://tariff-dashboard.lovable.app

## Question
How did USD/CAD respond to U.S. tariff announcements on Canada (2024-2026), after
accounting for broad U.S. dollar moves?

## Headline results
<!-- Fill in AFTER rerunning the analysis. One table, 3-5 rows, one line of interpretation. -->
| Event | Date | Abnormal return, day 0 | CAR [0,+5] | p-value |
|-------|------|------------------------|------------|---------|
| Nov 2024: 25% tariff threat | 2024-11-26 | +0.525 | +0.362 | 0.470 |
| Feb 2025: tariff order signed | 2025-02-03 | +0.442 | -1.162 | 0.031 |
| Feb 2025: 30-day pause announced | 2025-02-04 | -1.338 | -1.599 | 0.016 |
| Mar 2025: tariffs take effect | 2025-03-04 | +0.367 | +1.086 | 0.045 |
| Mar 2025: USMCA-goods exemption | 2025-03-06 | -0.250 | +0.144 | 0.800 |
| Aug 2026: escalation to 50% | 2026-08-24 | +0.513 | +0.397 | 0.428 |
| Sep 2026: Canadian countermeasures | 2026-09-08 | -0.350 | +0.244 | 0.656 |

Tariff escalations weakened the loonie on the day (Nov 2024 and Aug 2026 both about +0.5%, each significant on day 0), but the moves mostly reversed within the week - only the Feb 2025 pause (CAR -1.60%, p = 0.016) and tariffs taking effect in March (CAR +1.09%, p = 0.045) show significant 6-day cumulative effects. Only 2 of 7 CARs are significant at 5% by the placebo test.

## Data
- Bank of Canada Valet API, daily rates (FXUSDCAD, FXEURCAD, FXGBPCAD, FXAUDCAD, FXJPYCAD)
- Pulled by `fetch_data.py`. Re-run it to refresh.
- Event dates and sources: see `docs/events.md` (each date linked to a primary source)

## Method
1. Daily log returns of USD/CAD (levels are non-stationary; ADF test in `docs/diagnostics.md`)
2. Market-model benchmark: USD/CAD returns regressed on USD cross-rate returns
   (EUR, GBP, AUD, JPY) over a pre-event estimation window
3. Abnormal and cumulative abnormal returns around each event, Newey-West HAC inference
4. Robustness: alternative windows, alternative control currencies, placebo dates
5. Forecast benchmark: ARIMA vs random walk vs drift, rolling-origin evaluation, Diebold-Mariano test

## Reproduce
```
pip install -r requirements.txt     # Python
Rscript -e "renv::restore()"        # R
python fetch_data.py
Rscript event_study.R
python forecast_model.py
```

## Repo layout
```
data/        fx_daily.csv, fx.sqlite
sql/         returns.sql (window-function returns + rolling volatility)
output/      figures and result tables
docs/        events.md, diagnostics.md, report.pdf
```

## Limitations
<!-- Keep this honest and specific: confounding events, small samples, what a control cannot fix. -->

Not affiliated with the Bank of Canada or Statistics Canada.
