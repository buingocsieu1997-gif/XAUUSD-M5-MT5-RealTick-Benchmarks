# XAUUSD M5 MetaTrader 5 (MQL5) — Real-Tick + 100ms Delay Stress-Test Benchmarks

> **100% Empirical MetaTrader 5 Strategy Tester Benchmarks (`Every Tick Based on Real Ticks` + `100ms` Execution Delay) on XAUUSD (Gold) M5.**
> 🎁 **Free Demo-Only Trial (`$0+`) + Full 2-Year Report:** [Download Free Demo on Gumroad](https://sieubuiquant.gumroad.com/l/free-xauusd-m5-mt5-ea-demo)
> 🚀 **Official Storefront (`$49` Cent Starter · `$99` Pro All-Capital · `$199` VIP Bundle):** [Gumroad](https://sieubuiquant.gumroad.com/l/xauusd-m5-smc-liquidity-mt5-ea) · [Whop](https://whop.com/sieubui-quant/sieubui-gold-smc-liquidity-m5-v2-1/)

---

## Why This Research Matters
Most Gold (XAUUSD) M5 trading bots look great on 3-month `1m OHLC` tests, then blow up when tested across **1–2 full years of real tick data with 100ms execution slippage**. We stress-tested 25+ architectures (Fixed TP, Trailing Stops, Counter-Trend Grids, BuyStop/SellStop OCO Breakouts, Simultaneous Buy+Sell Hedges, Rebate Churning, Hourly-24, and Zone Recovery) on real KVB Prime MT5 tick history (`Model=4` + `ExecutionMode=100`).

---

## NEW: `$50–$100` Cent Non-Martingale Compounding (`SMC v2.1`, `1:1000`, `100ms`, `0` Lot-Floor Hits)

| Run | Start (`USC` / `USD`) | Period (`HQ`) | Trades (`WR`) | **PF** | **Final USD** | **ROI** | **Max EqDD** | Worst Day | MaxCL | Lots (`==0.01`) |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|---|
| `SMC_16M_5K_R20` (`2.0%`) | `5K` (`$50`) | 16M (`100%`) | 127 (`52.8%`) | `2.34` | `$194.36` | `+288.7%` | `16.79%` | `-3.98%` | `4` | `0.03–0.60` (`0`) |
| `SMC_16M_5K_R30` (`3.0%`) | `5K` (`$50`) | 16M (`100%`) | 127 (`52.8%`) | `2.31` | `$364.73` | **`+629.5%`** | `24.35%` | `-5.83%` | `4` | `0.05–1.76` (`0`) |
| `SMC_2Y_5K_R20` (`2.0%`) | `5K` (`$50`) | 2Y (`69%`) | 200 (`48.0%`) | `1.98` | `$216.06` | `+332.1%` | `16.78%` | `-3.92%` | `7` | `0.03–0.67` (`0`) |
| **`SMC_2Y_5K_R30` (`3.0%`)** | `5K` (`$50`) | 2Y (`69%`) | 200 (`48.0%`) | **`2.05`** | **`$422.07`** | **`+744.1%`** | **`24.36%`** | `-5.88%` | `7` | `0.06–2.03` (`0`) |
| `SMC_2Y_5K_R40` (`4.0%`) | `5K` (`$50`) | 2Y (`69%`) | 200 (`48.0%`) | `2.06` | `$758.41` | **`+1,416.8%`** | `31.31%` | `-7.79%` | `7` | `0.09–5.03` (`0`) |
| `SMC_16M_10K_R20` (`2.0%`) | `10K` (`$100`) | 16M (`100%`) | 127 (`52.8%`) | **`2.35`** | `$400.62` | `+300.6%` | `16.88%` | `-3.95%` | `4` | `0.07–1.25` (`0`) |
| `SMC_2Y_10K_R20` (`2.0%`) | `10K` (`$100`) | 2Y (`69%`) | 200 (`48.0%`) | `2.00` | `$451.73` | `+351.7%` | **`16.86%`** | `-4.01%` | `7` | `0.08–1.41` (`0`) |
| **`SMC_2Y_10K_R30` (`3.0%`)** | `10K` (`$100`) | 2Y (`69%`) | 200 (`48.0%`) | **`2.05`** | **`$864.99`** | **`+765.0%`** | **`24.42%`** | `-5.89%` | `7` | `0.13–4.17` (`0`) |
| `SMC_2Y_10K_R40` (`4.0%`) | `10K` (`$100`) | 2Y (`69%`) | 200 (`48.0%`) | **`2.07`** | `$1,536.94` | **`+1,436.9%`** | `31.34%` | `-7.87%` | `7` | `0.19–10.21` (`0`) |

![SMC Liquidity M5 v2.1 $50–$100 Cent Compounding Cover](SMC_V21_Cent50_100_Cover.png)
![SMC v2.1 $100 Cent 2Y Real-Tick Curve](SMC_2Y_10K_R30.png)
![SMC v2.1 $50 Cent 2Y Real-Tick Curve](SMC_2Y_5K_R30.png)

---

## New: All-In-One Hybrid EA (`$10` Cent = `1,000 USC` | Zero Grid / Zero Martingale)

Combines two anti-correlated, non-repaint engines (`SMC v2.1 Silver Bullet 07–09` + `M15+M5 VolMTF + Volume-Gated Positive DCA`) with an Anti-Conflict Guard, Anti-Drawdown Risk Shield (`DD>=20% -> 0.60x`, `DD>=35% -> 0.35x`), and optional Hard Target Multiplier (`x5`).

![All-In-One Hybrid EA $10 Cent Dashboard](./AllInOne_Hybrid_10USD_205x_Dashboard.png)

![MT5 Strategy Tester Native Proof](./AllInOne_Hybrid_MT5_Native_Proof.png)

![MT5 Visual Mode Screenshot](./AllInOne_Visual_MT5_Screenshot.png)

### Continuous Compounding & Unseen OOS (`Model=4`, `1,000 USC`, `1:1000`, `100ms`)
| Run | Period (Quality) | Trades (`SMC/MV`) | Final Balance | Multiplier | PF | Max EqDD | PosM | Cap20 |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `AIO_2Y_R6` | `2025.01–2026.12` (`69% RT`) | `357` (`204/153`) | `87,339 USC ($873.39)` | **`87.34x`** | **`1.80`** | `39.08%` | `14/24` | `0` |
| `AIO_2Y_R8` | `2025.01–2026.12` (`69% RT`) | `357` (`204/153`) | `205,834 USC ($2,058.34)` | **`205.83x`** | `1.71` | `44.26%` | `14/24` | `2` |
| `AIO_16M_R8` | `2025.08–2026.12` (`100% RT`) | `211` (`128/83`) | `186,942 USC ($1,869.42)` | **`186.94x`** | `1.72` | `44.57%` | `10/17` | `2` |
| `AIO_16M_R10` | `2025.08–2026.12` (`100% RT`) | `211` (`128/83`) | `238,227 USC ($2,382.27)` | **`238.23x`** | `1.66` | `48.46%` | `10/17` | `8` |
| `AIO_OOS_R8` | `2025.01–2025.08` (`3% RT`) | `146` (`76/70`) | `1,452 USC ($14.52)` | **`1.45x` (+45.2%)** | `1.10` | `51.16%` | `4/8` | `0` |

### 8 Independent `$10` Cent Bullets (`Target = 5.0x`, `100% Real Ticks`)
- **`7/8 HIT x5 ($50.00)` | `0/8 Blow-Up` | `1/8 Open (-$0.21, 58.7d window)`**
- **Total Net:** `+$280.39` on `$80` bullets (`EV = +$35.05 / $10`) | Avg Hit: `97.2d` (Fastest: `AIO5_04` `17.5d`, `9/10` win, `PF 3,603.88`)

*Disclosure: Historical MT5 Model=4 simulation results do not guarantee future profits. Trading leveraged XAUUSD carries significant risk of loss. Always test on Demo/Cent first.*

---

## 1:1 Preset Proof Gallery (Every `.set` File Paired With Official MT5 Report & Graph)

Every `.set` file shipped in our **Pro v2.2 (`$99`, 2 Non-Martingale EAs)** and **VIP Full Bundle (`$199`, 7 MT5 EAs)** packages includes its authentic MetaTrader 5 `Model=4` Real-Tick Report + native Balance Graph PNG:

| EA | Preset (`.set`) | Target Capital | Key Result | Official MT5 Report + Graph |
| :--- | :--- | :--- | :--- | :--- |
| **All-In-One Hybrid** | `Cent10_1000USC_AllInOne_Hybrid_Compound.set` | `$10` Cent (`1K USC`) | `2Y: 205.83x · 16M 100% RT: 186.94x · OOS: +45.2%` | [2Y](./MT5_Report_AIO_2Y_R8.png) · [16M](./MT5_Report_AIO_16M_R8.png) · [OOS](./MT5_Report_AIO_OOS_R8.png) |
| **All-In-One Hybrid** | `Cent10_1000USC_AllInOne_Hybrid_R6_ZeroCap.set` | `$10` Cent (`1K USC`) | `2Y: 87.34x · PF 1.80 · DD 39.08% · 0 Cap` | [2Y R6](./MT5_Report_AIO_2Y_R6.png) |
| **All-In-One Hybrid** | `Cent10_1000USC_AllInOne_Hybrid_x5_Bullet.set` | `$10` Cent (`1K USC`) | `7/8 HIT x5 · 0/8 Blow-Up · EV +$35.05/$10` | [Bullet #4](./MT5_Report_AIO5_04_20260302.png) · [Bullet #7](./MT5_Report_AIO5_07_20260901.png) |
| **M15 VolMTF + PosDCA** | `M15_VolMTF_PosDCA_1000_Best.set` | `$1,000` Standard | `2Y: PF 2.58, +84.1%, DD 3.58% (16M: PF 3.31)` | [2Y](./MT5_Report_MV_2Y_BEST_L1000.png) · [16M](./MT5_Report_MV_16M_BEST_L1000.png) |
| **M15 VolMTF + PosDCA** | `M15_VolMTF_PosDCA_1000_HighROI.set` | `$1,000` Standard | `2Y: PF 2.01, +145.7%, DD 10.43%` | [2Y](./MT5_Report_MV_2Y_HIGHROI_L1000.png) |
| **M15 VolMTF + PosDCA** | `M15_VolMTF_PosDCA_1000_Risk2Pct.set` | `$1,000` Standard | `2Y: PF 1.86, +127.4%, DD 8.74%` | [2Y](./MT5_Report_MV_2Y_BEST_RISK2PCT.png) |
| **M15 VolMTF + PosDCA** | `Cent10_1000USC_M15Vol_R12_Aggressive.set` | `$10` Cent (`1K USC`) | `2Y: 65.88x · PF 1.45 · DD 44.0% · MaxCL 3` | [2Y](./MT5_Report_C10_MV_2Y_R12.png) |
| **SMC v2.1** | `SMC_V21_Cent50_100_R20_Safe.set` | `$50–$100` Cent | `2Y: PF 2.00, +351.7%, DD 16.86%` | [2Y](./MT5_Report_SMC_2Y_10K_R20.png) |
| **SMC v2.1** | `SMC_V21_Cent50_100_R30_Balanced.set` | `$50–$100` Cent | `2Y: PF 2.05, +765.0%, DD 24.42%` | [2Y](./MT5_Report_SMC_2Y_10K_R30.png) |
| **SMC v2.1** | `SMC_V21_Cent50_100_R40_HighGrowth.set` | `$50–$100` Cent | `2Y: PF 2.07, +1,436.9%, DD 31.34%` | [2Y](./MT5_Report_SMC_2Y_10K_R40.png) |

![Sample Proof — AIO_16M_R8 Official MT5 Report](./MT5_Report_AIO_16M_R8.png)

---

## Verified Benchmark Summary (`Model=4` Real Ticks + `100ms` Delay)

| Expert Advisor | Core Architecture | Period | Trades | Win% | Profit Factor | Max DD | Recovery | Instant Download |
|---|---|---|---:|---:|---:|---:|---:|---|
| **🔥 SieuBui Gold SMC Liquidity M5 (v2.1)** | ICT FVG + Displacement + Session VWAP + Dual H1 EMA(20/50) + **Cent Compounding & Auto-Capital `$1k–$100k+`** *(Zero Grid/Martingale)* | **16M** (100% RT) / **2Y** (69% RT) | 124–127 (16M) / 200 (2Y) | 52.0–52.8% (16M) | **2.05–2.36** | **3.88–4.48%** (Prop) / **24.4%** (Cent R30) | **6.41–7.38** | **`$49` / `$99` / `$199`** · [Gumroad](https://sieubuiquant.gumroad.com/l/xauusd-m5-smc-liquidity-mt5-ea) · [Whop](https://whop.com/sieubui-quant/sieubui-gold-smc-liquidity-m5-v2-1/) |
| **SieuBui Gold PropFirm M5** | HMA 20 + Tick Vol 2.2x + H1 EMA50 + ATR Partial TP/BE + `-2%` Daily Loss Guard *(Zero Grid/Martingale)* | **2 Years** (`2025.01–2026.12`) | 341 | 55.13% | 1.26 | **5.45%** | 2.42 | [Get PropFirm M5 ($59)](https://sieubuiquant.gumroad.com/l/xauusd-m5-propfirm-mt5-ea) |
| **SieuBui Gold CentGrid M5** | H1 EMA50 + M5 RSI Extreme + Expanding ATR Step (`1.15x`) + Gentle `1.35x` Mult | **1 Year** (`2025.12–2026.12`) | 234–615 | 73.8–76.5% | **2.34–2.79** | **5.16%** (Safe) | 2.71–2.79 | [Get CentGrid M5 ($49)](https://sieubuiquant.gumroad.com/l/xauusd-m5-centgrid-mt5-ea) |
| **SieuBui Gold ZoneRecovery M5** | H1 EMA50 + M5 RSI + Pending `BuyStop/SellStop` Zone Recovery (Capped 5 Flips + Hard Stop) | **1 Year** (`2025.12–2026.12`) | 731 | 68.95% | 1.25 | **8.76%** | **4.82** | [Get ZoneRecovery M5 ($49)](https://sieubuiquant.gumroad.com/l/xauusd-m5-zonerecovery-mt5-ea) |
| **SieuBui Gold CompoundQuant M5** | Auto-Compounding Lot + DD Brake + Margin Guard + H1 EMA50 + M5 RSI + Expanding ATR Step | **16 Months** (`2025.08–2026.12`) | 376–527 | 75.0–76.9% | **2.24–2.31** | **36.4–42.6%** EqDD *(8.7–9.3% BalDD)* | 1.19–2.04 | [Get CompoundQuant ($59 / $79)](https://sieubuiquant.gumroad.com/l/xauusd-m5-compoundquant-mt5-ea) |
| **💎 VIP Quant Full Bundle (5 EAs + TV Pine v6)** | `SMC v2.1` + `Hourly24 H2` + 3 Classic EAs + **`Siêu Bùi VIP` TradingView Pine v6** | All Above | — | — | — | — | — | [Get VIP Bundle ($199)](https://sieubuiquant.gumroad.com/l/xauusd-m5-smc-liquidity-mt5-ea) |

---

## Verified MT5 Strategy Tester Equity Curves

### 0. Flagship Prop-Firm Mode: SMC Liquidity M5 v2.1 (`Auto-Capital`, `16M 100% Real Ticks`)
![SMC Liquidity M5 v2.1 Auto-Capital Growth +104.1%](SMC_V21_Auto_10K_Growth.png)
![SMC Liquidity M5 v2.1 Auto-Capital Safe $10k](SMC_V21_Auto_10K_Safe.png)

### 1. Prop-Firm Ready (`PF3` — 2 Full Years Real Ticks + `100ms`, `$100k`, `0.5%` Risk)
![PropFirm M5 2Y Real Tick Curve](PF3_2Y_RealTick_100ms.png)

### 2. Smart Expanding-Step CentGrid (`CG9` — 1 Full Year Real Ticks + `100ms`, `PF 2.34`)
![CentGrid M5 1Y Real Tick Curve](CG9_1Y_RealTick_100ms.png)

### 3. Pending BuyStop/SellStop Zone Recovery (`HS4` — 1 Full Year Real Ticks + `100ms`, `Recovery 4.82`, `MaxDD 8.76%`)
![ZoneRecovery M5 1Y Real Tick Curve](HS4_1Y_RealTick_100ms.png)

---

## Custom MQL5 / Pine Script v6 Development & Real-Tick Backtesting
- **Direct Fixed-Price Service (`$49 / $149 / $299`):** [Order Custom Coding & Backtest](https://sieubuiquant.gumroad.com/l/custom-mt5-ea-coding-backtest)
- **Hire on Upwork:** [SieuBui Quant Upwork Profile](https://www.upwork.com/freelancers/~013cf0f355d2edfb6c)
- **Earn 35% Affiliate Commission:** [Join Gumroad Affiliate Program](https://sieubuiquant.gumroad.com/affiliates)

See [SETUP_GUIDE_EN_VI.md](SETUP_GUIDE_EN_VI.md) for quick 3-step MT5 installation instructions (English & Vietnamese).

*Disclaimer: Software tools and historical backtest research for technical analysis and educational purposes only — not financial advice. `2025.08.20–2026.12.26` uses `100% real ticks`; `2025.01.01–2025.08.20` uses M1 OHLC modeled ticks (`3% real ticks`), giving `69% real ticks` for 2Y reports. Past performance does not guarantee future results. Always test on a Demo account first.*
