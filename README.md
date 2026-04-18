# Ghost in the Machine — Grid Harmonics as a Market Leading Indicator

## Hypothesis

HFT firms cannot hide their compute load from the power grid. Every algorithmic 
trading burst draws a nonlinear current spike from the local electrical infrastructure, 
producing measurable distortion in the 5th harmonic frequency (~300Hz) of the power 
waveform. We propose that this harmonic signature precedes realized market volatility 
by approximately 8.5 seconds — detectable before price impact is visible in order flow.

---

## Repository Structure

| File | Description |
|------|-------------|
| `notebooks/grid_harmonics_analysis.ipynb` | Step 1: Physical simulation of the mechanism |
| `notebooks/grid_harmonics_realworld.ipynb` | Step 2: Real-world validation framework |
| `outputs/` | All generated plots |

---

## What Was Shown (Simulation)

- HFT compute bursts modelled as switched-mode power supply (SMPS) loads produce 
  clear 5th harmonic (300Hz) elevation above baseline
- Peak cross-correlation between h5 amplitude and realized volatility: **r = 0.644 
  at +8.5s lag** — harmonic leads vol, not vice versa
- Granger causality confirmed in simulation at short lags (<15s)
- Strategy backtest on simulated data: **Sharpe ~5300**, max DD ~0.006% 
  (note: synthetic data, not a live performance claim)
- Signal robust across entry thresholds 1.10–1.35× baseline h5 amplitude

## What Was Not Shown

The real-world validation notebook uses EIA PJM hourly regional load as a proxy. 
This instrument is **too coarse** — the NJ HFT data center load (~50–80 MW) is a 
~0.1% perturbation in a 90,000+ MW regional grid and is completely washed out at 
that aggregation level. The real-world Granger and correlation results are 
accordingly null, and this null is **uninformative rather than falsifying** — 
the measurement was never fine-grained enough to test the hypothesis.

---

## The Proposed Empirical Test

Direct validation requires **substation-level PMU data at sub-second resolution** 
from the Mahwah/Secaucus/Carteret NJ transmission corridor — where NYSE, Nasdaq, 
and CME colocations are physically situated.

### Hardware path (in order of cost):

| Tier | Hardware | Cost | Resolution |
|------|----------|------|------------|
| 1 | RTL-SDR dongle + wire antenna | ~$30 | EMI proxy only |
| 2 | USB Power Quality Meter | ~$150 | THD%, h5 amplitude at 1Hz |
| 3 | Raspberry Pi + SCT013 CT clamp + ADS1115 ADC | ~$100 | 860 SPS, 7 harmonics |
| 4 | GPS-synced PMU (SEL-3530) | ~$5,000 | 120 FPS, IEEE C37.118 |

Tier 3 is sufficient to test the mechanism. Clamp onto a neutral wire near any 
outlet in the Mahwah area, run FFT at 860 SPS, extract h5 amplitude, align to 
UTC, correlate against 1-min SPY realized vol.

---

## Key Outputs

### Simulation: h5 Harmonic vs Realized Volatility (8.5s lead)
![lag correlation](outputs/lag_correlation.png)

### Simulation: Strategy Backtest
![backtest](outputs/strategy_backtest.png)

### Real-World: SPY + PJM Grid Load Overview
![overview](outputs/realworld_overview.png)

### Real-World: Granger Causality (PJM hourly — null result, wrong instrument)
![granger](outputs/granger_causality.png)

---

## Limitations & Honest Assessment

1. **Simulation circularity**: the synthetic market data was constructed to respond 
   to HFT load events. The mechanism is physically coherent but the performance 
   numbers are not real-world claims.
2. **Resolution mismatch**: EIA/PJM hourly data cannot resolve the signal. The 
   real-world null is expected, not evidence against the hypothesis.
3. **Causal identification**: even with PMU data, isolating HFT load from broader 
   industrial/commercial load variation requires careful controls (time-of-day, 
   day-of-week, VIX regime, earnings calendar).
4. **Regulatory**: monitoring power infrastructure near financial data centers may 
   require permissions depending on jurisdiction.

---

## Data Sources

| Source | Used for | API key required |
|--------|----------|-----------------|
| yfinance | SPY 1-min OHLCV | No (network dependent) |
| EIA Open Data | PJM hourly demand | Free at eia.gov/opendata |
| PJM DataMiner 2 | PSEG zone 5-min load | Free at dataminer2.pjm.com |
| gridstatus (PyPI) | PJM real-time load | Free registration |

---

## Author

Madhav — B.Tech Mathematics & Computing, MIT Manipal (2025–2029)  
Research interests: mathematical finance, alternative data, theoretical CS