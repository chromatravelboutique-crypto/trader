# Skills del proyecto

| Skill | Origen | Licencia |
|---|---|---|
| ml4t-walk-forward-cv, ml4t-deflated-sharpe, ml4t-cost-model, ml4t-purging-embargo, ml4t-cpcv, ml4t-transaction-costs, ml4t-lookahead-bias | [ml4t/skills](https://github.com/ml4t/skills) @ 6918575 | Apache 2.0 (ver LICENSE-ml4t y NOTICE-ml4t) |
| mql5-risk-engine, mql5-ea-architecture, mql5-backtest-lab | Escritas para este repo | Propias del proyecto |

Las skills ml4t están copiadas sin modificaciones. Para actualizar, vuelve a copiar el `SKILL.md` correspondiente desde el repo de origen.

## Trading, cuantitativo y datos (añadidas)

| Skills | Origen | Licencia |
|---|---|---|
| ml4t-continuous-futures, ml4t-calendar-ops, ml4t-build-bars, ml4t-validate-data, ml4t-triple-barrier, ml4t-meta-labels, ml4t-feature-selection, ml4t-backtest-overfitting, ml4t-data-leakage, ml4t-non-stationarity, ml4t-regime-awareness, ml4t-survivorship-bias, ml4t-stationarity-tests, ml4t-shap-analysis, ml4t-drift-detection, ml4t-tearsheet, ml4t-sensitivity-analysis | ml4t/skills @ 6918575 | Apache 2.0 (LICENSE-ml4t) |
| futures-position-sizer, position-sizer, drawdown-circuit-breaker, backtest-expert, pre-trade-discipline-gate, mt5-robot-tester, trade-performance-coach | tradermonty/claude-trading-skills @ 7dbb808 | MIT (LICENSE-tradermonty) |
| mql5-indicator-patterns, log-reader, adaptive-wfo-epoch, sharpe-ratio-non-iid-corrections, exchange-session-detector | terrylica/cc-skills @ 4061278 | MIT (LICENSE-terrylica) |
| mql-developer | ThomasPraun/mql-developer @ 3b5e358 | MIT (mql-developer/LICENSE) |
| cointegration-analysis, mean-reversion, kelly-criterion, regime-detection, volatility-modeling, slippage-modeling | agiprolabs/claude-trading-skills @ 981e1d7 | MIT (LICENSE-agiprolabs) |
| monte-carlo-simulation, overfitting-prevention, order-flow-analysis | brainbytes-dev/everything-claude-trading @ 9a8fcfc | MIT (LICENSE-brainbytes) |
| backtesting-bias-avoidance, stats-test-picker | JerryLiu369/awesome-quant-skills @ 520ee42 (orígenes MIT indicados en cada SKILL.md) | MIT (LICENSE-jerryliu369) |
| exploratory-data-analysis, polars, statsmodels, scikit-learn, timesfm-forecasting | K-Dense-AI/scientific-agent-skills @ 4c84072 | MIT (LICENSE-k-dense) |
| optimizing-parquet-storage, implementing-data-quality-checks, writing-idempotent-transformations | Unknown-333/awesome-data-engineering-skills @ 1a9bde3 | Apache 2.0 (LICENSE-unknown-333) |
| data-profile | DataWithBaraa/claude-code-data-engineering-skills @ c44e0bd | MIT (LICENSE-datawithbaraa) |

Cambios respecto al original (revisión de seguridad):
- Eliminada la línea `allowed-tools` del frontmatter: Claude pide permiso antes de usar Bash/Write.
- Eliminada la instrucción "Self-Evolving Skill" de las skills de terrylica: Claude no debe reescribir skills por su cuenta.
- En backtesting-bias-avoidance y stats-test-picker el comentario de atribución se movió debajo del frontmatter para que se lea la descripción.
- Excluidos `.git`, `examples/` de timesfm-forecasting y el PDF/figuras con copyright de sharpe-ratio-non-iid-corrections (el SKILL.md aún los menciona).
- No incluidas: vectorbt-backtest / vectorbt-optimize (dependen de OpenAlgo y leen `.env`).
- Los scripts (`scripts/`) son locales; ninguno hace llamadas de red salvo las librerías de datos que el usuario decida usar (yfinance, etc.).
| mt5cli | [dceoy/mt5cli](https://github.com/dceoy/mt5cli) @ 7347979 | MIT (LICENSE-mt5cli) |
| dukascopy-data | Escrita para este repo (usa [dukascopy-node](https://github.com/Leo4815162342/dukascopy-node), MIT) | Propia |

mt5cli exporta velas, ticks, símbolos y operaciones de MetaTrader 5 a CSV/Parquet/SQLite. Requiere Windows + MT5 (`pip install -U "mt5cli[parquet]" MetaTrader5`). Usa variables de entorno `MT5_LOGIN`/`MT5_PASSWORD`/`MT5_SERVER`, nunca la contraseña en la línea de comandos.
