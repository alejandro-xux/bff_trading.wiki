# Variables de Entorno

| Campo | Valor |
|-------|-------|
| **Archivo template** | `.env.example` |
| **Archivo real** | `.env` (excluido de git) |
| **Carga** | `python-dotenv` en `config/settings.py` |

## Todas las variables

### Alpaca API

| Variable | Default | Descripcion |
|----------|---------|-------------|
| `ALPACA_API_KEY` | `''` | API key de Alpaca Markets |
| `ALPACA_SECRET_KEY` | `''` | Secret key de Alpaca Markets |
| `ALPACA_BASE_URL` | `https://paper-api.alpaca.markets` | Base URL (paper o live) |
| `TRADING_MODE` | `paper` | Modo de trading: `paper` o `live` |

### Risk Management

| Variable | Default | Descripcion |
|----------|---------|-------------|
| `MAX_POSITION_SIZE` | `0.1` | Tamano maximo por posicion (10% del portfolio) |
| `MAX_DAILY_LOSS` | `0.02` | Perdida maxima diaria (2%) |
| `MAX_POSITIONS` | `5` | Numero maximo de posiciones simultaneas |

### Autenticacion

| Variable | Default | Descripcion |
|----------|---------|-------------|
| `GOOGLE_CLIENT_ID` | `''` | Client ID de Google OAuth |
| `JWT_SECRET` | `'bff-trading-secret-change-me'` | Secreto para firmar JWT |

> **Importante:** Cambiar `JWT_SECRET` en produccion. El default es solo para desarrollo.

### Screener

| Variable | Default | Descripcion |
|----------|---------|-------------|
| `SCREENER_MAX_WORKERS` | `10` | Workers del ThreadPoolExecutor |
| `SCREENER_RATE_LIMIT` | `180` | API calls por minuto (token bucket) |
| `SCREENER_MIN_PRICE` | `1.0` | Precio minimo para filtrar assets |
| `SCREENER_MAX_PRICE` | `500.0` | Precio maximo para filtrar assets |
| `SCREENER_MIN_AVG_VOLUME` | `500000` | Volumen promedio minimo |
| `SCREENER_MIN_ATR_PCT` | `0.03` | ATR% minimo (3% volatilidad) |

### Notificaciones

| Variable | Default | Descripcion |
|----------|---------|-------------|
| `TELEGRAM_BOT_TOKEN` | `''` | Token del bot de Telegram |
| `TELEGRAM_CHAT_ID` | `''` | ID del chat para notificaciones |

### Logging

| Variable | Default | Descripcion |
|----------|---------|-------------|
| `LOG_LEVEL` | `INFO` | Nivel de logging (DEBUG, INFO, WARNING, ERROR) |
| `LOG_FILE` | `logs/bff_trading.log` | Path del archivo de log |

### Frontend

| Variable | Archivo | Descripcion |
|----------|---------|-------------|
| `VITE_GOOGLE_CLIENT_ID` | `frontend/.env` | Google Client ID para el frontend |

## Carga de variables

```python
# config/settings.py
from dotenv import load_dotenv
load_dotenv()  # Carga .env del directorio raiz

ALPACA_API_KEY = os.getenv('ALPACA_API_KEY', '')
SCREENER_CONFIG = {
    'max_workers': int(os.getenv('SCREENER_MAX_WORKERS', '10')),
    # ... cada variable tiene un default seguro
}
```

Todas las variables tienen valores por defecto, asi que la app puede arrancar sin `.env` (aunque no sera funcional sin las credenciales de Alpaca).

## Configuracion para t3.micro

Para instancias con 1GB RAM, reducir workers:

```bash
# .env en produccion
SCREENER_MAX_WORKERS=3    # Default: 10, reducir para 1GB RAM
```

## .env.example completo

```bash
# Alpaca API
ALPACA_API_KEY=your_api_key
ALPACA_SECRET_KEY=your_secret_key
ALPACA_BASE_URL=https://paper-api.alpaca.markets
# ALPACA_BASE_URL=https://api.alpaca.markets      # Live trading

# Trading Mode
TRADING_MODE=paper  # paper | live

# Risk Management
MAX_POSITION_SIZE=0.1      # 10% del portfolio por posicion
MAX_DAILY_LOSS=0.02        # 2% perdida maxima diaria
MAX_POSITIONS=5            # Maximo de posiciones simultaneas

# Logging
LOG_LEVEL=INFO
LOG_FILE=logs/bff_trading.log

# Screener Settings
SCREENER_MAX_WORKERS=10    # Reduce to 3 for t3.micro (1GB RAM)
SCREENER_RATE_LIMIT=180    # API calls per minute
```

## Proteccion en Git

```gitignore
# .gitignore
.env
```

El `.env` real nunca se commitea. Solo `.env.example` esta versionado como referencia.

## Proteccion en CI/CD

```yaml
# deploy.yml (rsync)
--exclude '.env'    # No sobreescribir credenciales en produccion
```

---

**Siguiente:** [Settings](08-Configuracion-Settings) | **Indice:** [Home](Home)
