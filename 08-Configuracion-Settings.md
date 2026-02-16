# Settings (BFF_CONFIG)

| Campo | Valor |
|-------|-------|
| **Archivo** | `config/settings.py` |
| **Estructura** | Diccionario `BFF_CONFIG` |
| **Consumidores** | Scanner, SignalGenerator, SLIAnalyzer, MTFValidator |

## Arquitectura de configuracion

```
.env (secretos)
   │
   v
config/settings.py
   │
   ├── Variables individuales (ALPACA_API_KEY, JWT_SECRET, etc.)
   ├── SCREENER_CONFIG (dict)
   ├── SCAN_SCHEDULE (dict)
   ├── SCAN_TYPE_META (dict)
   └── BFF_CONFIG (dict principal)
        ├── volatility_filter
        ├── sli
        ├── mtf
        ├── scoring
        └── risk
```

## BFF_CONFIG detalle

### Fase 1: Filtro de Volatilidad

```python
'volatility_filter': {
    'timeframe': '1W',
    'lookback_candles': 2,
    'min_range_pct': 5.0,
    'max_range_pct': None,   # Sin tope
    'rule': 'BOTH'           # Ambas velas deben cumplir
}
```

| Parametro | Valor | Significado |
|-----------|-------|-------------|
| `timeframe` | `1W` | Velas semanales |
| `lookback_candles` | `2` | Ultimas 2 semanas |
| `min_range_pct` | `5.0` | Rango minimo 5% (high-low)/low |
| `rule` | `BOTH` | Las 2 velas deben tener >=5% rango |

### Fase 2: SLI (Strong Line Information)

```python
'sli': {
    'timeframe': '233m',
    'min_indicators': 3,       # Minimo para no hacer SKIP
    'tolerance_candles': 2,    # Ventana de deteccion
    ...
}
```

#### Parametros por indicador

| Indicador | Parametros clave |
|-----------|-----------------|
| **Christmas Cross** | `sma_fast_period: 2`, `sma_slow_period: 3`, `sma_slow_offset: -3` |
| **StochRSI** | `rsi_length: 13`, `stoch_length: 13`, `smooth_k: 5`, `smooth_d: 3`, oversold: 20 |
| **MACD** | `fast: 8`, `slow: 21`, `signal: 5`, method: EMA |
| **DMI** | `length: 5`, method: wilders, `trigger_level: 10` |
| **Bollinger** | `length: 20`, `std: 2.0` |
| **Divergence** | `lookback: 25`, `swing_size: 3` |
| **Tweezer** | `tolerance: 0.01` (1%), `min_body_pct: 0.25`, `lookback: 5` |

### Fase 3: MTF (Multi-Timeframe)

```python
'mtf': {
    'timeframes': ['1D', '3D'],
    'min_total_score': 3,      # Minimo para BUY
    'lookback_candles': 3
}
```

### Scoring

```python
'scoring': {
    'max_score': 27,           # 9 indicadores x 3 timeframes
    'confidence_high': 21,     # >= 21: ALTA
    'confidence_medium': 16,   # >= 16: MEDIA
    'confidence_low': 10       # >= 10: BAJA, < 10: MINIMA
}
```

### Risk Management

```python
'risk': {
    'max_position_size': 0.1,   # 10% (de env var)
    'max_daily_loss': 0.02,     # 2% (de env var)
    'max_positions': 5           # (de env var)
}
```

## SCREENER_CONFIG

```python
SCREENER_CONFIG = {
    'max_workers': 10,          # ThreadPoolExecutor threads
    'rate_limit_per_min': 180,  # Token bucket limit
    'min_price': 1.0,           # Filtro de precio minimo
    'max_price': 500.0,         # Filtro de precio maximo
    'min_avg_volume': 500000,   # Volumen promedio minimo
    'min_atr_pct': 0.03,        # ATR% minimo (3%)
}
```

Estos parametros se usan en el pre-filtro del scanner para reducir el universo de ~11K a ~2.5K assets.

## SCAN_SCHEDULE

```python
SCAN_SCHEDULE = {
    'sli_233m': {'hour': 13, 'minute': 25, 'timezone': 'America/New_York'},
    'full_close': {'hour': 16, 'minute': 5, 'timezone': 'America/New_York'},
}
```

| Scan | Hora ET | Razon |
|------|---------|-------|
| `sli_233m` | 13:25 | Vela 233m cierra a 13:22 ET (09:30→13:22) |
| `full_close` | 16:05 | 5 min despues del cierre del mercado |

## SCAN_TYPE_META

```python
SCAN_TYPE_META = {
    'sli_233m': {'label': 'SLI 233m', 'description': 'Vela 233m cerrada (09:30→13:22 ET)'},
    'full_close': {'label': 'Cierre', 'description': 'Cierre diario (16:00 ET)'},
    'manual': {'label': 'Manual', 'description': 'Scan manual completo'},
}
```

Usado en el frontend para mostrar tabs de tipo de scan y en el API `/api/scan-types`.

## US_MARKET_HOLIDAYS

```python
US_MARKET_HOLIDAYS = {
    '2026-01-01': "New Year's Day",
    '2026-01-19': 'MLK Day',
    # ... 11 fechas para 2026
}
```

Usado como fallback cuando no hay datos del calendario de Alpaca.

## Constantes hardcodeadas

Algunas configuraciones no estan en `BFF_CONFIG` pero son constantes en el codigo:

| Constante | Archivo | Valor | Descripcion |
|-----------|---------|-------|-------------|
| `JWT_ALGORITHM` | settings.py | `HS256` | Algoritmo JWT |
| `JWT_EXPIRE_HOURS` | settings.py | `24` | Expiracion del token |
| `ALERT_DAYS_AHEAD` | settings.py | `7` | Dias para alertas de calendario |
| `ALLOWED_EMAILS` | settings.py | 3 emails | Whitelist de acceso |

---

**Anterior:** [Variables de Entorno](08-Configuracion-Variables-de-Entorno) | **Siguiente:** [Seguridad](08-Configuracion-Seguridad) | **Indice:** [Home](Home)
