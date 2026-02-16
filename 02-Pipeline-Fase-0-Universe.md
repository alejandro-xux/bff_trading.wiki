# Pipeline - Fase 0: Universe

## Proposito

Descubre todo el universo de acciones US tradables en Alpaca Markets.

## Fuente de datos

```python
assets = client.api.list_assets(status='active', asset_class='us_equity')
```

## Filtros de esta fase

| Filtro | Valor | Razon |
|--------|-------|-------|
| `status` | active | Solo acciones vigentes |
| `asset_class` | us_equity | Solo acciones US (no crypto, no opciones) |
| `tradable` | True | Que se puedan comprar en Alpaca |
| `exchange` | NYSE, NASDAQ, ARCA, BATS | Excluye OTC (penny stocks sin regulacion) |

## Resultado tipico

- **Input**: Todo el catalogo de Alpaca
- **Output**: ~11,000 simbolos

## Cache

El universo se cachea en SQLite (tabla `assets`) con TTL de 24 horas:

```python
cached = self.cache.get_asset_symbols()
if cached and self.cache.is_fresh('__assets__', '__meta__', max_age_hours=24):
    return cached  # ~11,000 desde cache
```

Se usa un marker (`__assets__/__meta__`) en la tabla `bars` para trackear freshness.

## Datos almacenados por asset

| Campo | Ejemplo |
|-------|---------|
| symbol | AAPL |
| name | Apple Inc. |
| exchange | NASDAQ |
| tradable | 1 |
| shortable | 1 |
| updated_at | 2026-02-09T... |

## Archivo

`screener/universe.py` → `UniverseProvider.get_tradable_universe()`

## Dashboard

El conteo del universo aparece en:
- **PipelineSignals**: Primer step "UNIVERSO"
- **data/last_funnel.json**: Campo `universe`

---

**Anterior:** [Pipeline Overview](02-Pipeline-Overview) | **Siguiente:** [Fase 1: Volatility](02-Pipeline-Fase-1-Volatility) | **Indice:** [Home](Home)
