# Pipeline - Fase 1: Pre-Filtro + Volatilidad

Esta fase combina dos filtros secuenciales: el **Pre-Filtro** rapido (precio, volumen, ATR) y el **Filtro de Volatilidad Semanal** (rango >5%).

---

## Pre-Filtro (Stage 1 en scanner.py)

Filtra los ~11,000 simbolos usando solo barras diarias (1D). Es rapido porque usa datos cacheados.

### Criterios

| Criterio | Valor | Config Key | Razon |
|----------|-------|------------|-------|
| **Precio** | $1.00 - $500.00 | `min_price`, `max_price` | Evita penny stocks y acciones caras |
| **Volumen** | > 500,000 avg 20d | `min_avg_volume` | Asegura liquidez para entrar/salir |
| **ATR** | > 3% del precio | `min_atr_pct` | Movimiento diario suficiente para profit |

### Logica

```python
df = fetcher.get_daily_cached(symbol, limit=100)

# Precio
last_close = df['close'].iloc[-1]
if not (1.0 <= last_close <= 500.0): continue

# Volumen promedio
avg_vol = df['volume'].mean()
if avg_vol < 500_000: continue

# ATR porcentual
atr = pandas_ta.atr(df['high'], df['low'], df['close'], length=14)
atr_pct = atr.iloc[-1] / last_close
if atr_pct < 0.03: continue
```

### Resultado

- **Input**: ~11,000 simbolos
- **Output**: ~2,500 candidatos (descarta ~77%)
- **Duracion**: ~15 minutos

---

## Filtro de Volatilidad Semanal (Stage 2 en scanner.py)

Verifica que las ultimas 2 velas semanales cerradas tengan un rango suficiente.

### Por que este filtro?

Stocks en consolidacion (rango estrecho) no generan senales confiables con indicadores de momentum. El filtro de volatilidad asegura que el stock se esta **moviendo activamente**.

### Criterios

| Parametro | Valor | Config Key |
|-----------|-------|------------|
| Timeframe | 1W (semanal) | `volatility_filter.timeframe` |
| Velas a evaluar | 2 (ultimas cerradas) | `volatility_filter.lookback_candles` |
| Rango minimo | 5.0% | `volatility_filter.min_range_pct` |
| Regla | BOTH (ambas deben cumplir) | `volatility_filter.rule` |

### Formula del rango

```
rango_pct = ((high - low) / low) * 100
```

### Logica de velas cerradas

La ultima vela del DataFrame puede estar en formacion (semana actual). Se detecta y descarta:

```python
days_since = (now - last_ts).days
if days_since < 7:
    df_weekly = df_weekly.iloc[:-1]  # Descartar vela en formacion

tail = df_weekly.tail(2)  # Ultimas 2 cerradas
```

### Ejemplo

```
Semana 1: High=$50, Low=$45 → rango = (50-45)/45 * 100 = 11.1% ✓
Semana 2: High=$48, Low=$46 → rango = (48-46)/46 * 100 =  4.3% ✗
Resultado: FAIL (ambas deben ser >= 5%)
```

### Resultado

- **Input**: ~2,500 candidatos
- **Output**: ~1,500 pasan (descarta ~40%)
- **Procesamiento**: Paralelo con ThreadPoolExecutor

### Archivo

`core/volatility_filter.py` → `VolatilityFilter.check()`

**Return:**
```python
{
    'passed': True/False,
    'candle_1_range': 11.1,  # %
    'candle_2_range': 7.2    # %
}
```

---

**Anterior:** [Fase 0: Universe](02-Pipeline-Fase-0-Universe) | **Siguiente:** [Fase 2: Market Structure](02-Pipeline-Fase-2-Market-Structure) | **Indice:** [Home](Home)
