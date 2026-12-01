---
name: mql5-ea-architecture
description: "Structure and robustness patterns for MQL5 Expert Advisors: event handlers, new-bar detection, indicator handles, CTrade usage, magic numbers, filling modes, retcode handling, state recovery after restart. Use when creating or refactoring an EA."
when_to_use: "Use when starting a new EA, splitting an EA into modules, or fixing order-send failures, repainting signals, or duplicate trades"
paths: ["**/*.mq5", "**/*.mqh"]
---
# MQL5 EA Architecture

## Layout

```
Experts/MyEA/
  MyEA.mq5          // inputs + event handlers only, thin
  Signal.mqh        // reads indicator buffers, returns BUY/SELL/NONE
  Risk.mqh          // lot sizing + guards (see mql5-risk-engine)
  Executor.mqh      // CTrade wrapper: send, modify, close, retries
  PositionBook.mqh  // finds this EA's positions by symbol + magic
```

Rules: the signal module never sends orders; the executor never decides direction; only the main file wires them together.

## Skeleton

```mql5
#property strict
#include <Trade/Trade.mqh>

input long   InpMagic      = 20260101;
input double InpRiskPct    = 0.5;
input ENUM_TIMEFRAMES InpTF = PERIOD_H1;

CTrade trade;
int    hFast = INVALID_HANDLE, hSlow = INVALID_HANDLE;

int OnInit()
{
   hFast = iMA(_Symbol, InpTF, 20, 0, MODE_EMA, PRICE_CLOSE);
   hSlow = iMA(_Symbol, InpTF, 50, 0, MODE_EMA, PRICE_CLOSE);
   if(hFast == INVALID_HANDLE || hSlow == INVALID_HANDLE) return INIT_FAILED;

   trade.SetExpertMagicNumber(InpMagic);
   trade.SetDeviationInPoints(20);
   trade.SetTypeFillingBySymbol(_Symbol);   // avoids "unsupported filling mode"
   return INIT_SUCCEEDED;
}

void OnDeinit(const int reason)
{
   if(hFast != INVALID_HANDLE) IndicatorRelease(hFast);
   if(hSlow != INVALID_HANDLE) IndicatorRelease(hSlow);
}

void OnTick()
{
   if(!IsNewBar(InpTF)) return;          // evaluate signals once per closed bar
   // 1. risk guard  2. manage open positions  3. signal  4. size  5. send
}
```

## New bar, closed-bar signals

Read signals from **bar 1** (last closed bar), never bar 0, or the signal repaints and backtests lie.

```mql5
bool IsNewBar(const ENUM_TIMEFRAMES tf)
{
   static datetime last = 0;
   datetime t = iTime(_Symbol, tf, 0);
   if(t == 0 || t == last) return false;
   last = t; return true;
}

bool ReadBuf(const int handle, const int shift, double &v)
{
   double b[];
   if(CopyBuffer(handle, 0, shift, 1, b) != 1) return false;  // data not ready
   v = b[0]; return true;
}
// fast[1] vs slow[1] and fast[2] vs slow[2] for a cross on the closed bar
```

If `CopyBuffer` returns fewer values, skip this tick; do not treat missing data as 0.

## Sending orders safely

```mql5
bool SendMarket(const ENUM_ORDER_TYPE type, const double lots, const double sl, const double tp)
{
   if(lots <= 0.0) return false;
   double price = (type == ORDER_TYPE_BUY) ? SymbolInfoDouble(_Symbol, SYMBOL_ASK)
                                           : SymbolInfoDouble(_Symbol, SYMBOL_BID);
   if(!StopsValid(type, price, sl, tp)) return false;

   bool ok = (type == ORDER_TYPE_BUY) ? trade.Buy(lots, _Symbol, price, sl, tp, "entry")
                                      : trade.Sell(lots, _Symbol, price, sl, tp, "entry");
   uint rc = trade.ResultRetcode();
   if(!ok || (rc != TRADE_RETCODE_DONE && rc != TRADE_RETCODE_PLACED))
   {
      PrintFormat("Send failed rc=%u %s", rc, trade.ResultRetcodeDescription());
      return false;   // REQUOTE/PRICE_CHANGED: retry on next tick with fresh price, max N times
   }
   return true;
}

// SL/TP must respect the broker's minimum stop distance.
bool StopsValid(const ENUM_ORDER_TYPE type, const double price, const double sl, const double tp)
{
   double minDist = SymbolInfoInteger(_Symbol, SYMBOL_TRADE_STOPS_LEVEL) * _Point;
   if(sl > 0 && MathAbs(price - sl) < minDist) return false;
   if(tp > 0 && MathAbs(price - tp) < minDist) return false;
   return true;
}
```

Normalize all prices with `NormalizeDouble(p, _Digits)` and, for instruments with tick size ≠ point (indices, some metals), round to `SYMBOL_TRADE_TICK_SIZE`.

## State and restarts

- Never keep "I have a trade open" in a variable only. On every tick, derive it from the terminal: loop `PositionsTotal()`, `PositionGetSymbol(i)`, filter `POSITION_MAGIC == InpMagic`.
- Persist anything else needed (day anchor, last trade time) in `GlobalVariableSet` or a file under `MQL5/Files`.
- One magic number per EA × strategy; never manage positions with another magic.

## Netting vs hedging

Check `ACCOUNT_MARGIN_MODE`. On netting accounts a SELL against an open BUY reduces it instead of opening a hedge; write close logic explicitly for both modes.

## Checklist

- [ ] Indicator handles created in `OnInit`, released in `OnDeinit`, checked for `INVALID_HANDLE`
- [ ] Signals use closed bars (shift ≥ 1), evaluated once per new bar
- [ ] `SetTypeFillingBySymbol`, deviation and magic set on `CTrade`
- [ ] Retcode checked after every send/modify/close; failures logged with description
- [ ] Stops validated against `SYMBOL_TRADE_STOPS_LEVEL`
- [ ] Position state re-derived from the terminal, not cached
- [ ] Works on both netting and hedging accounts, or refuses to start on the wrong one
