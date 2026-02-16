# Arquitectura - Stack Tecnologico

## Backend (Python 3.12)

| Libreria | Version | Proposito |
|----------|---------|-----------|
| **FastAPI** | >= 0.110 | Framework web async, OpenAPI auto-docs |
| **Uvicorn** | >= 0.27 | ASGI server (usado via Gunicorn) |
| **Gunicorn** | (Dockerfile) | WSGI/ASGI production server, 2 workers |
| **alpaca-trade-api** | >= 3.0 | Broker API (bars, account, orders) |
| **pandas** | >= 2.0 | DataFrames para OHLCV data |
| **pandas-ta** | >= 0.3.14b | Indicadores tecnicos (SMA, RSI, MACD, BBands, ADX) |
| **numpy** | >= 1.24 | Calculo numerico |
| **APScheduler** | >= 3.10 | Cron scheduler para scans automaticos |
| **schedule** | >= 1.2 | Scheduler simple para CLI mode |
| **loguru** | >= 0.7 | Logging con colores y rotacion |
| **python-dotenv** | >= 1.0 | Carga de variables .env |
| **google-auth** | >= 2.0 | Validacion de tokens Google OAuth |
| **python-jose** | >= 3.3 | JWT creation y validacion (HS256) |
| **boto3** | >= 1.34 | AWS SDK (Cost Explorer) |
| **pytest** | >= 7.0 | Testing framework |
| **pytest-cov** | >= 4.0 | Coverage reporting |
| **sqlite3** | (stdlib) | Base de datos embebida |

## Frontend (Node 20)

| Libreria | Version | Proposito |
|----------|---------|-----------|
| **React** | 19.2 | UI framework |
| **React DOM** | 19.2 | React renderer |
| **TypeScript** | ~5.9 | Type safety |
| **Vite** | 7.2 | Build tool y dev server |
| **TailwindCSS** | 4.1 | Utility-first CSS |
| **@tailwindcss/vite** | 4.1 | Tailwind plugin para Vite |
| **@tanstack/react-table** | 8.21 | Tablas con sorting, filtering, pagination |
| **@react-oauth/google** | 0.13 | Google OAuth login button |
| **recharts** | 3.7 | Charts (instalado, uso limitado) |

## Infraestructura

| Servicio | Detalle |
|----------|---------|
| **AWS EC2** | t3.micro (1 vCPU, 1GB RAM) - Free Tier |
| **AWS EBS** | 20 GB gp3, encrypted |
| **Elastic IP** | IP estatica para dominio |
| **Docker** | Multi-stage build (Node 20 Alpine → Python 3.12 slim) |
| **Docker Compose** | Orchestracion single-service + nginx opcional |
| **Nginx** | Reverse proxy, SSE buffering off, security headers |
| **systemd** | Service manager (bff-trading.service) |
| **GitHub Actions** | CI/CD: push master → rsync → docker rebuild |
| **SQLite** | WAL mode, 30s timeout, auto-migration |

## Servicios Externos

| Servicio | Uso |
|----------|-----|
| **Alpaca Markets API** | Bars OHLCV, account info, assets list, calendar |
| **Google OAuth** | Autenticacion de usuarios |
| **Telegram Bot API** | Notificaciones de senales BUY |
| **AWS Cost Explorer** | Monitoreo de costos |
| **TradingView** | Links a charts desde dashboard |

## Puertos

| Puerto | Servicio | Entorno |
|--------|----------|---------|
| 8000 | FastAPI/Gunicorn | Container interno |
| 80 | Nginx HTTP | Produccion |
| 443 | Nginx HTTPS | Produccion (pendiente SSL) |
| 22 | SSH | Produccion |
| 5173 | Vite dev server | Desarrollo local |

## Versiones de Lenguaje

- **Python**: 3.12 (slim)
- **Node.js**: 20 (Alpine, solo build)
- **TypeScript**: ~5.9
- **ECMAScript**: ES2022 (target)

---

**Anterior:** [Overview](01-Arquitectura-Overview) | **Siguiente:** [Flujo de Datos](01-Arquitectura-Flujo-de-Datos) | **Indice:** [Home](Home)
