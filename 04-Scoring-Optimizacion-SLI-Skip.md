# Optimizacion: SLI Skip (Early Exit)

| Campo | Valor |
|-------|-------|
| **Archivo** | `scanner.py` (linea ~181) |
| **Tipo** | Optimizacion de rendimiento |
| **Impacto** | Reduce llamadas API ~70-80% |

## El problema

El pipeline completo requiere datos de **4 timeframes** por cada simbolo:

```
Timeframe    Uso              API calls
─────────────────────────────────────────
Weekly       Volatilidad      1
233m         SLI              1
1D           MTF              1
3D           MTF              1
─────────────────────────────────────────
Total por simbolo:            4 calls
```

Con ~1,500 simbolos que pasan volatilidad, eso seria **6,000 API calls** para el analisis completo.

## La solucion: Early Exit

Si el SLI score es menor a 3 (el minimo para generar BUY), **no hay razon para evaluar MTF**. El simbolo sera WAIT o WATCHLIST sin importar que digan los timeframes superiores.

```python
# scanner.py - _analyze_symbol()

# Fase 3: SLI rapido — si score < 3, no necesita 1D/3D
sli_result = bff.sli_analyzer.evaluate(df_233m)
if not sli_result['valid']:  # score < min_indicators (3)
    signal = 'WAIT' if sli_result['score'] == 0 else 'WATCHLIST'
    return {
        'symbol': symbol,
        'signal': signal,
        'phase_2': sli_result,
        'phase_3': None,        # ← MTF nunca se ejecuta
    }

# Solo si SLI >= 3, fetch 1D/3D y analisis completo
df_1d = fetcher.get_daily(symbol)
df_3d = fetcher.get_3d(symbol)
```

## Impacto en el flujo

```
                 ~1,500 simbolos (post-volatilidad)
                          │
                          v
                   ┌──────────────┐
                   │  SLI (233m)  │    Solo 1 API call adicional
                   │  Score 0-9   │
                   └──────┬───────┘
                          │
              ┌───────────┴───────────┐
              │                       │
         SLI < 3                 SLI >= 3
        (~85-90%)               (~10-15%)
              │                       │
              v                       v
     WAIT/WATCHLIST          ┌──────────────┐
     (sin mas API calls)     │  MTF (1D+3D) │   2 API calls mas
                             │  Score 0-18  │
                             └──────────────┘
```

## Ahorro estimado

| Metrica | Sin optimizacion | Con SLI Skip |
|---------|-----------------|--------------|
| Simbolos evaluados | 1,500 | 1,500 |
| API calls 1D | 1,500 | ~200 |
| API calls 3D | 1,500 | ~200 |
| **Total API calls** | **6,000** | **~2,300** |
| **Reduccion** | - | **~62%** |

En la practica, solo ~10-15% de los simbolos superan SLI >= 3, asi que el ahorro es significativo.

## Clasificacion del early exit

El early exit tambien asigna la senal correcta basada en el score SLI:

| SLI Score | Senal | Razon |
|-----------|-------|-------|
| 0 | WAIT | Sin indicadores activos, esperar |
| 1-2 | WATCHLIST | Algunos indicadores, monitorear |
| >= 3 | (continua a MTF) | Confluencia suficiente |

```python
if sli_result['score'] == 0:
    signal = 'WAIT'
    reason = 'SLI 0/9 - sin indicadores activos'
else:
    signal = 'WATCHLIST'
    reason = f"SLI {sli_result['score']}/9 (minimo 3)"
```

## Otras optimizaciones en el scanner

Ademas del SLI Skip, el scanner tiene otras optimizaciones:

### 1. Reutilizacion de datos 1D

El DataFrame diario se obtiene una vez para Market Structure y se reutiliza para MTF:

```python
# Se obtiene para structure detection
df_1d_struct = fetcher.get_daily(symbol)
struct_1d = detect_structure(df_1d_struct)

# Se reutiliza para MTF (sin segundo API call)
df_1d = df_1d_struct  # ya fetchado para structure
```

### 2. Ejecucion paralela

Todo el Stage 3 (analisis BFF) se ejecuta en paralelo con `ThreadPoolExecutor`:

```python
with ThreadPoolExecutor(max_workers=max_workers) as pool:
    futures = {pool.submit(_analyze_symbol, s): s for s in vol_passed}
```

El numero de workers se configura via `SCREENER_MAX_WORKERS` (default: 10, reducido en t3.micro).

### 3. Cache SQLite

`CachedDataFetcher` cachea datos en SQLite para evitar API calls repetidas durante el mismo scan y entre scans del mismo dia.

---

**Anterior:** [Position Sizing](04-Scoring-Position-Sizing) | **Indice:** [Home](Home)
