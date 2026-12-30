# Santa Claus Rally Backtest — Nifty 50 (^NSEI)

A Python backtest testing the classic **Santa Claus Rally** (last 5 trading days of December + first 2 trading days of January) on India's Nifty 50 using `yfinance`, `pandas`, and `matplotlib`.

## Key Results (2007–08 to 2025–26, 19 Completed Cycles)
- **Net Win Rate (after 10 bps cost):** 78.9% (15 of 19 cycles)
- **Gross Win Rate:** 84.2% (16 of 19 cycles)
- **Average / Median Net Return:** +2.00% / +1.83%
- **Any Random 7-Day Stretch Mean:** +0.31% (57.0% win rate)
- **Best / Worst Gross Return:** +7.16% / -1.17%
- **₹1,00,000 Compounded (7 days/year):** ₹1,45,088.90

## Chart
![Santa Claus Rally Net Returns](santa_rally_chart.png)

## Notes & Caveats
- Historical Yahoo Finance data for `^NSEI` covers 2007–2026 (19 completed cycles).
- A 0.10% (10 bps) round-trip cost is assumed; real-world brokerage, STT, slippage, and STCG tax will reduce net returns.
- Educational research only — not financial advice.
