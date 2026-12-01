---
name: mql5-risk-engine
description: "Position sizing and account protection for MQL5 Expert Advisors: risk-per-trade lot calculation, volume normalization, daily and total drawdown guards, prop-firm limits, max exposure. Use whenever an EA opens, sizes or limits trades."
when_to_use: "Use when writing or reviewing any MQL5 code that computes lot size, checks drawdown, enforces prop-firm rules (FTMO-style daily/overall loss), or caps open exposure"
paths: ["**/*.mq5", "**/*.mqh"]
---
# MQL5 Risk Engine

Every trade's size must come from the money you are willing to lose if the stop is hit, never from a fixed lot. Every EA must refuse to trade once a loss limit is reached.

## 1. Lot size from risk %

Use `OrderCalcProfit`, which handles cross pairs, indices, metals and account currency conversion correctly. Fall back to tick value only if it fails.

```mql5
// Returns lots so that hitting SL loses ~riskPct % of equity. 0.0 = do not trade.
double LotsForRisk(const string sym, const ENUM_ORDER_TYPE type,
                   const double entry, const double sl, const double riskPct)
{
   if(sl <= 0.0 || entry == sl || riskPct <= 0.0) return 0.0;

   double riskMoney = AccountInfoDouble(ACCOUNT_EQUITY) * riskPct / 100.0;

   double lossPerLot = 0.0;  // profit of 1.0 lot from entry to SL (negative)
   if(!OrderCalcProfit(type, sym, 1.0, entry, sl, lossPerLot) || lossPerLot >= 0.0)
   {
      double tickSize  = SymbolInfoDouble(sym, SYMBOL_TRADE_TICK_SIZE);
      double tickValue = SymbolInfoDouble(sym, SYMBOL_TRADE_TICK_VALUE_LOSS);
      if(tickSize <= 0.0 || tickValue <= 0.0) return 0.0;
      lossPerLot = -MathAbs(entry - sl) / tickSize * tickValue;
   }
   return NormalizeVolume(sym, riskMoney / MathAbs(lossPerLot));
}

// Round DOWN to the volume step and clamp to broker limits.
double NormalizeVolume(const string sym, double lots)
{
   double step = SymbolInfoDouble(sym, SYMBOL_VOLUME_STEP);
   double vmin = SymbolInfoDouble(sym, SYMBOL_VOLUME_MIN);
   double vmax = SymbolInfoDouble(sym, SYMBOL_VOLUME_MAX);
   double vlim = SymbolInfoDouble(sym, SYMBOL_VOLUME_LIMIT); // 0 = no limit
   if(step <= 0.0) return 0.0;

   lots = MathFloor(lots / step + 1e-9) * step;
   if(vlim > 0.0) lots = MathMin(lots, vlim);
   lots = MathMin(lots, vmax);
   if(lots < vmin) return 0.0;          // risk too small for min lot: SKIP, never round up
   int digits = (int)MathMax(0, MathCeil(-MathLog10(step)));
   return NormalizeDouble(lots, digits);
}
```

Rules:
- Round down, never up. If the result is below `SYMBOL_VOLUME_MIN`, skip the trade instead of trading min lot (that silently multiplies risk).
- Size from **equity**, not balance, so open losses reduce new size.
- Check margin before sending: `OrderCalcMargin` vs `ACCOUNT_MARGIN_FREE`, keep a buffer (e.g. use at most 50% of free margin).
- Account for the spread: for a BUY the SL is hit at Bid, so the real distance is `entry(Ask) - sl`.

## 2. Daily and overall drawdown guard

Prop firms usually measure daily loss from the balance or equity at **broker server midnight**, including floating P&L. Store the anchor in a global variable so it survives EA restarts.

```mql5
input double InpMaxDailyLossPct = 4.0;   // stop before a 5% firm limit
input double InpMaxTotalLossPct = 8.0;   // stop before a 10% firm limit
input double InpInitialBalance  = 0.0;   // 0 = use balance at first run

string GVKey(const string k) { return StringFormat("RE_%I64d_%s", AccountInfoInteger(ACCOUNT_LOGIN), k); }

double DayAnchor()
{
   MqlDateTime t; TimeToStruct(TimeTradeServer(), t);
   int dayId = t.year * 1000 + t.day_of_year;
   if((int)GlobalVariableGet(GVKey("day")) != dayId)
   {
      // FTMO-style: the larger of balance and equity at day start
      double anchor = MathMax(AccountInfoDouble(ACCOUNT_BALANCE), AccountInfoDouble(ACCOUNT_EQUITY));
      GlobalVariableSet(GVKey("day"), dayId);
      GlobalVariableSet(GVKey("anchor"), anchor);
   }
   return GlobalVariableGet(GVKey("anchor"));
}

double StartBalance()
{
   if(InpInitialBalance > 0.0) return InpInitialBalance;
   if(!GlobalVariableCheck(GVKey("start")))
      GlobalVariableSet(GVKey("start"), AccountInfoDouble(ACCOUNT_BALANCE));
   return GlobalVariableGet(GVKey("start"));
}

// true = trading allowed. Call on every tick BEFORE any entry logic.
bool RiskGuardOk(string &reason)
{
   double eq = AccountInfoDouble(ACCOUNT_EQUITY);
   double dayLoss = DayAnchor() - eq;
   if(dayLoss >= DayAnchor() * InpMaxDailyLossPct / 100.0)
   { reason = "daily loss limit"; return false; }
   if(StartBalance() - eq >= StartBalance() * InpMaxTotalLossPct / 100.0)
   { reason = "total loss limit"; return false; }
   return true;
}
```

When the guard trips: close or hedge open positions per your rules, block new entries until the next server day (daily) or permanently (total), and log the reason once, not every tick.

Also count the risk of **open positions** before adding new ones: worst-case daily loss = current day loss + sum of distance-to-SL money of open trades + new trade risk. Reject the new trade if that exceeds the daily limit.

## 3. Exposure limits

- Max open positions per symbol and per EA (filter by `POSITION_MAGIC`).
- Max total risk open (sum of each position's money-at-SL) e.g. ≤ 3% equity.
- Correlated symbols (EURUSD/GBPUSD, XAUUSD/XAGUSD) count as one bucket; cap the bucket, not each symbol.
- Never open a position without an SL. Never widen an SL.

## Checklist

- [ ] Lot computed from equity × risk% ÷ loss per lot (via `OrderCalcProfit`)
- [ ] Volume rounded down to `SYMBOL_VOLUME_STEP`; below min lot → skip
- [ ] Margin checked with `OrderCalcMargin` before `OrderSend`
- [ ] Daily loss anchored to server midnight, stored in GlobalVariables
- [ ] Total drawdown limit with buffer below the firm's hard limit
- [ ] Open-trade risk included before adding a new trade
- [ ] Guard runs before entry logic on every tick; tripping is logged once
