# Arquitectura - Overview

## Diagrama General

```
                            Internet (HTTPS)
                                 |
                          +-----------+
                          |   Nginx   |  :80/:443 → reverse proxy
                          +-----------+
                                 |
                    +------------+------------+
                    |                         |
               /api/*                    /* (SPA)
                    |                         |
            +-------+-------+        +-------+-------+
            |  FastAPI App  |        | React Frontend |
            |    :8000      |        | (static files) |
            +-------+-------+        +---------------+
                    |
       +------------+------------+-----------+
       |            |            |           |
  +----+----+  +----+----+  +---+---+  +----+----+
  |   API   |  |  Core   |  |  DB   |  |Scheduler|
  | Routes  |  | Engine  |  | Cache |  |APSched  |
  +----+----+  +----+----+  +---+---+  +----+----+
       |            |            |           |
       |       +----+----+      |      +----+----+
       |       | Broker  |      |      | Market  |
       |       | Alpaca  |      |      |Calendar |
       |       +----+----+      |      +---------+
       |            |           |
       |    +-------+-------+  |
       |    | Rate Limiter  |  |
       |    +-------+-------+  |
       |            |          |
       |    +-------+-------+  |
       |    |  Alpaca API   |  |
       |    | (Paper/Live)  |  |
       |    +---------------+  |
       |                       |
       |    +-------+-------+  |
       +----| Telegram Bot  |  |
       |    +---------------+  |
       |                       |
       +--------> SQLite <-----+
                (WAL mode)
                data/bff_cache.db
```

## Modulos del Sistema

| Modulo | Directorio | Responsabilidad |
|--------|-----------|-----------------|
| **API** | `api/` | FastAPI server, routes, auth, middleware |
| **Core** | `core/` | Signal generation: Volatility, SLI, MTF, Market Structure |
| **Broker** | `broker/` | Alpaca client, data fetcher, rate limiter, order executor |
| **DB** | `db/` | SQLite cache (bars, assets, scan results, calendar) |
| **Indicators** | `indicators/` | 9 indicadores tecnicos individuales |
| **Screener** | `screener/` | Universe discovery y pre-filtro |
| **Config** | `config/` | Settings centralizados, env vars |
| **Utils** | `utils/` | Logger, rate limiter, notifications, calculations |
| **Frontend** | `frontend/` | React 19 + TypeScript + Vite 7 + TailwindCSS 4 |
| **Deploy** | `deploy/` | CloudFormation, scripts, Nginx, systemd |

## Archivos Root

| Archivo | Proposito |
|---------|-----------|
| `main.py` | CLI entry point para scans manuales |
| `scanner.py` | Orquestador del scan completo (6 fases) |
| `scan_scheduler.py` | APScheduler para scans automaticos |
| `market_calendar.py` | Sync NYSE/NASDAQ calendar desde Alpaca |
| `aws_costs.py` | AWS Cost Explorer integration |
| `Dockerfile` | Multi-stage build (Node + Python) |
| `docker-compose.yml` | Orchestracion de servicios |

## Flujo de un Scan Completo

```
1. Trigger (manual / scheduler / API)
        |
2. scanner.py: scan_full_market(scan_type)
        |
3. Phase 0: UniverseProvider.get_tradable_universe()    →  ~11,000 simbolos
        |
4. Phase 1: UniverseProvider.prefilter()                →  ~2,500 candidatos
        |
5. Phase 2: VolatilityFilter.check()                    →  ~1,500 pasan
        |
6. Phase 3: Market Structure + SLI 233m                 →  BUY/WATCHLIST/WAIT/SKIP
        |     (si SLI < 3, salta Phases 4-5)
        |
7. Phase 4-5: MTFValidator.validate() (1D + 3D)
        |
8. Output: SQLite → Dashboard + Telegram alerts
```

## Patrones Arquitectonicos

1. **Pipeline con Early Exit** - Cada fase puede descartar simbolos antes de la siguiente
2. **Cache-First** - SQLite WAL para evitar llamadas redundantes a Alpaca
3. **Parallel Processing** - ThreadPoolExecutor para escanear miles de simbolos
4. **Rate Limiting** - Token bucket (180 calls/min) respeta limites de Alpaca
5. **Event Streaming** - SSE para progreso en tiempo real del scan
6. **SPA Serving** - FastAPI sirve React build + API en el mismo puerto

---

**Siguiente:** [Stack Tecnologico](01-Arquitectura-Stack-Tecnologico) | **Indice:** [Home](Home)
