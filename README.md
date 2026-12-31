# XAUUSD M5 MetaTrader 5 (MQL5) — Real-Tick + 100ms Delay Stress-Test Benchmarks

> **100% Empirical MetaTrader 5 Strategy Tester Benchmarks (`Every Tick Based on Real Ticks` + `100ms` Execution Delay) on XAUUSD (Gold) M5 — Unified 16-Month High-Volatility Audit (`2025.08.20 – 2026.12.26`).**
> 🎁 **Free Demo-Only Trial (`$0+`) + Full Audit Report:** [Download Free Demo on Gumroad](https://sieubuiquant.gumroad.com/l/free-xauusd-m5-mt5-ea-demo)
> 🚀 **Official Storefront (Instant `.ex5` + `.set` Delivery):** [https://sieubuiquant.gumroad.com/](https://sieubuiquant.gumroad.com/)
> 🎬 **Watch the 72-Second 16-Month Real-Tick Video Audit:** [Facebook Reel](https://www.facebook.com/reel/2413848229427880/) · [Live Video Preview on Gumroad Bundle](https://sieubuiquant.gumroad.com/l/xauusd-m5-mt5-ea-bundle) · [Whop Storefront](https://whop.com/sieubui-quant/)

---

## Why This Research Matters
Most Gold (XAUUSD) M5 trading bots look great on 3-month `1m OHLC` tests, then blow up when tested across **16+ months of real tick data with 100ms execution slippage**—including the **Oct 21–22, 2025 `-$292` Gold flash crash**. We stress-tested 25+ architectures (Fixed TP, Trailing Stops, Counter-Trend Grids, BuyStop/SellStop OCO Breakouts, Simultaneous Buy+Sell Hedges, Rebate Churning, and Zone Recovery) on real KVB Prime MT5 tick history (`Model=4` + `ExecutionMode=100`).

Below are our flagship **SieuBui Gold SMC Liquidity M5 (v2.1)** and the **4 v1.1 hardened architectures that survived our unified 16-month audit and achieved consistent risk-adjusted growth**.

> **v1.1 Safety Audit Upgrade:**
> - **ZoneRecovery M5 (v1.1):** Fixed a rollover orphan-leg close bug when baskets straddled daily rollover.
> - **CentGrid M5 (v1.1):** Recalibrated `CG9` from `0.06L` → `0.02L / 1.30x` multiplier to survive the **Oct 21–22, 2025 `-$292` Gold flash crash** with low drawdown.
> - **Execution & Basket Hardening (All EAs):** Added `SetAutoFilling()`, `HasEnoughMargin() > 1.15x` pre-trade margin guard, and profitable-first retry basket exit logic.

---

## Verified Benchmark Summary (`Model=4` Real Ticks + `100ms` Delay)

| Expert Advisor | Core Architecture | Period | Trades | Win% | Profit Factor | Max DD | Recovery | Net Return | Instant Download |
|---|---|---|---:|---:|---:|---:|---:|---|---|
| **SieuBui Gold SMC Liquidity M5 (v2.1)** | ICT FVG + Displacement + Session VWAP + Dual H1 EMA(20/50) + Auto-Capital `$1k-$100k+` *(Zero Grid/Martingale)* | **16M** (`2025.08–2026.12`, 100% RT) / **2Y** (69% RT) | 124–127 (16M) / 200 (2Y) | 52.0–52.8% (16M) | **2.13–2.36** (16M) / **1.87** (2Y) | **3.88–4.48%** (`$5k-$100k`) / **8.92%** (`$1k`) | **6.41–6.83** (16M) / **7.38** (2Y) | **+104.1%** (`$10k` Growth 1%) / **+50.3%** (2Y) | [Gumroad ($79)](https://sieubuiquant.gumroad.com/l/xauusd-m5-smc-liquidity-mt5-ea) · [Whop ($79)](https://whop.com/sieubui-quant/sieubui-gold-smc-liquidity-m5-v2-1/) |
| **SieuBui Gold PropFirm M5** | HMA 20 + Tick Vol 2.2x + H1 EMA50 + ATR Partial TP/BE + `-2%` Daily Loss Guard *(Zero Grid/Martingale)* | **16 Months** (`2025.08–2026.12`) | 263 | 55.51% | **1.41** | **4.78%** EqDD *(4.26% BalDD)* | **2.87** | **+$15,323 (+15.3%)** | [Get PropFirm M5 ($59)](https://sieubuiquant.gumroad.com/l/xauusd-m5-propfirm-mt5-ea) |
| **SieuBui Gold CentGrid M5 (v1.1)** | H1 EMA50 + M5 RSI Extreme + Expanding ATR Step (`1.15x`) + Gentle `1.30x` Mult *(0.02L + Margin Guard)* | **16 Months** (`2025.08–2026.12`) | 308 | 77.27% | **2.37** | **18.8–36.8%** EqDD *(4.7–8.8% BalDD)* | 1.00 | **+19.3% to +38.5%** *(17/17 mos+)* | [Get CentGrid M5 ($49)](https://sieubuiquant.gumroad.com/l/xauusd-m5-centgrid-mt5-ea) |
| **SieuBui Gold ZoneRecovery M5 (v1.1)** | H1 EMA50 + M5 RSI + Pending `BuyStop/SellStop` Zone Recovery *(Orphan-Leg Fix + Profitable-First Exit)* | **16 Months** (`2025.08–2026.12`) | 960 | 68.23% | **1.16** | **18.06%** EqDD *(23.76% BalDD)* | **3.62** | **+$6,544 (+65.4%)** *(15/17 mos+)* | [Get ZoneRecovery M5 ($49)](https://sieubuiquant.gumroad.com/l/xauusd-m5-zonerecovery-mt5-ea) |
| **SieuBui Gold CompoundQuant M5** | Auto-Compounding Lot + DD Brake + Margin Guard + H1 EMA50 + M5 RSI + Expanding ATR Step | **16 Months** (`2025.08–2026.12`) | 376–527 | 75.0–76.9% | **2.24–2.31** | **36.4–42.6%** EqDD *(8.7–9.3% BalDD)* | 1.19–2.04 | **+46.0% to +93.1%** *(17/17 mos+)* | [Get CompoundQuant ($59 / $79)](https://sieubuiquant.gumroad.com/l/xauusd-m5-compoundquant-mt5-ea) |
| **💎 3-in-1 Complete Bundle** | All 3 Verified Core EAs + 5 `.set` Presets + EN/VI Setup Guide *(Save $58)* | All Above | — | — | — | — | — | — | [Get 3-in-1 Bundle ($99)](https://sieubuiquant.gumroad.com/l/xauusd-m5-mt5-ea-bundle) |

---

## Verified MT5 Strategy Tester Equity Curves

### Flagship: SMC Liquidity M5 (v2.1) — Auto-Capital `$1k–$100k+` (Zero Grid / Zero Martingale)
- **Multi-Capital & Stress-Test Verification (`Model=4` Real Ticks + `100ms` Delay):**
  - **Auto-Capital Scaling (`$1k–$100k+`):** EqDD **3.88–4.48%** on `$5k–$100k` accounts (**8.92%** on `$1k` micro-capital), **PF 2.13–2.36**, Recovery **6.41–6.83**, **Max 4 consecutive losses**.
  - **`$10k` Growth (1% Risk, 16M 100% RT):** **+104.1%** net return | **PF 2.36** | Win 52.0–52.8% | EqDD **<4.5%**.
  - **Harsh Broker Stress Test (`1:30` Leverage + `250ms` Execution Delay):** **PF 2.27** — edge holds even under strict prop-firm / EU leverage and severe slippage.
  - **Out-of-Sample & 2-Year Transparency:** **OOS `2025.01–2025.08`** (3% RT): **PF 1.18**, **+4.0%**, 5/8 months positive | **Full 2Y** (69% RT): **PF 1.87**, **+50.3%**, EqDD **4.50%**, Recovery **7.38**.
- **Get Instant `.ex5` + `.set` Presets:** [Gumroad ($79)](https://sieubuiquant.gumroad.com/l/xauusd-m5-smc-liquidity-mt5-ea) · [Whop ($79)](https://whop.com/sieubui-quant/sieubui-gold-smc-liquidity-m5-v2-1/)

![SMC Liquidity M5 v2.1 Auto-Capital $10k Growth 16M Real Tick Curve](SMC_V21_Auto_10K_Growth.png)
![SMC Liquidity M5 v2.1 Auto-Capital $10k Safe 16M Real Tick Curve](SMC_V21_Auto_10K_Safe.png)

### 1. Prop-Firm Ready (`PF3` — 16 Full Months Real Ticks + `100ms`, `$100k`, `0.5%` Risk)
- **Metrics (`2025.08.20–2026.12.26`):** 263 trades | Win 55.51% | **PF 1.41** | **+$15,323 (+15.3%)** | EqDD **4.78%** *(BalDD 4.26%)* | Recovery **2.87**
![PropFirm M5 16M Real Tick Curve](PF3_16M_RealTick_100ms.png)

### 2. Smart Expanding-Step CentGrid v1.1 (`CG8` & `CG9` — 16 Full Months Real Ticks + `100ms`, `PF 2.37`)
- **Metrics (`2025.08.20–2026.12.26`):** 308 trades | Win 77.27% | **PF 2.37** | **+19.3% to +38.5%** | EqDD **18.8–36.8%** *(BalDD 4.7–8.8%)* | Recovery **1.00** | **17/17 calendar months positive**
![CentGrid CG8 M5 16M Real Tick Curve](CG8_16M_RealTick_100ms.png)
![CentGrid CG9 M5 16M Real Tick Curve](CG9_16M_RealTick_100ms.png)

### 3. Pending BuyStop/SellStop Zone Recovery v1.1 (`HS4` — 16 Full Months Real Ticks + `100ms`, `Recovery 3.62`)
- **Metrics (`2025.08.20–2026.12.26`):** 960 trades | Win 68.23% | **PF 1.16** | **+$6,544 (+65.4%)** | EqDD **18.06%** *(BalDD 23.76%)* | Recovery **3.62** | **15/17 calendar months positive**
![ZoneRecovery M5 16M Real Tick Curve](HS4_16M_RealTick_100ms.png)

### 4. Auto-Compounding Engine (`CGQ_5k_Balanced` & `CGQ_10k_LowDD` — 16 Full Months Real Ticks + `100ms`)
- **Balanced Edition ($59) — `$5,000` Standard USD (or `$50` Cent = `5,000 USC`):** 376 trades | Win 76.86% | **PF 2.24** | **+$2,302.16 (+46.0%)** | BalDD **8.68%** | EqDD **36.40%** | **17/17 calendar months positive**
- **Pro Scale Edition ($79) — `$10,000` Standard USD (or `$100` Cent = `10,000 USC`):** 527 trades | Win 74.95% | **PF 2.31** | **+$9,305.46 (+93.1%)** | BalDD **9.30%** | EqDD **42.55%** | Recovery **2.04** | Sharpe **2.02** | **17/17 calendar months positive**
- *Important Capital Sizing Notice:* **NOT recommended for `$1,000` Standard USD accounts** (tested `$1,000` Standard failed at `PF 0.66`). Use a **Cent account** if capital is under `$5,000`.

![CompoundQuant M5 Balanced $5k 16M Real Tick Curve](CGQ_5k_Balanced.png)
![CompoundQuant M5 Pro Scale $10k 16M Real Tick Curve](CGQ_10k_LowDD.png)

---

## Custom MQL5 / Pine Script v5 Development & Real-Tick Backtesting
Need your own trading rules coded into a clean, zero-error **MetaTrader 5 (MQL5) Expert Advisor** or **TradingView Pine Script v5** script — or want your existing EA stress-tested on 16+ months of Real Ticks + 100ms?

- **Direct Fixed-Price Service (`$49 / $149 / $299`):** [Order Custom Coding & Backtest](https://sieubuiquant.gumroad.com/l/custom-mt5-ea-coding-backtest)
- **Hire on Upwork:** [SieuBui Quant Upwork Profile](https://www.upwork.com/freelancers/~013cf0f355d2edfb6c)
- **Earn 35% Affiliate Commission (`$15–$95/sale`):** [Join Gumroad Affiliate Program](https://sieubuiquant.gumroad.com/affiliates)

See [SETUP_GUIDE_EN_VI.md](SETUP_GUIDE_EN_VI.md) for quick 3-step MT5 installation instructions (English & Vietnamese).

*Disclaimer: Software tools and historical backtest research for technical analysis and educational purposes only — not financial advice. Past performance does not guarantee future results. Always test on a Demo account first.*
