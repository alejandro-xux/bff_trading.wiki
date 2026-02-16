# Setup Local

| Campo | Valor |
|-------|-------|
| **Python** | 3.12+ |
| **Node** | 20+ |
| **Package manager** | pip + npm |

## Prerequisitos

| Herramienta | Version | Uso |
|-------------|---------|-----|
| Python | 3.12+ | Backend (FastAPI + scanner) |
| Node.js | 20+ | Frontend (React + Vite) |
| Git | 2.x | Versionamiento |
| Docker | 24+ | Build de produccion (opcional) |

## Instalacion

### 1. Clonar repositorio

```bash
git clone https://github.com/alejandro-xux/bff_trading.git
cd bff_trading
```

### 2. Backend (Python)

```bash
# Crear virtual environment
python -m venv venv
source venv/bin/activate   # macOS/Linux
# venv\Scripts\activate    # Windows

# Instalar dependencias
pip install -r requirements.txt
```

#### Dependencias principales

| Paquete | Version | Uso |
|---------|---------|-----|
| `alpaca-trade-api` | >=3.0.0 | API de Alpaca Markets |
| `pandas` | >=2.0.0 | Manipulacion de datos |
| `pandas-ta` | >=0.3.14b | Indicadores tecnicos |
| `numpy` | >=1.24.0 | Calculos numericos |
| `fastapi` | >=0.110.0 | Framework web |
| `uvicorn` | >=0.27.0 | ASGI server |
| `python-dotenv` | >=1.0.0 | Variables de entorno |
| `apscheduler` | >=3.10.0 | Scheduler de scans |
| `loguru` | >=0.7.0 | Logging |
| `google-auth` | >=2.0.0 | OAuth |
| `python-jose` | >=3.3.0 | JWT |
| `boto3` | >=1.34.0 | AWS Cost Explorer |
| `pytest` | >=7.0.0 | Testing |

### 3. Frontend (React)

```bash
cd frontend
npm install
cd ..
```

#### Dependencias principales

| Paquete | Version | Uso |
|---------|---------|-----|
| `react` | ^19.2.0 | UI framework |
| `react-dom` | ^19.2.0 | DOM rendering |
| `@react-oauth/google` | ^0.13.4 | Google OAuth |
| `@tanstack/react-table` | ^8.21.3 | Tablas con sorting |
| `recharts` | ^3.7.0 | Graficos |
| `tailwindcss` | ^4.1.18 | CSS framework |
| `vite` | ^7.2.4 | Build tool + dev server |
| `typescript` | ~5.9.3 | Type checking |

### 4. Configurar variables de entorno

```bash
# Copiar template
cp .env.example .env

# Editar con tus credenciales
# vim .env  (o tu editor preferido)
```

Variables minimas para desarrollo:

```bash
ALPACA_API_KEY=tu_api_key
ALPACA_SECRET_KEY=tu_secret_key
ALPACA_BASE_URL=https://paper-api.alpaca.markets
TRADING_MODE=paper
```

Para el frontend (Google OAuth):

```bash
# frontend/.env
VITE_GOOGLE_CLIENT_ID=tu_google_client_id
```

### 5. Verificar conexion

```bash
python scripts/verify_connection.py
```

Salida esperada:

```
BFF Trading System - Alpaca Connection Verification
Base URL: https://paper-api.alpaca.markets
Trading Mode: paper
API Key: PKXX...XX4J
Connection successful!
  Cash: $100,000.00
  Portfolio Value: $100,000.00
Market data test (AAPL): O=... H=... L=... C=...
All checks passed!
```

## Modo desarrollo

### Backend + Frontend simultaneos

Terminal 1 (Backend):

```bash
source venv/bin/activate
uvicorn api.server:app --reload --port 8000
```

Terminal 2 (Frontend):

```bash
cd frontend
npm run dev
# → http://localhost:5173
```

El frontend en dev (`localhost:5173`) hace requests al backend (`localhost:8000`). CORS esta configurado para permitir esto.

### Solo backend (sin frontend)

```bash
source venv/bin/activate
uvicorn api.server:app --reload --port 8000
# API disponible en http://localhost:8000/api/health
```

### Scan manual

```bash
# Scan completo (todas las fases)
python main.py --scan-type manual

# Con schedule recurrente (cada 60 min)
python main.py --schedule 60 --scan-type manual
```

### Docker local

```bash
# Build y ejecutar
docker-compose up --build

# Con Nginx (modo produccion)
docker-compose --profile production up --build
```

## Estructura del proyecto

```
bff_trading/
├── api/                    # FastAPI server
│   ├── server.py           # App, CORS, lifespan
│   ├── routes.py           # Endpoints
│   ├── auth.py             # Google OAuth + JWT
│   └── middleware.py        # Auth middleware
├── broker/                 # Alpaca client
│   ├── alpaca_client.py    # REST client con retry
│   ├── data_fetcher.py     # Cache + rate limiter
│   └── order_executor.py   # Ejecucion de ordenes
├── config/
│   └── settings.py         # Configuracion central
├── core/                   # Logica de negocio
│   ├── signal_generator.py # Orquestador 3-fases
│   ├── sli_analyzer.py     # 9 indicadores
│   ├── mtf_validator.py    # Multi-timeframe
│   └── volatility_filter.py# Filtro semanal
├── db/
│   └── bar_cache.py        # SQLite schema + cache
├── indicators/             # 9 indicadores individuales
├── frontend/               # React 19 + Vite 7
│   ├── src/
│   │   ├── components/     # UI components
│   │   ├── auth/           # AuthContext
│   │   └── api/            # API client
│   └── package.json
├── scripts/                # Utilidades CLI
├── tests/                  # Tests unitarios
├── deploy/                 # AWS/Nginx config
├── data/                   # SQLite DB + JSON (gitignored)
├── logs/                   # Log files (gitignored)
├── Dockerfile              # Multi-stage build
├── docker-compose.yml      # Docker config
├── requirements.txt        # Python deps
├── main.py                 # Entry point CLI
└── .env.example            # Template de env vars
```

---

**Siguiente:** [Testing](09-Desarrollo-Testing) | **Indice:** [Home](Home)
