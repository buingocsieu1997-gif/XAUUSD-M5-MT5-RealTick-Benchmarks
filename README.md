# XAUUSD M5 MetaTrader 5 (MQL5) — Real-Tick + 100ms Delay Stress-Test Benchmarks

> **100% Empirical MetaTrader 5 Strategy Tester Benchmarks (`Every Tick Based on Real Ticks` + `100ms` Execution Delay) on XAUUSD (Gold) M5.**
> 🎁 **Free Demo-Only Trial (`$0+`) + Full 2-Year Report:** [Download Free Demo on Gumroad](https://sieubuiquant.gumroad.com/l/free-xauusd-m5-mt5-ea-demo)
> 🚀 **Official Storefront (Instant `.ex5` + `.set` Delivery):** [https://sieubuiquant.gumroad.com/](https://sieubuiquant.gumroad.com/)

---

## Why This Research Matters
Most Gold (XAUUSD) M5 trading bots look great on 3-month `1m OHLC` tests, then blow up when tested across **1–2 full years of real tick data with 100ms execution slippage**. We stress-tested 25+ architectures (Fixed TP, Trailing Stops, Counter-Trend Grids, BuyStop/SellStop OCO Breakouts, Simultaneous Buy+Sell Hedges, Rebate Churning, and Zone Recovery) on real KVB Prime MT5 tick history (`Model=4` + `ExecutionMode=100`).

Below are the **3 architectures that survived and achieved consistent risk-adjusted growth**.

---

## Verified Benchmark Summary (`Model=4` Real Ticks + `100ms` Delay)

| Expert Advisor | Core Architecture | Period | Trades | Win% | Profit Factor | Max DD | Recovery | Instant Download |
|---|---|---|---:|---:|---:|---:|---:|---|
| **SieuBui Gold PropFirm M5** | HMA 20 + Tick Vol 2.2x + H1 EMA50 + ATR Partial TP/BE + `-2%` Daily Loss Guard *(Zero Grid/Martingale)* | **2 Years** (`2025.01–2026.12`) | 341 | 55.13% | 1.26 | **5.45%** | 2.42 | [Get PropFirm M5 ($59)](https://sieubuiquant.gumroad.com/l/xauusd-m5-propfirm-mt5-ea) |
| **SieuBui Gold CentGrid M5** | H1 EMA50 + M5 RSI Extreme + Expanding ATR Step (`1.15x`) + Gentle `1.35x` Mult | **1 Year** (`2025.12–2026.12`) | 234–615 | 73.8–76.5% | **2.34–2.79** | **5.16%** (Safe) | 2.71–2.79 | [Get CentGrid M5 ($49)](https://sieubuiquant.gumroad.com/l/xauusd-m5-centgrid-mt5-ea) |
| **SieuBui Gold ZoneRecovery M5** | H1 EMA50 + M5 RSI + Pending `BuyStop/SellStop` Zone Recovery (Capped 5 Flips + Hard Stop) | **1 Year** (`2025.12–2026.12`) | 731 | 68.95% | 1.25 | **8.76%** | **4.82** | [Get ZoneRecovery M5 ($49)](https://sieubuiquant.gumroad.com/l/xauusd-m5-zonerecovery-mt5-ea) |
| **SieuBui Gold CompoundQuant M5** | Auto-Compounding Lot + DD Brake + Margin Guard + H1 EMA50 + M5 RSI + Expanding ATR Step | **16 Months** (`2025.08–2026.12`) | 376–527 | 75.0–76.9% | **2.24–2.31** | **36.4–42.6%** EqDD *(8.7–9.3% BalDD)* | 1.19–2.04 | [Get CompoundQuant ($59 / $79)](https://sieubuiquant.gumroad.com/l/xauusd-m5-compoundquant-mt5-ea) |
| **💎 3-in-1 Complete Bundle** | All 3 Verified EAs + 5 `.set` Presets + EN/VI Setup Guide *(Save $58)* | All Above | — | — | — | — | — | [Get 3-in-1 Bundle ($99)](https://sieubuiquant.gumroad.com/l/xauusd-m5-mt5-ea-bundle) |

---

## Verified MT5 Strategy Tester Equity Curves

### 1. Prop-Firm Ready (`PF3` — 2 Full Years Real Ticks + `100ms`, `$100k`, `0.5%` Risk)
![PropFirm M5 2Y Real Tick Curve](PF3_2Y_RealTick_100ms.png)

### 2. Smart Expanding-Step CentGrid (`CG9` — 1 Full Year Real Ticks + `100ms`, `PF 2.34`)
![CentGrid M5 1Y Real Tick Curve](CG9_1Y_RealTick_100ms.png)

### 3. Pending BuyStop/SellStop Zone Recovery (`HS4` — 1 Full Year Real Ticks + `100ms`, `Recovery 4.82`, `MaxDD 8.76%`)
![ZoneRecovery M5 1Y Real Tick Curve](HS4_1Y_RealTick_100ms.png)

### 4. Auto-Compounding Engine (`CGQ_5k_Balanced` & `CGQ_10k_LowDD` — 16 Full Months Real Ticks + `100ms`)
- **Balanced Edition ($59) — `$5,000` Standard USD (or `$50` Cent = `5,000 USC`):** 376 trades | Win 76.86% | **PF 2.24** | **+$2,302.16 (+46.0%)** | BalDD **8.68%** | EqDD **36.40%** | **17/17 calendar months positive**
- **Pro Scale Edition ($79) — `$10,000` Standard USD (or `$100` Cent = `10,000 USC`):** 527 trades | Win 74.95% | **PF 2.31** | **+$9,305.46 (+93.1%)** | BalDD **9.30%** | EqDD **42.55%** | Recovery **2.04** | Sharpe **2.02** | **17/17 calendar months positive**
- *Important Capital Sizing Notice:* **NOT recommended for `$1,000` Standard USD accounts** (tested `$1,000` Standard failed at `PF 0.66`). Use a **Cent account** if capital is under `$5,000`.

![CompoundQuant M5 Balanced $5k 16M Real Tick Curve](CGQ_5k_Balanced.png)
![CompoundQuant M5 Pro Scale $10k 16M Real Tick Curve](CGQ_10k_LowDD.png)

---

## Custom MQL5 / Pine Script v5 Development & Real-Tick Backtesting
Need your own trading rules coded into a clean, zero-error **MetaTrader 5 (MQL5) Expert Advisor** or **TradingView Pine Script v5** script — or want your existing EA stress-tested on 1–2 years of Real Ticks + 100ms?

- **Direct Fixed-Price Service (`$49 / $149 / $299`):** [Order Custom Coding & Backtest](https://sieubuiquant.gumroad.com/l/custom-mt5-ea-coding-backtest)
- **Hire on Upwork:** [SieuBui Quant Upwork Profile](https://www.upwork.com/freelancers/~013cf0f355d2edfb6c)
- **Earn 35% Affiliate Commission (`$15–$95/sale`):** [Join Gumroad Affiliate Program](https://sieubuiquant.gumroad.com/affiliates)

See [SETUP_GUIDE_EN_VI.md](SETUP_GUIDE_EN_VI.md) for quick 3-step MT5 installation instructions (English & Vietnamese).

*Disclaimer: Software tools and historical backtest research for technical analysis and educational purposes only — not financial advice. Past performance does not guarantee future results. Always test on a Demo account first.*
