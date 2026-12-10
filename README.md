# XAGUSD Liquidity Sweep & Volatility Regime Scalper (Pine Script v5)

An open-source, non-repainting **TradingView (Pine Script v5)** indicator built specifically for intraday **XAGUSD (Spot Silver)** scalping on **M5 and M15** charts.

Silver frequently produces sharp stop-hunts around session extremes and reacts strongly to $0.50 round-number levels. Instead of relying on lagging oscillators, this tool combines pure **Price Action liquidity sweeps**, **Previous Day High/Low (PDH/PDL)**, **Asian session range**, and a **dynamic ATR volatility regime filter** into a lightweight, zero-clutter chart overlay.

> **Live setups, parameter discussions & execution notes:** [Forex Scalping Forum (forex-scalping.com)](https://forex-scalping.com/)

![XAGUSD Scalper Preview](screenshot.png)
*(Replace `screenshot.png` with a TradingView M5/M15 chart screenshot after uploading)*

---

## Key Features

* **Non-Repainting Session & HTF Structure:** Automatically plots the **Asian Session High/Low** (00:00–07:00 UTC) and **Previous Day High/Low (PDH/PDL)** using confirmed daily candles (`high[1]` / `low[1]`) to eliminate repainting.
* **Pure Price Action Liquidity Sweep Detection:** Identifies bullish and bearish stop-hunts where price pierces Asia High/Low or PDH/PDL and closes back inside the range with a configurable rejection wick ratio (default `35%`).
* **ATR Volatility Regime Filter:** Compares fast ATR (`14`) against its rolling baseline SMA (`50`) to classify current market conditions in real time:
  * `COMPRESSED (CHOP)` (`Ratio < 0.75`): Low-momentum consolidation — avoid breakout chasing.
  * `OPTIMAL SCALP` (`0.75 – 1.65`): Clean intraday liquidity and tradable expansion.
  * `EXTREME SPIKE` (`Ratio > 1.65`): High-impact news or erratic stop-run volatility — widen risk controls or stand aside.
* **$0.50 Psychological Levels:** Dynamically draws the nearest institutional half-dollar levels above and below current price (configurable step size).
* **Compact Live HUD:** Displays active session (`ASIA`, `LONDON`, `NY / OVERLAP`, `OFF-HOURS`), current ATR in USD, volatility regime, and live distance to PDH/PDL.
* **Built-in Alerts:** Ready-to-use `alertcondition` triggers for bullish and bearish liquidity sweeps.

---

## Installation (TradingView)

1. Open [TradingView](https://www.tradingview.com/) and load an **XAGUSD** chart (recommended timeframes: **M5** or **M15**).
2. Open the **Pine Editor** tab at the bottom of the screen.
3. Copy the full source code from `xagusd_scalper.pine` in this repository and paste it into the editor.
4. Click **Save** and select **Add to chart**.

---

## Configurable Inputs

| Group | Parameter | Default | Description |
| :--- | :--- | :--- | :--- |
| **Sessions** | Asian / London / NY (UTC) | `0000-0700` / `0700-1200` / `1200-1700` | Session windows for range tracking and HUD display. |
| **Volatility Filter** | Fast ATR Length | `14` | Short-term volatility window. |
| **Volatility Filter** | Baseline ATR SMA Length | `50` | Rolling average used to normalize current volatility. |
| **Sweep Detection** | Min Sweep Wick Ratio | `0.35` | Minimum wick-to-total-bar-range ratio required to validate a sweep. |
| **Visuals** | Psychological Step ($) | `0.50` | Spacing for dynamic round-number dotted levels. |
| **Visuals** | Show Dashboard | `true` | Toggles the top-right telemetry HUD. |

---

## Recommended Usage Notes

* **Context First:** Treat `SWEEP` signals as structural alerts at key liquidity pools, not blind automated entries. Confirm with H4/D1 support and resistance and real-time ECN spread conditions before entering.
* **Spread Awareness:** Spot silver spreads widen sharply during market rollover (21:00–22:00 UTC) and major US macro releases (CPI, NFP, FOMC).

---

## Related Open-Source Trading Tools

* **[XAUUSD Scalping Indicator (Pine Script v5)](https://github.com/tucekpav-cloud/xauusd-scalping-indicator-pinescript)** — Price action & volatility scalping toolkit for Spot Gold.
* **Community & Technical Discussions:** [forex-scalping.com](https://forex-scalping.com/) — Price action scalping, ECN execution, MQL5/cTrader utilities, and live market structure notes.

---

## License

Released under the **MIT License**. Free to use, modify, and integrate into your personal trading workflow.

*Disclaimer: This script is provided for educational and technical analysis purposes only and does not constitute financial advice.*
