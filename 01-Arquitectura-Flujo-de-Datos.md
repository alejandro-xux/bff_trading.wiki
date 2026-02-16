# Arquitectura - Flujo de Datos

## 1. Request Lifecycle (Dashboard)

```
Browser                 Nginx                FastAPI               SQLite
  |                       |                     |                    |
  |--- GET /api/summary-->|                     |                    |
  |                       |--- proxy_pass ----->|                    |
  |                       |                     |--- JWT validate   |
  |                       |                     |--- query -------->|
  |                       |                     |<-- results -------|
  |                       |<--- JSON response --|                    |
  |<-- JSON --------------|                     |                    |
```

## 2. Flujo de Autenticacion

```
Browser                     FastAPI              Google API
  |                            |                     |
  | 1. Google OAuth popup      |                     |
  |--------------------------->|                     |
  |    access_token            |                     |
  |                            |                     |
  | 2. POST /api/auth/google   |                     |
  |    {access_token}          |                     |
  |--------------------------->|                     |
  |                            | 3. Validate token   |
  |                            |-------------------->|
  |                            |<--- user info ------|
  |                            |                     |
  |                            | 4. Check whitelist  |
  |                            | 5. Create JWT       |
  |                            |                     |
  | 6. {jwt, user}             |                     |
  |<---------------------------|                     |
  |                            |                     |
  | 7. Store JWT localStorage  |                     |
  |                            |                     |
  | 8. GET /api/* + Bearer JWT |                     |
  |--------------------------->|                     |
  |                            | 9. Verify JWT       |
  |                            |    (middleware)      |
```

## 3. Flujo de Scan Completo

```
Trigger                  scanner.py              Alpaca API           SQLite
  |                         |                       |                   |
  | scan_full_market()      |                       |                   |
  |------------------------>|                       |                   |
  |                         |                       |                   |
  | FASE 0: Universe        |                       |                   |
  |                         |--- list_assets() ---->|                   |
  |                         |<-- ~11,000 symbols ---|                   |
  |                         |--- cache assets ----->|                   |
  |                         |                       |                   |
  | FASE 1: Pre-filter      |                       |                   |
  |                         |--- get_bars(1D) ----->| (rate limited)    |
  |                         |<-- OHLCV data --------|                   |
  |                         |--- check price/vol/ATR                    |
  |                         |    ~2,500 pasan       |                   |
  |                         |                       |                   |
  | FASE 2: Volatility      |                       |                   |
  |                         |--- get_bars(1W) ----->|                   |
  |                         |<-- weekly bars -------|                   |
  |                         |--- VolatilityFilter   |                   |
  |                         |    ~1,500 pasan       |                   |
  |                         |                       |                   |
  | FASE 3: Structure + SLI |    [ThreadPoolExecutor, 10 workers]       |
  |                         |--- get_bars(1Min) --->|                   |
  |                         |--- get_bars(1D) ----->|                   |
  |                         |<-- data -------------|                   |
  |                         |--- RTH coverage check |                   |
  |                         |--- Market Structure   |                   |
  |                         |--- Build 233m bars    |                   |
  |                         |--- SLI evaluate(9 ind)|                   |
  |                         |                       |                   |
  |                    [if SLI >= 3]                 |                   |
  |                         |                       |                   |
  | FASE 4-5: MTF           |                       |                   |
  |                         |--- get_bars(1D) ----->|                   |
  |                         |--- get_bars(3D) ----->|  (build from 1D)  |
  |                         |--- MTF validate       |                   |
  |                         |                       |                   |
  | OUTPUT                  |                       |                   |
  |                         |--- store_scan_result ----------------->|  |
  |                         |--- write scan_status.json              |  |
  |                         |--- write last_funnel.json              |  |
  |                         |--- send_telegram()    |                   |
  |                         |                       |                   |
  |<-- results -------------|                       |                   |
```

## 4. Flujo SSE (Server-Sent Events)

```
Browser                   FastAPI                scanner.py
  |                          |                       |
  | EventSource              |                       |
  | /api/scan/progress?token=|                       |
  |------------------------->|                       |
  |                          | Validate JWT          |
  |                          |                       |
  |   [connection open]      |                       |
  |                          |                       |
  |                          |<-- read scan_status.json
  | data: {stage, current,   |                       |
  |        total, running}   |                       |
  |<-------------------------|                       |
  |                          |   [poll every 2s]     |
  |                          |                       |
  |                          |<-- scan_status updated|
  | data: {stage: "sli",     |                       |
  |        current: 450,     |                       |
  |        total: 1500}      |                       |
  |<-------------------------|                       |
  |                          |                       |
  |    ...updates...         |                       |
  |                          |                       |
  | data: {running: false,   |                       |
  |        stage: "done"}    |                       |
  |<-------------------------|                       |
  |                          |                       |
  | [close connection]       |                       |
```

## 5. Flujo de Cache

```
DataFetcher                 BarCache                 Alpaca API
  |                            |                        |
  | is_fresh(AAPL, 1D)?        |                        |
  |--------------------------->|                        |
  |<-- True (< 16h) ----------|                        |
  |                            |                        |
  | get_bars(AAPL, 1D)        |                        |
  |--------------------------->|                        |
  |<-- cached DataFrame -------|                        |
  |                            |                        |
  |                            |                        |
  | is_fresh(TSLA, 1W)?        |                        |
  |--------------------------->|                        |
  |<-- False (> 16h) ---------|                        |
  |                            |                        |
  | RateLimiter.acquire()      |                        |
  |                            |                        |
  | AlpacaClient.get_bars()    |                        |
  |--------------------------------------------->      |
  |<----- DataFrame -----------------------------------|
  |                            |                        |
  | store_bars(TSLA, 1W, df)   |                        |
  |--------------------------->|                        |
  |                            | INSERT OR REPLACE      |
```

### Cache TTL

| Dato | TTL | Razon |
|------|-----|-------|
| Bars OHLCV | 16 horas | Datos no cambian post-close |
| Assets list | 24 horas | Raramente cambian |
| Market Calendar | Permanente | Sync anual |
| Scan Results | Permanente | Historico acumulativo |

## 6. Flujo de Datos en el Frontend

```
App.tsx
  |
  |--- useAuth() -----> AuthContext (JWT + user)
  |
  |--- fetchData() ---> /api/summary      --> summary state
  |                  |-> /api/scan-date    --> scanDate state
  |                  |-> /api/config       --> mode state
  |                  |-> /api/funnel       --> funnel state
  |                  |-> /api/signals/buy  --> buys state
  |                  |-> /api/signals/watchlist --> watchlist state
  |                  |-> /api/stats        --> stats state
  |                  |-> /api/scan-types   --> scanTypes state
  |                  |-> /api/market-alerts --> marketAlerts state
  |
  |--- Components:
  |    |
  |    |-> Header (mode, scanDate, user, marketAlerts, scanTypes)
  |    |-> PipelineSignals (funnel, summary, scanStatus)
  |    |-> BuyTable (buys) --> MtfModal, ConfidenceTooltip
  |    |-> WatchlistTable (watchlist) --> MtfModal
  |    |-> CacheStats (stats)
  |    |-> AwsCostsModal (token)
  |
  |--- SSE: EventSource(/api/scan/progress) --> scanStatus state
```

---

**Anterior:** [Stack Tecnologico](01-Arquitectura-Stack-Tecnologico) | **Siguiente:** [Base de Datos](01-Arquitectura-Base-de-Datos) | **Indice:** [Home](Home)
