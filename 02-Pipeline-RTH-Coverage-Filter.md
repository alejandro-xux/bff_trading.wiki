# Pipeline - RTH Coverage Filter

## Proposito

Filtra acciones con datos de 1 minuto insuficientes. Stocks iliquidos o con horarios irregulares producen velas 233m incompletas y indicadores poco confiables.

## Que es RTH?

**RTH = Regular Trading Hours**

```
NYSE/NASDAQ RTH:  09:30 - 16:00 ET
En UTC:           14:30 - 21:00 UTC
Duracion:         390 minutos por dia
```

## El problema

Alpaca proporciona barras de 1 minuto para construir las velas de 233m. Pero algunos stocks tienen **gaps** en los datos:

```
Stock liquido (AAPL):    390 bars/dia → Velas 233m precisas
Stock iliquido (XYZ):    120 bars/dia → Velas 233m con huecos → Indicadores erroneos
```

Si un stock solo tiene 120 de 390 barras esperadas, la vela 233m se construye con datos incompletos y los indicadores (MACD, RSI, etc.) calculan valores diferentes a TradingView.

## Calculo de cobertura

```python
def rth_coverage(df_1min, days=5):
    rth = _filter_rth(df_1min)                    # Solo bars 14:30-21:00 UTC
    dates = sorted(rth['trade_date'].unique())[-5]  # Ultimos 5 dias
    total_bars = sum(bars por dia)
    return total_bars / (5 * 390)                  # Porcentaje de cobertura
```

### Ejemplo

```
Dia 1: 385 bars (99%)
Dia 2: 390 bars (100%)
Dia 3: 350 bars (90%)
Dia 4: 388 bars (99%)
Dia 5: 370 bars (95%)

Coverage = (385+390+350+388+370) / (5*390) = 1883/1950 = 96.6%  ✓
```

## Threshold

```
Coverage >= 85%  →  PASA (indicadores confiables)
Coverage < 85%   →  SKIP (datos insuficientes)
```

El 85% equivale a ~332 barras por dia promedio.

## Filtrado RTH

Antes de contar barras, se filtran las barras pre-market y after-hours:

```python
def _filter_rth(df_1min):
    minutes = df_1min.index.hour * 60 + df_1min.index.minute
    mask = (minutes >= 870) & (minutes < 1260)  # 14:30-21:00 UTC
    return df_1min[mask]
```

## Construccion de velas 233m

Las velas 233m se construyen usando **ventanas de tiempo fijas** (no conteo de barras) para coincidir con TradingView:

```python
def resample_to_custom(df_1min, minutes=233, closed_only=False):
```

### Ventanas de tiempo

```
Sesion RTH = 390 minutos

Vela 1: offset 0   → 0+233   = minutos 0-232   = 09:30-13:22 ET (233 min)
Vela 2: offset 233 → 233+233 = minutos 233-389  = 13:23-16:00 ET (157 min*)
```

*La Vela 2 solo dura 157 minutos (no llega a 233).

### Algoritmo

Para cada dia de trading:
1. Agrupar barras 1min por `trade_date`
2. Para cada ventana de N minutos desde el inicio de sesion:
   - Calcular `window_start` y `window_end`
   - Filtrar barras dentro de la ventana
   - Agregar: `open=first, high=max, low=min, close=last, volume=sum`
3. Si `closed_only=True`, descartar la ultima vela si dura menos del 90% de N minutos

### closed_only

```python
if closed_only and day_candles:
    last = day_candles[-1]
    if last['_window_minutes'] < minutes * 0.9:  # < 210 min
        day_candles.pop()  # Descartar vela parcial
```

Usado por el scan `sli_233m` (1:25 PM ET) que solo quiere la Vela 1 completa (233 min).

## Construccion de velas 3D

```python
def resample_to_3d(df_daily):
    return df_daily.resample('3D').agg({
        'open': 'first',
        'high': 'max',
        'low': 'min',
        'close': 'last',
        'volume': 'sum'
    }).dropna()
```

Agrupa cada 3 dias calendario. pandas se encarga de los weekends.

## Donde se aplica en el scanner

```python
def _analyze_symbol(symbol):
    # Obtener barras 1min (ya cacheadas)
    df_1min = fetcher._get_cached_or_fetch(symbol, '1Min', None)

    # RTH coverage check
    coverage = rth_coverage(df_1min, days=5)
    if coverage < 0.85:
        return {'signal': 'SKIP', 'reason': f'Low RTH coverage ({coverage:.0%})'}

    # Si pasa, construir 233m
    df_233m = fetcher.get_233m(symbol, closed_only=(scan_type == 'sli_233m'))
```

## Archivos

- `utils/timeframe_utils.py`:
  - `rth_coverage()` → Calcula cobertura RTH
  - `_filter_rth()` → Filtra a horario regular
  - `resample_to_custom()` → Construye velas 233m
  - `resample_to_3d()` → Construye velas 3D
- `scanner.py` linea 168 → Donde se aplica el filtro

---

**Anterior:** [Fase 4-5: MTF](02-Pipeline-Fase-4-5-MTF) | **Indice:** [Home](Home)
