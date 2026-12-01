# Inventario de skills — Trading

Fecha: 2026-12-01 · Repo `trader` · PR: https://github.com/chromatravelboutique-crypto/trader/pull/1 (rama `ccr-d4eaf8be-b94chy` → `claude/chroma-crypto-setup-i6OR4`).

Inventario de la agencia de viajes: `chromatravel.online/docs/INVENTARIO-SKILLS.md`.

---

## 1. Resumen

**62 skills** en `.claude/skills/` (58 de terceros + 4 propias), más `dukascopy-node` en `package.json` y `data/` en `.gitignore`. Origen, commit y licencia de cada skill en `.claude/skills/README.md`; licencias en `.claude/skills/LICENSE-*`.

---

## 2. Instalado

### 2.1 Skills de terceros

| Origen (licencia) | Skills |
|---|---|
| **ml4t/skills** (Apache 2.0) | `ml4t-walk-forward-cv`, `ml4t-deflated-sharpe`, `ml4t-cost-model`, `ml4t-purging-embargo`, `ml4t-cpcv`, `ml4t-transaction-costs`, `ml4t-lookahead-bias`, `ml4t-continuous-futures`, `ml4t-calendar-ops`, `ml4t-build-bars`, `ml4t-validate-data`, `ml4t-triple-barrier`, `ml4t-meta-labels`, `ml4t-feature-selection`, `ml4t-backtest-overfitting`, `ml4t-data-leakage`, `ml4t-non-stationarity`, `ml4t-regime-awareness`, `ml4t-survivorship-bias`, `ml4t-stationarity-tests`, `ml4t-shap-analysis`, `ml4t-drift-detection`, `ml4t-tearsheet`, `ml4t-sensitivity-analysis` |
| **tradermonty/claude-trading-skills** (MIT) | `futures-position-sizer`, `position-sizer`, `drawdown-circuit-breaker`, `backtest-expert`, `pre-trade-discipline-gate`, `mt5-robot-tester`, `trade-performance-coach` |
| **terrylica/cc-skills** (MIT) | `mql5-indicator-patterns`, `log-reader`, `adaptive-wfo-epoch`, `sharpe-ratio-non-iid-corrections`, `exchange-session-detector` |
| **ThomasPraun/mql-developer** (MIT) | `mql-developer` |
| **agiprolabs/claude-trading-skills** (MIT) | `cointegration-analysis`, `mean-reversion`, `kelly-criterion`, `regime-detection`, `volatility-modeling`, `slippage-modeling` |
| **brainbytes-dev/everything-claude-trading** (MIT) | `monte-carlo-simulation`, `overfitting-prevention`, `order-flow-analysis` |
| **JerryLiu369/awesome-quant-skills** (MIT) | `backtesting-bias-avoidance`, `stats-test-picker` |
| **K-Dense-AI/scientific-agent-skills** (MIT) | `exploratory-data-analysis`, `polars`, `statsmodels`, `scikit-learn`, `timesfm-forecasting` |
| **Unknown-333/awesome-data-engineering-skills** (Apache 2.0) | `optimizing-parquet-storage`, `implementing-data-quality-checks`, `writing-idempotent-transformations` |
| **DataWithBaraa/claude-code-data-engineering-skills** (MIT) | `data-profile` |
| **dceoy/mt5cli** (MIT) | `mt5cli` |

### 2.2 Skills propias (escritas para este repo)

| Skill | Para qué |
|---|---|
| `mql5-risk-engine` | Lote por % de riesgo (`OrderCalcProfit`), normalización de volumen, límites de DD diario/total estilo prop firm, exposición |
| `mql5-ea-architecture` | Estructura de EAs, velas cerradas, `CTrade`, retcodes, stops mínimos, estado tras reinicio, netting/hedging |
| `mql5-backtest-lab` | Strategy Tester con ticks reales, forward, `OnTester` personalizado, robustez, exportar trades |
| `dukascopy-data` | Cómo descargar datos gratis de Dukascopy con `dukascopy-node` |

> El código MQL5 de los ejemplos no se compiló (no hay MetaEditor en la nube): compilar y probar en demo.

### 2.3 Por área

| Área | Skills |
|---|---|
| Futuros | `futures-position-sizer`, `ml4t-continuous-futures`, `ml4t-calendar-ops`, `exchange-session-detector`, `order-flow-analysis` |
| CFDs / MT5 | `mt5cli`, `mql-developer`, `mql5-*`, `log-reader`, `mt5-robot-tester`, `dukascopy-data` |
| Riesgo y disciplina | `drawdown-circuit-breaker`, `pre-trade-discipline-gate`, `position-sizer`, `kelly-criterion`, `trade-performance-coach`, `mql5-risk-engine` |
| Backtest y validación | `backtest-expert`, `backtesting-bias-avoidance`, `overfitting-prevention`, `monte-carlo-simulation`, `adaptive-wfo-epoch`, `sharpe-ratio-non-iid-corrections`, `ml4t-walk-forward-cv`, `ml4t-deflated-sharpe`, `ml4t-cpcv`, `ml4t-backtest-overfitting`, `ml4t-tearsheet`, `ml4t-sensitivity-analysis`, `mql5-backtest-lab` |
| Estrategias | `mean-reversion`, `cointegration-analysis`, `regime-detection`, `volatility-modeling`, `slippage-modeling` |
| ML financiero | `ml4t-triple-barrier`, `ml4t-meta-labels`, `ml4t-feature-selection`, `ml4t-data-leakage`, `ml4t-non-stationarity`, `ml4t-regime-awareness`, `ml4t-shap-analysis`, `ml4t-drift-detection`, `ml4t-lookahead-bias`, `ml4t-purging-embargo` |
| Ciencia de datos | `polars`, `statsmodels`, `scikit-learn`, `exploratory-data-analysis`, `timesfm-forecasting`, `stats-test-picker`, `ml4t-stationarity-tests` |
| Ingeniería de datos | `ml4t-build-bars`, `ml4t-validate-data`, `data-profile`, `implementing-data-quality-checks`, `optimizing-parquet-storage`, `writing-idempotent-transformations` |

### 2.4 Herramienta instalada: `dukascopy-node`

- `package.json` con `dukascopy-node` **1.51.1** fijo (MIT, 23 paquetes, sin scripts de instalación).
- Comandos: `npm run data:dukascopy`, `npm run data:ejemplo:eurusd-m1`, `npm run data:ejemplo:xauusd-tick`.
- `data/`, `node_modules/` y la caché están en `.gitignore`.
- **No probado aquí**: la sesión en la nube bloquea `datafeed.dukascopy.com` (403). Ejecutar en tu PC/VPS: `git pull && npm install && npm run data:ejemplo:eurusd-m1`.

### 2.5 Guía: skills de trading y para qué sirve cada una

Claude las activa solo cuando pides algo relacionado, o se llaman con `/nombre-de-la-skill`.

#### MetaTrader 5 / CFDs
| Skill | Para qué |
|---|---|
| `mql-developer` | Programar EAs, indicadores y scripts MQL4/MQL5 |
| `mql5-ea-architecture` ⭐ | Estructura robusta de un EA |
| `mql5-risk-engine` ⭐ | Lote por % de riesgo, límites de DD estilo prop firm |
| `mql5-backtest-lab` ⭐ | Backtest/optimización honestos en el Strategy Tester |
| `mql5-indicator-patterns` | Patrones para indicadores |
| `log-reader` | Leer logs/errores de MT5 |
| `mt5-robot-tester` | Probar muchos EAs en lote (necesita Windows) |
| `mt5cli` | Exportar datos de tu MT5 a CSV/Parquet/SQLite |
| `dukascopy-data` ⭐ | Datos gratis de forex, índices CFD, oro, petróleo |

#### Futuros
| Skill | Para qué |
|---|---|
| `futures-position-sizer` | Cuántos contratos operar (ES, NQ, MES, MNQ, GC, CL…) |
| `ml4t-continuous-futures` | Unir contratos con rollover ajustado |
| `exchange-session-detector` | Horarios de CME, festivos, horario de verano |
| `ml4t-calendar-ops` | Calendarios de sesiones |
| `order-flow-analysis` | Análisis de flujo de órdenes |

#### Riesgo y disciplina
| Skill | Para qué |
|---|---|
| `drawdown-circuit-breaker` | Parar al llegar al límite de pérdida diario/semanal/mensual |
| `pre-trade-discipline-gate` | Checklist antes de entrar (evita revancha o falta de plan) |
| `position-sizer` | Tamaño de posición (pensado para acciones) |
| `kelly-criterion` | Tamaño óptimo por Kelly (pensado para cripto) |
| `trade-performance-coach` | Revisar tus operaciones y errores de comportamiento |

#### Backtest y validación
| Skill | Para qué |
|---|---|
| `backtest-expert` | Método general de backtesting |
| `backtesting-bias-avoidance` | Evitar look-ahead, supervivencia y sobreajuste |
| `overfitting-prevention` | Que la estrategia no funcione solo en el pasado |
| `monte-carlo-simulation` | Estimar el drawdown real con escenarios |
| `adaptive-wfo-epoch` | Ventanas de la optimización walk-forward |
| `ml4t-walk-forward-cv` | Validación con ventanas que avanzan en el tiempo |
| `ml4t-deflated-sharpe` | Corregir el Sharpe tras probar muchas variantes |
| `sharpe-ratio-non-iid-corrections` | Saber si el Sharpe es significativo de verdad |
| `ml4t-cpcv` | Validación cruzada combinatoria |
| `ml4t-purging-embargo` | Separar bien entrenamiento y prueba |
| `ml4t-backtest-overfitting` | Corregir por probar muchas hipótesis |
| `ml4t-cost-model` / `ml4t-transaction-costs` / `slippage-modeling` | Comisiones, spread y slippage |
| `ml4t-tearsheet` | Reporte de resultados |
| `ml4t-sensitivity-analysis` | Robustez de los parámetros |

#### Estrategias y mercado
| Skill | Para qué |
|---|---|
| `mean-reversion` | Reversión a la media (Hurst, z-score) |
| `cointegration-analysis` | Pairs trading |
| `regime-detection` | Tendencia, rango o alta volatilidad |
| `volatility-modeling` | GARCH, EWMA |
| `ml4t-regime-awareness` | Ajustar el riesgo según el régimen |

#### Machine learning para trading
`ml4t-triple-barrier`, `ml4t-meta-labels`, `ml4t-feature-selection`, `ml4t-data-leakage`, `ml4t-lookahead-bias`, `ml4t-non-stationarity`, `ml4t-drift-detection`, `ml4t-shap-analysis`, `ml4t-survivorship-bias`.

#### Skills de trading que ya tenías en tu cuenta (no están en el repo)
`eric-trader-pro`, `xauusd-pro-specialist`, `ea-auditor-pro-v2`, `ea-auditor-pro-v3`, `eric-darwinex-zero-system`, `eric-ea-monetizer-mql5-darwinex`, `modo-pro-trading-ia-eas`, `actuario-trader-pro-dev`, `edge-ai-prediccion-auto-adaptacion`, `you-are-a-senior-mql4mql5-developer-and-trading-systems-auditor`, `you-are-executing-a-structured-trading-system-development`.

**Para empezar:** CFDs en MT5 → `mql-developer`, `mql5-risk-engine`, `mt5cli`, `dukascopy-data`, `backtest-expert`. Futuros → `futures-position-sizer`, `ml4t-continuous-futures`, `drawdown-circuit-breaker`, `overfitting-prevention`.

### 2.6 Guía: ciencia e ingeniería de datos para trading

#### Ingeniería de datos (obtener, limpiar, guardar)
| Paso | Skill | Para qué |
|---|---|---|
| Obtener | `mt5cli` | Velas, ticks y operaciones de tu MT5 |
| | `dukascopy-data` ⭐ | Histórico gratis de forex y CFDs |
| Revisar | `data-profile` | Primer vistazo: formato, columnas, huecos |
| | `ml4t-validate-data` | Huecos, precios congelados, atípicos, ticks duplicados |
| | `implementing-data-quality-checks` | Revisiones automáticas al llegar datos nuevos |
| Transformar | `ml4t-continuous-futures` | Contratos de futuros sin saltos falsos |
| | `ml4t-build-bars` | Velas por tiempo, volumen o monto a partir de ticks |
| | `ml4t-calendar-ops` | Fechas, festivos y zonas horarias |
| | `exchange-session-detector` | Sesiones Asia/Londres/NY y CME |
| Guardar | `optimizing-parquet-storage` | Años de ticks en archivos ligeros y rápidos |
| | `writing-idempotent-transformations` | Repetir una descarga sin duplicar datos |

#### Ciencia de datos (analizar y modelar)
| Paso | Skill | Para qué |
|---|---|---|
| Manipular | `polars` | Millones de velas/ticks muy rápido |
| Explorar | `exploratory-data-analysis` | Distribuciones, faltantes, posibles fugas |
| | `stats-test-picker` | Elegir la prueba estadística correcta |
| Estadística | `statsmodels` | Regresiones, ARIMA, econometría |
| | `ml4t-stationarity-tests` | ADF, KPSS |
| | `ml4t-non-stationarity` | Series cuyo comportamiento cambia |
| | `volatility-modeling` | GARCH, EWMA |
| | `regime-detection` | Régimen de mercado |
| Pronóstico | `timesfm-forecasting` | Pronósticos con TimesFM de Google |
| ML | `scikit-learn` | Clasificación y regresión |
| | `ml4t-triple-barrier` | Etiquetar operaciones (TP, SL, tiempo) |
| | `ml4t-meta-labels` | Segundo modelo que filtra señales malas |
| | `ml4t-feature-selection` | Elegir variables |
| Evitar errores | `ml4t-data-leakage` / `ml4t-lookahead-bias` | Que el modelo no vea el futuro |
| | `ml4t-purging-embargo` / `ml4t-walk-forward-cv` / `ml4t-cpcv` | Validación correcta en series de tiempo |
| Explicar y vigilar | `ml4t-shap-analysis` | Qué variables mueven las predicciones |
| | `ml4t-drift-detection` | Detectar cuando el modelo deja de funcionar |

#### Flujo típico
1. **Descargar**: `dukascopy-data` o `mt5cli` (CFDs), Databento (futuros)
2. **Validar**: `data-profile` + `ml4t-validate-data`
3. **Preparar**: `ml4t-continuous-futures`, `ml4t-build-bars`
4. **Guardar**: `optimizing-parquet-storage`
5. **Analizar**: `polars`, `exploratory-data-analysis`, `statsmodels`
6. **Modelar**: `ml4t-triple-barrier` + `scikit-learn`, validando con `ml4t-walk-forward-cv`
7. **Probar la estrategia**: `backtest-expert` + `ml4t-deflated-sharpe`

También disponible sin instalar: plugin `data` de tu cuenta (`data:explore-data`, `data:analyze`, `data:statistical-analysis`, `data:data-visualization`).

## 3. Revisión de seguridad aplicada

Escaneo de todos los archivos (incluidos scripts) buscando: red, ejecución de comandos, `eval`/`exec`, borrado de archivos, instrucciones ocultas para Claude, caracteres invisibles y comentarios HTML. **No se encontró nada malicioso.**

Cambios hechos al instalar:
- Quitada la línea `allowed-tools` (Bash/Write sin pedir permiso) de las skills que la traían.
- Quitada la instrucción "Self-Evolving Skill" (Claude reescribiendo la skill solo) de las 5 de terrylica.
- Excluidos `.git`, `examples/` de timesfm y el PDF/figuras con copyright de `sharpe-ratio-non-iid-corrections`.
- Movido el comentario de atribución debajo del frontmatter en `backtesting-bias-avoidance` y `stats-test-picker`.
- No instaladas: `vectorbt-backtest` / `vectorbt-optimize` (leen `.env`, dependen de OpenAlgo).

Código revisado a mano y legítimo: dashboard de `mt5-robot-tester` (solo 127.0.0.1), `subprocess` para lanzar MT5 o leer memoria del sistema.

---

## 4. Encontrado y útil, **no instalado**

### 4.1 Trading / futuros
| Repo | Licencia | Nota |
|---|---|---|
| NT-NinjaTrader/mcp-skills | Apache | **Oficial NinjaTrader/Tradovate**: 13 skills (`pretrade-risk`, `contract-intel`, `position-watchdog`, `trade-journal`…). Requiere su MCP (beta) y cuenta |
| ariadng/metatrader-mcp-server | MIT | Conecta Claude con MT5 (datos y órdenes). Windows/VPS. Probar en demo |
| 0xjmp/mcp-tradovate | MIT | No oficial, sin actualizar desde 2025-03 |
| tradermonty `cot-contrarian-detector` | MIT | Necesita API de FMP (puede ser de pago) |
| HKUDS/Vibe-Trading | MIT | 93 skills, 13 motores de backtest |
| LLMQuant/skills | MIT | Depende de su servidor de datos |
| staskh/trading_skills | MIT | Acciones/opciones con Yahoo Finance |
| shakeebshaan/claude-code-quant-skills | MIT | `backtest-review`, `risk-report`, `strategy-critique` |
| mphinance/alpha-skills | MIT | 229 skills mezcladas |
| wshobson/agents | MIT | `backtesting-frameworks`, `risk-metrics-calculation` |

### 4.2 Ciencia e ingeniería de datos
| Repo | Licencia | Nota |
|---|---|---|
| motherduckdb/mcp-server-motherduck | MIT | SQL sobre DuckDB/Parquet locales, gratis |
| dbt-labs/dbt-agent-skills | Apache | Oficial dbt (no usas dbt) |
| takusaotome/claude-skills-library | MIT | `data-scientist` |
| oaustegard/claude-skills | MIT | `exploring-data` |
| gordonmurray/data-engineering-skills | MIT | Iceberg, streaming |
| Yuuzulight/db-artisan | MIT | Esquemas, ETL, DuckDB |
| gauss314/skills | MIT | FRED, Alpha Vantage, Finnhub (algunas con API key) |

Ya disponible sin instalar: plugin `data:*` (`data:explore-data`, `data:analyze`, `data:sql-queries`, `data:statistical-analysis`…).
---

## 5. Fuentes de datos de mercado

| Fuente | Costo | Mercado | Notas |
|---|---|---|---|
| **Dukascopy** (`dukascopy-node`, instalado) | Gratis | Forex, índices CFD, metales, energía | Ticks y velas, UTC, bid/ask separados |
| **Tu MT5** (`mt5cli`, instalado) | Gratis | Tus CFDs | Spread real de tu bróker, hora del servidor |
| **yfinance** (Apache) | Gratis | Futuros diarios (ES=F, NQ=F…) | Intradía muy limitado |
| **CFTC COT** | Gratis | Futuros (posicionamiento) | Semanal |
| **Databento** | $125 de crédito al registrarse, luego desde $0.50/GB | CME/CBOT/NYMEX/COMEX desde 2010 | Mejor histórico de futuros |
| Demo NinjaTrader/Tradovate | Gratis en prueba | Futuros | Histórico intradía limitado |

No existe fuente gratuita verificada de **ticks históricos de futuros CME**.

---
## 6. Descartado

| Motivo | Repos |
|---|---|
| Sin licencia (no se puede copiar) | ghwmelite-dotcom/claude-skills, hushamQA/mql5-pro-skill, MichelePolo/ClaudeTrading, marketcalls/vectorbt-backtesting-skills, HyperFrequency/skills, felipekuhn87/ninjatrader-claude-mcp, Nice-Wolf-Studio/databento-mcp-server, ComposioHQ/awesome-claude-skills, openai/skills, proflead/codex-skills-library |
| No existen | nawf-dev/mq5_skills, schroeder247/ninjatrader-mcp-server, katunet/Dukascopy_mcp_server, drui9/tickterial, vasilyu1983/ai-agents-public |
| Abandonados | giuse88/duka (2017) |
| Licencia propietaria | databricks/databricks-agent-skills |
| Scripts del "Modo IA" de Google | URLs rotas, instalaban ~100 skills sin revisar en `.claude` y `.codex` |

---

## 7. Pendientes

1. **MQL5**: compilar y probar en demo el código de las skills propias (`mql5-*`).
2. **Dukascopy**: descargar desde tu PC/VPS (bloqueado en la nube): `npm install && npm run data:ejemplo:eurusd-m1`.
3. **Futuros**: abrir cuenta en Databento y usar los $125 de crédito para histórico de CME.
4. **Opcionales**: MCP oficial de NinjaTrader (futuros), `metatrader-mcp-server` (MT5).
5. **Fusionar** el PR #1.

---

## 8. Commits

| Commit | Contenido |
|---|---|
| `60e7c5e` | 7 skills ml4t de validación |
| `f2d15f1` | 3 skills MQL5 propias |
| `01fcbe8` | 50 skills de trading, quant y datos |
| `a8bf95d` | Arreglo de frontmatter en 2 skills |
| `17fe0b3` | `mt5cli` |
| `8c4b029` | `dukascopy-node` + skill `dukascopy-data` |
| `435b73e`…`517c9c2` | Inventario y referencia en `CLAUDE.md` |
