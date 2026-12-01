# Trader — Arquitectura y Guía de Desarrollo

## Stack

- **Frontend:** React 19 + Vite + Tailwind + shadcn/ui
- **Backend:** Express + TypeScript + Drizzle ORM  
- **BD:** PostgreSQL
- **Deploy:** Railway + GitHub
- **DevOps:** gstack (Garry Tan's AI workflow framework)

---

## 📋 G-Stack Skills Disponibles

G-Stack es un conjunto de 50+ herramientas automatizadas para desarrollo profesional con Claude Code.

### 🎯 Flujo Recomendado

1. **Planificación:** `/office-hours` → describe qué construir
2. **Diseño:** `/plan-ceo-review` o `/plan-design-review` → valida la idea
3. **Implementación:** `/autoplan` → plan automático de todas las reviews
4. **Revisión:** `/review` → audita cambios antes de push
5. **QA:** `/qa` → prueba en navegador real
6. **Release:** `/ship` → genera PR profesional

### 📚 Todas las Skills Disponibles

#### Planning & Architecture
- `/office-hours` — Describe una idea, Claude sugiere arquitectura
- `/autoplan` — Auto-review pipeline: CEO + design + eng + DX reviews
- `/plan-ceo-review` — CEO review (negocio, producto, riesgo)
- `/plan-design-review` — Design review (UX/UI, brand, accesibilidad)
- `/plan-eng-review` — Engineering review (arquitectura, performance, seguridad)
- `/plan-devex-review` — Developer experience review (DX, tooling, docs)
- `/plan-tune` — Tuning & optimization planning

#### Code Review & Quality
- `/review` — Full code review (detecta bugs, security issues, refactors)
- `/qa` — QA en navegador real (Playwright)
- `/qa-only` — QA sin review de código
- `/spec` — Specification writing & validation
- `/careful` — Adversarial code review (edge cases, attacks)
- `/security-review` — Security-focused audit (OWASP, STRIDE)

#### Specialized Reviews
- `/design-review` — UI/UX review (contraste, jerarquía, CTA)
- `/design-consultation` — Design consultation (propuestas visuales)
- `/ios-qa` — iOS-specific QA
- `/ios-fix` — iOS bug fixes
- `/ios-design-review` — iOS design review
- `/devex-review` — Developer experience review
- `/cso` — Chief Security Officer audit

#### Documentation & Release
- `/ship` — Ship PR con changelog, tests, review adversarial
- `/land-and-deploy` — Land PR + deploy automation
- `/document-generate` — Auto-generate docs from code
- `/document-release` — Release notes generation
- `/landing-report` — Landing page / blog post generation
- `/retro` — Post-mortem & retrospective analysis

#### Utilities & Tools
- `/browse` — Headless browser automation
- `/diagram` — Generate diagrams (mermaid, ascii)
- `/make-pdf` — PDF generation
- `/scrape` — Web scraping & data extraction
- `/investigate` — Investigate issues (logs, traces, stack overflow)
- `/learn` — Learn new technology/framework
- `/health` — System health check
- `/guard` — Safety guardrails & validation
- `/context-save` — Save conversation context
- `/context-restore` — Restore saved context
- `/skillify` — Convert prompt to reusable skill

#### Experimental
- `/benchmark` — Model benchmarking
- `/benchmark-models` — Compare models
- `/model-overlays` — Model comparison overlays
- `/canary` — Canary deployment
- `/freeze` — Freeze releases
- `/unfreeze` — Unfreeze releases

---

## 🚀 Primeros Pasos

Estás en `/home/user/trader` (proyecto activo).

**Prueba una skill ahora:**

```
/autoplan
```

Describe cualquier cambio que quieras hacer y déjalo hacer la review automática.

---

## 📝 Convenciones de Proyecto

- Usa `/review` antes de cada push
- Usa `/qa` antes de deploy a producción
- Usa `/office-hours` para ideas nuevas
- Usa `/ship` para crear PR

---

## Próximos Pasos

1. Revisa el repo activo: `/home/user/trader`
2. Abre una rama con tu cambio
3. Corre `/autoplan` para validación automática
4. Corre `/ship` para crear la PR

¡G-Stack está listo! 🎉

---

## Skills instaladas e inventario

- Inventario completo (qué se instaló, de dónde, licencias, qué se descartó, fuentes de datos y pendientes): `docs/INVENTARIO-SKILLS.md`. Léelo cuando el usuario pregunte por skills, repos, datos de mercado o qué usar para trading/datos.
- Skills del proyecto: `.claude/skills/` (origen y licencias en `.claude/skills/README.md`).
- Datos gratis: `npm install` y luego `npm run data:dukascopy -- -i eurusd -from 2024-01-01 -to 2024-02-01 -t m1 -f csv -dir data/raw/dukascopy`. `data/` no se sube a git.
- Datos de tu MT5 (ticks, velas, operaciones): skill `mt5cli`. En la PC/VPS con Windows y MT5 abierto: `pip install -U "mt5cli[parquet]" MetaTrader5`, luego p. ej. `mt5cli -o data/ticks_eurusd.parquet ticks-range --symbol EURUSD --date-from 2024-06-03 --date-to 2024-06-04 --flags ALL` o `mt5cli -o data/eurusd_m1.parquet rates-range --symbol EURUSD --timeframe M1 --date-from 2024-01-01 --date-to 2024-12-31`. Fechas en hora del servidor del bróker; nunca pasar la contraseña en el comando.
