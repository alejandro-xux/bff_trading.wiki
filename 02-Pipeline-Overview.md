# Pipeline de Senales - Overview

El sistema BFF analiza ~11,000 acciones US a traves de un pipeline de 6 fases que va descartando candidatos progresivamente hasta generar senales de compra.

## Diagrama del Pipeline

```
  FASE 0: UNIVERSO                ~11,000 simbolos
  Alpaca list_assets()            (NYSE, NASDAQ, ARCA, BATS)
           |
           v
  FASE 1: PRE-FILTRO              ~2,500 candidatos
  Precio $1-$500                  (descarta ~77%)
  Volumen > 500K
  ATR(14) > 3%
           |
           v
  FASE 2: VOLATILIDAD             ~1,500 pasan
  2 semanas cerradas              (descarta ~40%)
  ambas con rango > 5%
           |
           v
  FASE 3: ESTRUCTURA + SLI        Clasificacion
  Market Structure (Zig-Zag)
  RTH Coverage >= 85%
  SLI 233m (9 indicadores)
           |
     +-----+-----+-----+
     |     |     |     |
   SLI=0  1-2  >=3   <85%
   WAIT  WATCH  |    SKIP
                |
                v
  FASE 4-5: MTF                   Validacion final
  Mismos 9 indicadores
  en 1D + 3D
  MTF total >= 3
           |
     +-----+-----+
     |           |
   MTF<3      MTF>=3
   WAIT       BUY!
              Score: SLI + MTF (0-27)
              Confianza: ALTA/MEDIA/BAJA/MINIMA
```

## Funnel Tipico (scan real)

| Fase | Cantidad | % del total | Duracion |
|------|----------|------------|----------|
| Universe | 11,954 | 100% | ~5 seg |
| Pre-filter | 2,166 | 18% | ~15 min |
| Volatility | 2,061 | 17% | ~10 min |
| Analysis (BUY) | 4 | 0.03% | ~60 min |
| Analysis (WATCHLIST) | 102 | 0.85% | - |
| Analysis (WAIT) | 67 | 0.56% | - |
| Analysis (SKIP) | 235 | 1.97% | - |
| **Total scan** | - | - | **~86 min** |

> Datos de `data/last_funnel.json` del ultimo scan manual.

## Tipos de Scan

| Tipo | Trigger | Hora ET | Descripcion |
|------|---------|---------|-------------|
| `sli_233m` | Scheduler | 13:25 | Solo vela 233m cerrada (09:30-13:22) |
| `full_close` | Scheduler | 16:05 | Cierre diario completo |
| `manual` | API/CLI | On demand | Scan completo al momento |

### Diferencia clave: `closed_only`

- **sli_233m**: Usa `closed_only=True` → descarta la vela 233m parcial (Vela 2: 13:23-16:00)
- **full_close** y **manual**: Usa `closed_only=False` → incluye todas las velas

## Senales de Salida

| Senal | Condicion | Significado |
|-------|-----------|-------------|
| **BUY** | SLI >= 3 AND MTF >= 3 | Compra recomendada con confianza |
| **WATCHLIST** | SLI 1-2 | Algunos indicadores activos, monitorear |
| **WAIT** | SLI = 0 OR MTF < 3 | Sin confluencia suficiente |
| **SKIP** | Volatility fail OR RTH < 85% | Datos insuficientes o stock dormido |

## Output del Pipeline

1. **SQLite** (`scan_results`): Cada simbolo con sus 39 columnas de detalle
2. **Telegram**: Alerta por cada senal BUY
3. **Dashboard**: Tablas interactivas + funnel + KPIs
4. **JSON files**:
   - `data/scan_status.json`: Progreso en tiempo real
   - `data/last_funnel.json`: Metricas del ultimo funnel

## Optimizacion: SLI Skip

La optimizacion mas importante del pipeline:

```
Si SLI < 3 → NO se hace fetch de barras 1D y 3D para MTF
```

**Impacto:** ~60% menos llamadas a la API de Alpaca, porque la mayoria de simbolos tienen SLI bajo.

Ver detalle en [Optimizacion SLI Skip](04-Scoring-Optimizacion-SLI-Skip).

## Archivos Involucrados

| Archivo | Fase | Responsabilidad |
|---------|------|-----------------|
| `scanner.py` | Todas | Orquestador principal |
| `screener/universe.py` | 0, 1 | Universe + pre-filtro |
| `core/volatility_filter.py` | 2 | Filtro semanal |
| `core/market_structure.py` | 3 | Zig-Zag ICT/SMC |
| `core/sli_analyzer.py` | 3 | 9 indicadores SLI |
| `core/mtf_validator.py` | 4-5 | Validacion 1D + 3D |
| `core/signal_generator.py` | 2-5 | Orquesta las 3 fases core |
| `utils/timeframe_utils.py` | 3 | Construccion 233m, RTH filter |
| `broker/data_fetcher.py` | 1-5 | Fetch + cache de barras |

---

**Siguiente:** [Fase 0: Universe](02-Pipeline-Fase-0-Universe) | **Indice:** [Home](Home)
