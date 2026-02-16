# Broker: Alpaca Client

| Campo | Valor |
|-------|-------|
| **Archivo** | `broker/alpaca_client.py` |
| **Libreria** | `alpaca-trade-api` |
| **API** | Alpaca Markets v2 |
| **Modo** | Paper trading (default) |

## Proposito

Wrapper alrededor de `alpaca-trade-api` que agrega:
- Timeout configurable (30s)
- Retry con backoff exponencial
- Conversion a DataFrame con OHLCV estandar
- Calculo inteligente de rango de fechas

## Inicializacion

```python
class AlpacaClient:
    def __init__(self):
        self.api = tradeapi.REST(
            key_id=ALPACA_API_KEY,
            secret_key=ALPACA_SECRET_KEY,
            base_url=ALPACA_BASE_URL
        )

        # Retry: 3 intentos para errores 429, 500, 502, 503, 504
        retry_strategy = Retry(
            total=3,
            status_forcelist=[429, 500, 502, 503, 504],
            backoff_factor=1
        )
        adapter = HTTPAdapter(max_retries=retry_strategy)
        self.api._session.mount("https://", adapter)

        # Timeout de 30s en todas las requests
        original_request = self.api._session.request
        def request_with_timeout(*args, **kwargs):
            kwargs.setdefault('timeout', HTTP_TIMEOUT)
            return original_request(*args, **kwargs)
        self.api._session.request = request_with_timeout
```

## Metodo principal: get_bars()

```python
def get_bars(self, symbol, timeframe='1D', limit=100, end=None):
```

### Calculo del rango de fechas

En lugar de pasar `limit` directamente a la API de Alpaca (que cuenta desde `start` hacia adelante, perdiendo barras recientes), el sistema:

1. Calcula cuantos **dias calendario** necesita basado en el timeframe
2. Fetcha **todas** las barras desde `start` hasta ahora
3. Aplica `tail(limit)` para obtener las mas recientes

```python
_DAYS_PER_BAR = {
    '1Min': 1/390,   # ~390 min por dia de trading
    '1H': 1/6.5,     # ~6.5 horas por dia de trading
    '1D': 1.5,       # ~1.5 dias calendario por dia de trading
    '1W': 7,
}

days_back = int(bars_estimate * _DAYS_PER_BAR[timeframe] * 1.5) + 10
```

### Timeframes soportados

| Key | Alpaca TimeFrame | Uso |
|-----|-----------------|-----|
| `1Min` | Minute | Base para construir 233m |
| `1H` | Hour | (no usado actualmente) |
| `1D` | Day | MTF diario, market structure |
| `1W` | Week(1) | Filtro de volatilidad |

### Output

DataFrame con indice `timestamp` (UTC) y columnas:

```
timestamp (index) | open | high | low | close | volume
```

### Manejo de errores

Timeout o error de API retorna DataFrame vacio (nunca lanza excepcion):

```python
except Exception:
    return pd.DataFrame(columns=['open', 'high', 'low', 'close', 'volume'])
```

## Otros metodos

### get_account()

```python
def get_account(self):
    return self.api.get_account()
```

Retorna informacion de la cuenta (equity, buying power, etc.). Usado internamente.

### list_assets() (via UniverseProvider)

```python
# screener/universe.py usa:
client.api.list_assets(status='active')
```

## Configuracion

| Variable | Default | Descripcion |
|----------|---------|-------------|
| `ALPACA_API_KEY` | (vacio) | API key de Alpaca |
| `ALPACA_SECRET_KEY` | (vacio) | Secret key de Alpaca |
| `ALPACA_BASE_URL` | `https://paper-api.alpaca.markets` | Paper o Live |
| `TRADING_MODE` | `paper` | Indicador para el frontend |

### Paper vs Live

```
Paper: https://paper-api.alpaca.markets  (default, dinero ficticio)
Live:  https://api.alpaca.markets        (dinero real)
```

## Rate Limiting

Alpaca permite ~200 requests/minuto. El sistema usa un [Rate Limiter](05-Backend-Rate-Limiter) token-bucket para mantenerse dentro del limite.

---

**Anterior:** [Autenticacion](05-Backend-Autenticacion) | **Siguiente:** [Data Fetcher](05-Backend-Data-Fetcher) | **Indice:** [Home](Home)
