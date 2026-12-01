---
name: mql5-backtest-lab
description: "Running honest MetaTrader 5 Strategy Tester backtests and optimizations: modelling mode, realistic spread/commission, forward testing, custom OnTester criteria, overfitting checks, and exporting trades for analysis. Use when testing or optimizing an EA."
when_to_use: "Use when configuring the MT5 Strategy Tester, choosing optimization criteria, judging whether optimized parameters are robust, or exporting results for statistical validation"
paths: ["**/*.mq5", "**/*.mqh", "**/*.set", "**/*.ini"]
---
# MQL5 Backtest Lab

A backtest is evidence only if costs are real, signals use closed bars, and parameters were chosen on data the final test never saw.

## 1. Tester settings

| Setting | Use | Why |
|---|---|---|
| Modelling | **Every tick based on real ticks** for final tests | "Open prices only" is fine for fast screening only if the EA trades on bar open |
| Spread | Real ticks spread, or a fixed value ≥ the broker's typical spread at your trading hours | Default "current" spread is a weekend snapshot |
| Commission | Set in the symbol / custom symbol or deducted in `OnTester` | Many ECN accounts charge ~$3–3.5 per lot per side |
| Delays | Add random delay for scalping EAs | Exposes slippage sensitivity |
| Deposit / leverage | Match the real or prop account | Margin calls and min-lot effects change results |

Check the tester journal for "history quality": below ~99% on real ticks, results are not trustworthy.

## 2. Split the data

```
|---- in-sample (optimize) ----|-- forward (Tester "Forward" 1/3 or 1/4) --|-- final holdout, never touched --|
```

- Use the tester's **Forward** option during optimization; only parameter sets that hold up forward are candidates.
- Keep the most recent 6–12 months completely out until the very end. Run it once.
- For a true walk-forward, repeat optimize → forward over rolling windows and stitch the forward segments (see `ml4t-walk-forward-cv`).

## 3. Custom optimization criterion

Do not optimize on raw profit. Return a risk-adjusted score from `OnTester` and penalize too few trades.

```mql5
double OnTester()
{
   double trades = TesterStatistics(STAT_TRADES);
   if(trades < 100) return 0.0;                         // not enough evidence

   double pf     = TesterStatistics(STAT_PROFIT_FACTOR);
   double rf     = TesterStatistics(STAT_RECOVERY_FACTOR);
   double ddPct  = TesterStatistics(STAT_EQUITY_DDREL_PERCENT);
   double sharpe = TesterStatistics(STAT_SHARPE_RATIO);
   if(ddPct > 20.0 || pf < 1.1) return 0.0;

   return sharpe * MathSqrt(trades) * MathMin(rf, 5.0) / (1.0 + ddPct / 10.0);
}
```

Select **Custom max** as the optimization criterion.

## 4. Robustness checks before going live

- **Parameter plateau**: neighbours of the chosen parameters (±10–20%) must also be profitable. A lone spike is overfitting.
- **Number of trials**: count every parameter combination tested and deflate the Sharpe (see `ml4t-deflated-sharpe`).
- **Cost stress**: rerun with spread ×1.5 and extra commission; the edge must survive.
- **Other symbols / periods**: a logic-based edge usually works, weaker, on related instruments.
- **Monte Carlo on trades**: reshuffle trade order and resample to estimate the distribution of max drawdown; size risk from the 95th percentile, not the backtest's single DD.
- **Prop-firm simulation**: replay equity day by day against daily and total loss limits (see `mql5-risk-engine`).

## 5. Export trades for analysis

```mql5
void OnDeinit(const int reason)
{
   if(!MQLInfoInteger(MQL_TESTER)) return;
   HistorySelect(0, TimeCurrent());
   int f = FileOpen("trades.csv", FILE_WRITE | FILE_CSV | FILE_COMMON, ',');
   if(f == INVALID_HANDLE) return;
   FileWrite(f, "time", "symbol", "type", "volume", "price", "profit", "commission", "swap");
   for(int i = 0; i < HistoryDealsTotal(); i++)
   {
      ulong d = HistoryDealGetTicket(i);
      if(HistoryDealGetInteger(d, DEAL_ENTRY) != DEAL_ENTRY_OUT) continue;
      FileWrite(f, (string)(datetime)HistoryDealGetInteger(d, DEAL_TIME),
                HistoryDealGetString(d, DEAL_SYMBOL), HistoryDealGetInteger(d, DEAL_TYPE),
                HistoryDealGetDouble(d, DEAL_VOLUME), HistoryDealGetDouble(d, DEAL_PRICE),
                HistoryDealGetDouble(d, DEAL_PROFIT), HistoryDealGetDouble(d, DEAL_COMMISSION),
                HistoryDealGetDouble(d, DEAL_SWAP));
   }
   FileClose(f);
}
```

The file lands in the terminal's Common/Files folder; analyze it in Python with the ml4t skills (costs, walk-forward, deflated Sharpe).

## Checklist

- [ ] Final test on real ticks, history quality ≥ 99%
- [ ] Spread and commission at or above live values
- [ ] Optimization used Forward period and a custom `OnTester` score
- [ ] Final holdout run once, after parameters were frozen
- [ ] Parameter plateau, cost stress and Monte Carlo drawdown checked
- [ ] Total trials recorded; Sharpe deflated
