# Tariff-Dollar Decoupling
### Extracting the Geopolitical Dollar Risk Premium via Real Yield Decomposition

Companion notebook to the [Volmageddon blog post](https://substack.com/@volmageddon).

## What this does
Decomposes daily broad dollar moves into three rate factors using FRED data:
- 10Y TIPS real yield (DFII10)
- 10Y breakeven inflation (T10YIE)
- 2s10s yield curve slope (DGS10 - DGS2)

The OLS residual, z-scored over the full sample, is the **Geopolitical Dollar 
Risk Premium (GDRP)** - the dollar move unexplained by rates. Persistently 
negative readings indicate safe-haven erosion or de-dollarization risk.

## Data
All series pulled from [FRED](https://fred.stlouisfed.org/) via `fredapi`. 
Free API key required - register at fred.stlouisfed.org.

## Requirements
pip install fredapi statsmodels pandas numpy matplotlib plotly

## Structure
| Cell | Description |
|------|-------------|
| 1–2  | Dependencies and plot theme |
| 3–5  | FRED data pull, alignment, daily changes |
| 6–7  | Fisher decomposition identity check (Figure 1) |
| 8–9  | 60-day rolling OLS and R² (Figure 2) |
| 10–11 | GDRP extraction and main visualisation (Figure 3) |
| 12   | Crisis event study (Figure 4) |
| 13   | Current regime dashboard |

## Key results (April 2026)
- Full-sample R² = 0.060 - rates explain ~6% of daily dollar variance
- December 2024 rolling R² peak = 0.464 (post-election rates-driven regime)
- Tariff Shock (Apr 2025) post-event GDRP = **-0.50σ** - deepest safe-haven impairment in sample
- Iran War (Feb 2026) post-event GDRP = **+0.29σ** - reflex recovered but not complete
