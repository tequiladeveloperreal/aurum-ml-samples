# AURUM-ML · Sample Reports
> **Copyright © 2026 AURUM-ML. All rights reserved.** Samples are for demonstration only — no redistribution, no commercial reuse. See [LICENSE](./LICENSE).

Quantitative analysis samples from AURUM-ML. Rigorous, honest backtests and forensic audits — even when the answer is "it doesn't work."

**Author:** [@tequiladeveloperreal](https://github.com/tequiladeveloperreal) · X [@tequiladevv](https://x.com/tequiladevv) · Reddit [u/Tequiladev](https://www.reddit.com/user/Tequiladev/)

---

## Samples

### 1. `sample_backtest_rsi30_70_XAUUSD.pdf`

![preview](preview_backtest.png)

Classic RSI 30/70 on XAUUSD H1 — full pipeline:
- IS (2008–2019) vs OOS (2020–2026)
- Cost sensitivity x1/x2/x3
- Regime analysis (bull/sideways/bear)
- Monthly returns heatmap
- **Verdict: INEFFICIENT** — PF 0.81, Sharpe −2.01, −139% total return, 0/19 positive years

### 2. `sample_audit_lookahead_bias.pdf`

![preview](preview_audit.png)

Forensic audit of a strategy claiming PF 11.92, WR 89.5%, +$626k:
- Static code scan (lookahead patterns)
- Clean re-run comparison
- 4 critical findings, all lookahead bias
- **Verdict: REJECTED** — clean version: PF 0.81, WR 36.9%

### 3. `sample_portfolio_4bots.pdf`

![preview](preview_portfolio.png)

4-bot Forex portfolio (XAUUSD + EURUSD):
- Correlation matrix (monthly + daily)
- N_eff (effective bets): 3.65 / 4.0
- Prop firm challenge simulation: 17/20 = 85% on Flex 50K
- **Verdict: DIVERSIFIED**

### 4. `sample_lead_magnet.pdf`
Free mini-backtest sample (same pipeline).

---

## Language

English samples in root. Spanish originals in [`/es/`](./es/).

---

## Services

→ Full catalog: [SERVICES.md](./SERVICES.md)

| Service | Price | Deliverable |
|---|---|---|
| **Rigorous Backtest** | **$150** | 10-page PDF + CSV + signal code + verdict |
| **Strategy Audit** | **$200** | 12-page audit PDF + JSON + claimed vs clean |
| **Portfolio Diagnostic** | **$200** | 13-page PDF: correlation + N_eff + Flex pass rate |
| **Custom MT5 Bot** | **$300** Python / **$330** MQL5 | Bot + config + README + 30d support |

All 100% async. Payment in **USDT (Binance P2P)**. 50% upfront / 50% on delivery for orders > $150.

---

## Contact

- GitHub: [@tequiladeveloperreal](https://github.com/tequiladeveloperreal)
- X/Twitter: [@tequiladevv](https://x.com/tequiladevv)
- Reddit: [u/Tequiladev](https://www.reddit.com/user/Tequiladev/)
- Discord: `tequiladevv`

---

## Disclaimer

All samples are historical backtests, not promises of future returns. Not financial advice. Results may differ based on broker, spreads, slippage, and market conditions. The client assumes full responsibility for investment decisions.

*AURUM-ML · Dec 2026*
