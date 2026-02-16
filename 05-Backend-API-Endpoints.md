# API Endpoints

| Campo | Valor |
|-------|-------|
| **Framework** | FastAPI |
| **Archivos** | `api/server.py`, `api/routes.py`, `api/auth.py` |
| **Puerto** | 8000 |
| **Prefijo** | `/api` |
| **Auth** | JWT Bearer token (excepto endpoints publicos) |

## Arquitectura del servidor

```python
# api/server.py
app = FastAPI(title="BFF Trading API", lifespan=lifespan)

# Lifespan: sync calendar + start scheduler al arrancar
@asynccontextmanager
async def lifespan(app):
    sync_calendar()     # Sincroniza calendario NYSE/NASDAQ
    start_scheduler()   # Inicia cron jobs de scans
    yield
    stop_scheduler()    # Detiene scheduler al cerrar
```

### Routers

| Router | Prefijo | Auth | Archivo |
|--------|---------|------|---------|
| `auth_router` | `/api/auth` | No | `api/auth.py` |
| `public_router` | `/api` | No | `api/routes.py` |
| `router` | `/api` | Si (JWT) | `api/routes.py` |

## Endpoints publicos (sin auth)

### `GET /api/health`
Health check para load balancers y monitoreo.

```json
{"status": "healthy", "service": "bff-trading", "version": "1.0.2"}
```

### `POST /api/auth/google`
Login via Google OAuth. Ver [Autenticacion](05-Backend-Autenticacion).

### `GET /api/auth/me`
Retorna datos del usuario autenticado.

### `GET /api/scan/progress?token=<jwt>`
Stream SSE del progreso del scan. Ver [SSE Scan Progress](05-Backend-SSE-Scan-Progress).

**Nota:** Usa query param para el token porque `EventSource` no puede enviar headers.

## Endpoints protegidos (requieren JWT)

### Scan Results

| Endpoint | Metodo | Descripcion |
|----------|--------|-------------|
| `GET /api/summary` | GET | Conteo de senales (BUY, WATCHLIST, WAIT, SKIP) |
| `GET /api/scan-date` | GET | Fecha del ultimo scan |
| `GET /api/signals/{signal_type}` | GET | Resultados filtrados por senal |
| `GET /api/scan-types` | GET | Tipos de scan disponibles con metadata |
| `GET /api/stats` | GET | Estadisticas del cache (bars, symbols, DB size) |
| `GET /api/funnel` | GET | Datos del funnel del ultimo scan |

#### Query Parameters

`/api/summary` y `/api/signals/{type}` aceptan:
- `scan_type` (opcional): `manual`, `sli_233m`, `full_close`

#### Ejemplo: GET /api/signals/BUY

```json
[
  {
    "symbol": "AAPL",
    "signal": "BUY",
    "total_score": 18,
    "confidence": "MEDIA",
    "sli_score": 5,
    "mtf_score": 13,
    "XmasCross": true,
    "StochRSI": true,
    "MACD": true,
    "DMI_Cross": false,
    "DMI_Trig": true,
    "Bollinger_Bottom": false,
    "Div_SRSI": false,
    "Div_MACD": true,
    "Tweezer_Bottom": false,
    "price": 185.42,
    "struct_1w": "BULLISH",
    "struct_1d": "BULLISH",
    "mtf_score_1d": 7,
    "mtf_score_3d": 6
  }
]
```

### Scan Control

| Endpoint | Metodo | Descripcion |
|----------|--------|-------------|
| `POST /api/scan/run` | POST | Inicia scan en background |
| `GET /api/scan/status` | GET | Estado actual del scan (JSON) |

#### POST /api/scan/run

```json
// Request
{"scan_type": "manual"}

// Response
{"status": "started", "scan_type": "manual"}
```

El scan se ejecuta como **subprocess** en background via `BackgroundTasks`:

```python
def _run_scan(scan_type: str):
    cmd = [sys.executable, 'main.py', '--scan-type', scan_type]
    subprocess.run(cmd, cwd=str(PROJECT_ROOT))
```

### Schedule & Calendar

| Endpoint | Metodo | Descripcion |
|----------|--------|-------------|
| `GET /api/schedule` | GET | Proximos scans programados |
| `GET /api/market-alerts` | GET | Holidays y early closes proximos |
| `GET /api/config` | GET | Modo de trading (paper/live) |

### AWS Costs

| Endpoint | Metodo | Descripcion |
|----------|--------|-------------|
| `GET /api/aws/costs` | GET | Resumen de costos AWS del proyecto |
| `GET /api/aws/costs/by-project` | GET | Costos agrupados por tag Project |
| `POST /api/aws/costs/refresh` | POST | Limpia cache de costos (usar con cuidado) |

Ver [AWS Costs](05-Backend-AWS-Costs) para detalle.

## SPA Serving

El servidor sirve el frontend React como SPA:

```python
FRONTEND_DIR = Path(__file__).parent.parent / "frontend" / "dist"

# Archivos estaticos
app.mount("/assets", StaticFiles(directory=FRONTEND_DIR / "assets"))

# Catch-all: retorna index.html para rutas no-API (SPA routing)
@app.get("/{full_path:path}")
async def serve_spa(request, full_path):
    if full_path.startswith("api/"):
        return {"error": "Not found"}
    file_path = FRONTEND_DIR / full_path
    if file_path.exists() and file_path.is_file():
        return FileResponse(file_path)
    return FileResponse(FRONTEND_DIR / "index.html")
```

## CORS

```python
origins = [
    "http://localhost:5173",   # Vite dev server
    "http://localhost:8000",   # Production
]
```

En produccion, Nginx sirve como reverse proxy, asi que CORS no se aplica (mismo origen).

---

**Siguiente:** [SSE Scan Progress](05-Backend-SSE-Scan-Progress) | **Indice:** [Home](Home)
