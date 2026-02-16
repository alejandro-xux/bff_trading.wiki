# Changelog

Historial de cambios del BFF Trading System, organizado cronologicamente.

## v1.0.2 (actual)

### Infraestructura y UI
- **SCREENER_MAX_WORKERS configurable** — Permite reducir workers a 3 para t3.micro (1GB RAM)
- **AWS Costs modal mobile** — Mejora de layout responsivo
- **Mobile header** — MarketStatus junto al avatar en mobile
- **PipelineSignals** — Nuevo componente unificado reemplazando KpiCards y FunnelChart
- **Avatar dropdown menu** — Rediseno del header con menu de usuario
- **Responsive logo** — Logo adaptativo para mobile
- **iOS viewport fix** — `dvh` para 100% height real en iOS
- **Login mobile** — Layouts separados desktop/mobile sin scroll
- **OceanTides branding** — Logo y diseno de marca

### Deployment
- **.dockerignore** — Excluye venv y archivos innecesarios del build
- **Health endpoint version** — `/api/health` muestra version
- **GitHub Actions CI/CD** — Pipeline automatizado: rsync → Docker rebuild → health check
- **AWS credentials en Docker** — Variables de entorno para Cost Explorer

## v1.0.0

### AWS Costs Dashboard
- **AWS Cost Explorer integration** — Monitoreo de costos con cache 24h
- **AwsCostsModal** — Summary cards, Free Tier progress, cost by service, daily chart

### Indicadores (5 → 6 → 9)
- **+3 indicadores** — Divergencia StochRSI, Divergencia MACD, Tweezer Bottom
- **Bollinger Bottom** — 6to indicador SLI con soporte MTF
- **Fix divergence lookback** — Ajustado a 25 para disponibilidad de datos 233m
- **Fix indicator detection rates** — Mejora de estabilidad API

### Autenticacion
- **Google OAuth** — Login con whitelist de 3 emails
- **SSE progress auth** — Fix de autenticacion en Server-Sent Events

### Market Calendar
- **Alpaca calendar sync** — Sincronizacion de festivos y early closes
- **Holiday alerts** — Alertas en header para proximos eventos

### Scans Programados
- **APScheduler** — SLI 233m a 1:25 PM ET, Full Close a 4:05 PM ET
- **Scan type filtering** — Tabs en frontend por tipo de scan

### MTF Modal
- **Per-timeframe breakdown** — Popover mostrando 9 indicadores x 2 timeframes
- **Confidence tooltip** — Score breakdown con barra de progreso

### Optimizaciones
- **SLI Skip** — Skip Fase 4-5 cuando SLI < 3 (ahorra ~62% API calls)
- **Fix stale data bug** — API retornaba bars viejos en vez de recientes
- **Market structure accuracy** — Weekly RANGE 57%→20%, Daily 59%→26%

## v0.5.0

### Full Market Screener
- **~12K US equities** — Scan del universo completo con cache SQLite y paralelismo
- **RTH Coverage Filter** — Filtro 85% para calidad de datos 233m
- **Scan progress real-time** — SSE para monitoreo de progreso

### Frontend
- **React + Vite + Tailwind** — Dashboard con tablas interactivas
- **BuyTable + WatchlistTable** — TanStack Table con sorting y links a TradingView

## v0.3.0

### Backtesting
- **backtest.py** — Simulacion de scanner sobre datos historicos
- **Symbol analysis** — Analisis detallado por simbolo

### Scanner + Notificaciones
- **Scanner completo** — Pipeline 6 fases con logging (loguru)
- **Telegram** — Notificaciones de senales via bot

### Broker Integration
- **AlpacaClient** — REST client con retry (3 intentos)
- **DataFetcher** — Cache + rate limiter (180 req/min)
- **OrderExecutor** — Modulo base de ejecucion

## v0.1.0

### Setup Inicial
- **Indicadores base** — Christmas Cross, StochRSI, MACD, DMI (4 indicadores)
- **Core modules** — VolatilityFilter, SLIAnalyzer, MTFValidator, SignalGenerator
- **Config** — BFF_CONFIG centralizado con 3 fases
- **Project structure** — Estructura modular con separacion de concerns

---

**Siguiente:** [Roadmap](10-Roadmap) | **Indice:** [Home](Home)
