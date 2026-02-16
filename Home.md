# BFF Trading System - Wiki

Sistema automatizado de screening y generacion de senales para acciones estadounidenses usando la API de Alpaca Markets.

**Dominio:** [oceantides.ai](https://oceantides.ai)
**Modo actual:** Paper Trading
**Universo:** ~11,000 acciones US (NYSE, NASDAQ, ARCA, BATS)

---

## Indice General

### [01 - Arquitectura](01-Arquitectura-Overview)
| Pagina | Descripcion |
|--------|-------------|
| [Overview](01-Arquitectura-Overview) | Diagrama general del sistema |
| [Stack Tecnologico](01-Arquitectura-Stack-Tecnologico) | Python/FastAPI + React/Vite + SQLite |
| [Flujo de Datos](01-Arquitectura-Flujo-de-Datos) | Request lifecycle completo |
| [Base de Datos](01-Arquitectura-Base-de-Datos) | Schema SQLite, tablas, WAL mode |

### [02 - Pipeline de Senales](02-Pipeline-Overview)
| Pagina | Descripcion |
|--------|-------------|
| [Pipeline Overview](02-Pipeline-Overview) | Las 6 fases del scan completo |
| [Fase 0: Universe](02-Pipeline-Fase-0-Universe) | Screener ~11,000 simbolos |
| [Fase 1: Volatility](02-Pipeline-Fase-1-Volatility) | Filtro semanal >5% range |
| [Fase 2: Market Structure](02-Pipeline-Fase-2-Market-Structure) | Zig-Zag ICT/SMC (BULL/BEAR/RANGE) |
| [Fase 3: SLI 233m](02-Pipeline-Fase-3-SLI-233m) | 9 indicadores en timeframe custom |
| [Fase 4-5: MTF](02-Pipeline-Fase-4-5-MTF) | Validacion Multi-Timeframe (1D + 3D) |
| [RTH Coverage Filter](02-Pipeline-RTH-Coverage-Filter) | Filtro 85% y construccion 233m |

### [03 - Indicadores](03-Indicadores-Overview)
| Pagina | Descripcion |
|--------|-------------|
| [Overview](03-Indicadores-Overview) | Tabla resumen 9 indicadores + categorias |
| [Christmas Cross](03-Indicadores-Christmas-Cross) | SMA(2) cruza SMA(3)[-3] |
| [Stoch RSI](03-Indicadores-Stoch-RSI) | Oversold cross (%K > %D) |
| [MACD](03-Indicadores-MACD) | Bullish cross (8/21/5) |
| [DMI](03-Indicadores-DMI) | DMI Cross + DMI Trigger |
| [Bollinger Bottom](03-Indicadores-Bollinger-Bottom) | Body toca banda inferior |
| [Divergence StochRSI](03-Indicadores-Divergence-StochRSI) | Price LL + StochRSI HL |
| [Divergence MACD](03-Indicadores-Divergence-MACD) | Price LL + MACD Hist HL |
| [Tweezer Bottom](03-Indicadores-Tweezer-Bottom) | 2 velas lows iguales |
| [Swing Low](03-Indicadores-Swing-Low) | Utilidad deteccion de pivots |
| [Evolucion](03-Indicadores-Evolucion) | Historial 5 → 6 → 9 indicadores |

### [04 - Scoring y Confianza](04-Scoring-Sistema-de-Scoring)
| Pagina | Descripcion |
|--------|-------------|
| [Sistema de Scoring](04-Scoring-Sistema-de-Scoring) | SLI(0-9) + MTF(0-18) = 0-27 |
| [Niveles de Confianza](04-Scoring-Niveles-de-Confianza) | ALTA/MEDIA/BAJA/MINIMA |
| [Position Sizing](04-Scoring-Position-Sizing) | Risk management y % posicion |
| [Optimizacion SLI Skip](04-Scoring-Optimizacion-SLI-Skip) | SLI<3 ahorra 60% API calls |

### [05 - Backend](05-Backend-API-Endpoints)
| Pagina | Descripcion |
|--------|-------------|
| [API Endpoints](05-Backend-API-Endpoints) | 14+ endpoints REST documentados |
| [SSE Scan Progress](05-Backend-SSE-Scan-Progress) | Server-Sent Events protocol |
| [Autenticacion](05-Backend-Autenticacion) | Google OAuth + JWT completo |
| [Broker Alpaca](05-Backend-Broker-Alpaca) | Client, rate limiter, retry |
| [Data Fetcher](05-Backend-Data-Fetcher) | Cache layer, 233m/3D construction |
| [Scheduler](05-Backend-Scheduler) | APScheduler: 1:25PM y 4:05PM ET |
| [Market Calendar](05-Backend-Market-Calendar) | NYSE sync, holidays, early closes |
| [Notificaciones](05-Backend-Notificaciones) | Telegram Bot API |
| [Order Executor](05-Backend-Order-Executor) | Modulo futuro de ejecucion |

### [06 - Frontend](06-Frontend-Dashboard)
| Pagina | Descripcion |
|--------|-------------|
| [Dashboard](06-Frontend-Dashboard) | Layout general y componentes |
| [Tablas de Senales](06-Frontend-Tablas-de-Senales) | BuyTable + WatchlistTable |
| [Scan Progress SSE](06-Frontend-Scan-Progress-SSE) | Real-time progress |
| [Header y Market Status](06-Frontend-Header-y-Market-Status) | Countdown, tabs, alerts |
| [Modales](06-Frontend-Modales) | MTF, Confidence, AWS Costs |
| [Login Page](06-Frontend-Login-Page) | Google OAuth UI |
| [Componentes Legacy](06-Frontend-Componentes-Legacy) | Deprecados y por que |

### [07 - Deployment](07-Deployment-Docker)
| Pagina | Descripcion |
|--------|-------------|
| [Docker](07-Deployment-Docker) | Multi-stage build + compose |
| [AWS EC2](07-Deployment-AWS-EC2) | t3.micro, CloudFormation, systemd |
| [Nginx](07-Deployment-Nginx) | Reverse proxy, SSE config |
| [CI/CD](07-Deployment-CI-CD) | GitHub Actions → rsync → Docker |
| [AWS Costs](07-Deployment-AWS-Costs) | Cost Explorer, Free Tier |
| [SSL/TLS](07-Deployment-SSL-TLS) | Let's Encrypt (pendiente) |
| [Backup y Recovery](07-Deployment-Backup-y-Recovery) | SQLite backup, DR plan |

### [08 - Configuracion](08-Configuracion-Variables-de-Entorno)
| Pagina | Descripcion |
|--------|-------------|
| [Variables de Entorno](08-Configuracion-Variables-de-Entorno) | Todas las env vars y .env.example |
| [Settings](08-Configuracion-Settings) | BFF_CONFIG, SCREENER_CONFIG, schedules |
| [Seguridad](08-Configuracion-Seguridad) | OAuth, JWT, CORS, headers, secretos |

### [09 - Desarrollo](09-Desarrollo-Setup-Local)
| Pagina | Descripcion |
|--------|-------------|
| [Setup Local](09-Desarrollo-Setup-Local) | Python venv + npm dev, estructura del proyecto |
| [Testing](09-Desarrollo-Testing) | pytest, markers, datos sinteticos |
| [Scripts Utilidad](09-Desarrollo-Scripts-Utilidad) | backtest, symbol_analysis, verify_connection |
| [Troubleshooting](09-Desarrollo-Troubleshooting) | Errores comunes + soluciones |

### [10 - Changelog](10-Changelog)
| Pagina | Descripcion |
|--------|-------------|
| [Changelog](10-Changelog) | Historial de cambios |
| [Roadmap](10-Roadmap) | Features planeados |

---

## Quick Reference

| Concepto | Valor |
|----------|-------|
| Indicadores | 9 (por timeframe) |
| Timeframes | 233m, 1D, 3D |
| Score maximo | 27 (9 + 9 + 9) |
| Confianza ALTA | >= 21/27 (78%) |
| Scan SLI | 1:25 PM ET (Lun-Vie) |
| Scan Full Close | 4:05 PM ET (Lun-Vie) |
| Rate Limit | 180 calls/min (Alpaca) |
| Pre-filter | Price $1-$500, Vol >500K, ATR >3% |
| Volatility | 2 semanas >5% range |
| RTH Coverage | >= 85% de bars 1min |

---

> **Nota:** Esta wiki documenta la version con 9 indicadores y scoring 0-27. Versiones anteriores usaban 5 indicadores (0-15) y 6 indicadores (0-18).
