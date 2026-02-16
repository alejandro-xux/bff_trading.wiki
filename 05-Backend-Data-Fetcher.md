# Data Fetcher

| Campo | Valor |
|-------|-------|
| **Archivo** | `broker/data_fetcher.py` |
| **Clases** | `DataFetcher`, `CachedDataFetcher` |
| **Dependencias** | `AlpacaClient`, `BarCache`, `RateLimiter` |

## Proposito

Capa intermedia entre el pipeline de analisis y la API de Alpaca. Proporciona metodos especializados por timeframe y construye timeframes custom (233m, 3D) que Alpaca no soporta nativamente.

## Jerarquia de clases

```
DataFetcher (base)
  │
  └── CachedDataFetcher (hereda + agrega cache SQLite + rate limiting)
```

## DataFetcher (base)

Metodos directos a Alpaca sin cache:

| Metodo | Timeframe | Alpaca TF | Uso |
|--------|-----------|-----------|-----|
| `get_weekly()` | 1W | `1W` directo | Volatilidad |
| `get_233m()` | 233m | `1Min` → resample | SLI |
| `get_daily()` | 1D | `1D` directo | MTF, Structure |
| `get_3d()` | 3D | `1D` → resample | MTF |

### Construccion de 233m

```python
def get_233m(self, symbol, limit_1min=None, closed_only=False):
    df_1min = self.client.get_bars(symbol, timeframe='1Min', limit=limit_1min)
    return resample_to_custom(df_1min, minutes=233, closed_only=closed_only)
```

Descarga velas de 1 minuto y las agrupa en ventanas de 233 minutos usando `timeframe_utils.resample_to_custom()`.

### Construccion de 3D

```python
def get_3d(self, symbol, limit_daily=150):
    df_daily = self.client.get_bars(symbol, timeframe='1D', limit=limit_daily)
    return resample_to_3d(df_daily)
```

Agrupa velas diarias en ventanas de 3 dias.

### Metodos compuestos

```python
def get_all_timeframes(self, symbol, closed_only_233m=False):
    """Retorna los 4 DataFrames del analisis BFF."""
    return {
        'weekly': self.get_weekly(symbol),
        '233m': self.get_233m(symbol, closed_only=closed_only_233m),
        'daily': self.get_daily(symbol),
        '3d': self.get_3d(symbol)
    }

def get_all_timeframes_at_date(self, symbol, end_date):
    """Version para backtesting cortada a una fecha especifica."""
```

## CachedDataFetcher

Extiende `DataFetcher` con cache SQLite y rate limiting:

```python
class CachedDataFetcher(DataFetcher):
    def __init__(self, client, cache, rate_limiter):
        super().__init__(client)
        self.cache = cache           # BarCache (SQLite)
        self.rate_limiter = rate_limiter  # RateLimiter (token-bucket)
```

### Logica de cache

```python
def _get_cached_or_fetch(self, symbol, timeframe, limit):
    # 1. Cache fresco? (< 16 horas)
    if self.cache.is_fresh(symbol, timeframe):
        df = self.cache.get_bars(symbol, timeframe)
        if not df.empty:
            return df

    # 2. No fresco → rate limit + API call
    self.rate_limiter.acquire()
    df = self.client.get_bars(symbol, timeframe=timeframe, limit=limit)

    # 3. Guardar en cache
    self.cache.store_bars(symbol, timeframe, df)
    return df
```

### Freshness: 16 horas

El cache se considera "fresco" por 16 horas. Esto cubre:
- Un scan SLI a las 13:25 ET y un full_close a las 16:05 ET usan los mismos datos weekly/daily
- Al dia siguiente, el cache se refresca automaticamente

### Metodos override

| Metodo | Comportamiento extra vs base |
|--------|------------------------------|
| `get_weekly()` | Cache + rate limit |
| `get_daily()` | Cache + rate limit |
| `get_233m()` | Cache 1Min + rate limit, luego resample |
| `get_3d()` | Cache 1D + rate limit, luego resample |
| `get_daily_cached()` | Versión con limit=20 para pre-filter |

### Nota sobre 233m y 3D

Estos timeframes **no se cachean directamente**. Se cachean los datos base (1Min, 1D) y se reconstruyen on-the-fly:

```
1Min (cache) → resample_to_custom(233) → df_233m
1D   (cache) → resample_to_3d()        → df_3d
```

## Uso en el pipeline

```python
# scanner.py
client = AlpacaClient()
cache = BarCache()
rate_limiter = RateLimiter(SCREENER_CONFIG['rate_limit_per_min'])
fetcher = CachedDataFetcher(client, cache, rate_limiter)

# Cada thread del pool usa el mismo fetcher
df_weekly = fetcher.get_weekly(symbol)
df_233m = fetcher.get_233m(symbol, closed_only=(scan_type == 'sli_233m'))
```

---

**Anterior:** [Broker Alpaca](05-Backend-Broker-Alpaca) | **Siguiente:** [Scheduler](05-Backend-Scheduler) | **Indice:** [Home](Home)
