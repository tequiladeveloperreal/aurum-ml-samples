# AURUM-ML · Sample Reports

Quantitative analysis samples from AURUM-ML. Three services, three PDFs, three verdicts.

## What this repo shows

Rigorous, honest backtests and forensic audits — even when the answer is "it doesn't work."

---

### 1. `sample_backtest_rsi30_70_XAUUSD.pdf`

Classic RSI 30/70 strategy on XAUUSD H1, audited with the full pipeline:
- IS (2008-2019) vs OOS (2020-2026)
- Cost sensitivity x1/x2/x3
- Regime analysis (bull/sideways/bear)
- Monthly returns heatmap
- **Verdict: INEFICIENTE** — PF 0.81, Sharpe -2.01, -139% total return, 0/19 positive years

*Why this sample:* shows what an honest verdict looks like when the strategy has no edge.

### 2. `sample_audit_lookahead_bias.pdf`

Forensic audit of a strategy claiming PF 11.92, WR 89.5%, +$626k:
- Static code scan (lookahead patterns)
- Clean re-run comparison
- 4 critical findings, all lookahead bias
- **Verdict: RECHAZADA** — clean version: PF 0.81, WR 36.9%

*Why this sample:* shows what an audit finds when someone claims "too good to be true".

### 3. `sample_portfolio_4bots.pdf`

Diagnostic of a 4-bot Forex portfolio (XAUUSD + EURUSD):
- Correlation matrix (monthly + daily)
- N_eff (effective bets): 3.65 / 4.0
- Prop firm challenge simulation: 17/20 = 85% on Flex 50K
- Combined drawdown analysis
- **Verdict: DIVERSIFICADO**

*Why this sample:* shows what a real portfolio diagnostic looks like.

### 4. `sample_lead_magnet.pdf`

Free mini-backtest sample (same pipeline, "Muestra Gratis" client label). Lead magnet.

---

## Language note

Samples currently available in **Spanish** (original). English versions available on request.

If you'd like an English version, DM me on Reddit ([u/aurum_ml](#)) or reply to any post.

## What I don't do

- No magic bots
- No signals
- No "20% monthly" promises
- No overfitted "profitable" strategies

## Services

| Service | Price | Deliverable |
|---|---|---|
| **Backtest Riguroso** | $75 / $150 | 10-page PDF + CSV + signal code + verdict |
| **Auditoría de Estrategia** | $100 / $150 | 12-page audit PDF + JSON + claimed vs clean |
| **Diagnóstico de Portafolio** | $150 / $300 | 13-page PDF: correlation + N_eff + Flex pass rate |
| **Bot a Medida MT5** | $300 (Python) / $400+ (MQL5) | Bot + config + README + 30d support |

All 100% async. Payment in USDT (Binance P2P). 50% upfront / 50% on delivery for orders > $150.

## Contact

- Reddit: u/aurum_ml *(placeholder — actualizar cuando tengas cuenta)*
- X: @aurum_ml *(placeholder)*
- Discord: `aurum_ml` *(placeholder)*

## Disclaimer

All samples are historical backtests, not promises of future returns. Not financial advice. Results may differ based on broker, spreads, slippage, and market conditions. The client assumes full responsibility for investment decisions.

---

*AURUM-ML · Dic 2026*
