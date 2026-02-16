# Arquitectura - Base de Datos

**Motor:** SQLite 3
**Archivo:** `data/bff_cache.db`
**Journal Mode:** WAL (Write-Ahead Logging)
**Connection Timeout:** 30 segundos

## Diagrama de Tablas

```
+-------------------+     +-------------------+     +-------------------+
|      bars         |     |      assets       |     | market_calendar   |
+-------------------+     +-------------------+     +-------------------+
| symbol      TEXT  |PK   | symbol    TEXT  PK |     | date       TEXT   |
| timeframe   TEXT  |PK   | name      TEXT     |     | open_time  TEXT   |
| timestamp   TEXT  |PK   | exchange  TEXT     |     | close_time TEXT   |
| open        REAL  |     | tradable  INT      |     +-------------------+
| high        REAL  |     | shortable INT      |
| low         REAL  |     | updated_at TEXT    |
| close       REAL  |     +-------------------+
| volume      INT   |
| fetched_at  TEXT  |
+-------------------+

+---------------------------------------------------------------+
|                        scan_results                           |
+---------------------------------------------------------------+
| id                 INTEGER PK AUTOINCREMENT                   |
| run_date           TEXT NOT NULL                              |
| symbol             TEXT NOT NULL                              |
| signal             TEXT (BUY/WATCHLIST/WAIT/SKIP)             |
| scan_type          TEXT (manual/sli_233m/full_close)          |
| total_score        INTEGER (0-27)                             |
| confidence         TEXT (ALTA/MEDIA/BAJA/MINIMA)              |
| sli_score          INTEGER (0-9)                              |
| mtf_score          INTEGER (0-18)                             |
| mtf_score_1d       INTEGER (0-9)                              |
| mtf_score_3d       INTEGER (0-9)                              |
|---------------------------------------------------------------|
| MARKET STRUCTURE                                              |
| struct_1w          TEXT (BULL/BEAR/RANGE)                     |
| struct_1d          TEXT (BULL/BEAR/RANGE)                     |
|---------------------------------------------------------------|
| SLI INDICATORS (233m)                                         |
| ind_christmas_cross    INTEGER (0/1)                          |
| ind_stoch_rsi          INTEGER (0/1)                          |
| ind_macd               INTEGER (0/1)                          |
| ind_dmi_cross          INTEGER (0/1)                          |
| ind_dmi_trigger        INTEGER (0/1)                          |
| ind_bollinger_bottom   INTEGER (0/1)                          |
| ind_div_srsi           INTEGER (0/1)                          |
| ind_div_macd           INTEGER (0/1)                          |
| ind_tweezer_bottom     INTEGER (0/1)                          |
|---------------------------------------------------------------|
| MTF 1D INDICATORS                                             |
| mtf_xmas_1d, mtf_stoch_1d, mtf_macd_1d                      |
| mtf_dmi_cross_1d, mtf_dmi_trig_1d, mtf_boll_1d              |
| mtf_div_srsi_1d, mtf_div_macd_1d, mtf_tweezer_1d            |
|---------------------------------------------------------------|
| MTF 3D INDICATORS                                             |
| mtf_xmas_3d, mtf_stoch_3d, mtf_macd_3d                      |
| mtf_dmi_cross_3d, mtf_dmi_trig_3d, mtf_boll_3d              |
| mtf_div_srsi_3d, mtf_div_macd_3d, mtf_tweezer_3d            |
+---------------------------------------------------------------+
```

## Tabla: `bars`

Cache de datos OHLCV de Alpaca.

| Columna | Tipo | Descripcion |
|---------|------|-------------|
| symbol | TEXT | Ticker (ej: AAPL, TSLA) |
| timeframe | TEXT | 1Min, 1H, 1D, 1W |
| timestamp | TEXT | ISO 8601 UTC |
| open | REAL | Precio apertura |
| high | REAL | Precio maximo |
| low | REAL | Precio minimo |
| close | REAL | Precio cierre |
| volume | INTEGER | Volumen |
| fetched_at | TEXT | Timestamp de cuando se descargo |

**Primary Key:** `(symbol, timeframe, timestamp)`

**Indices:**
- `idx_bars_sym_tf` ON `(symbol, timeframe)`

**Freshness:** Se considera fresco si `fetched_at` < 16 horas.
**Insert Strategy:** `INSERT OR REPLACE` - actualiza si ya existe.

## Tabla: `assets`

Metadata de acciones de Alpaca `list_assets()`.

| Columna | Tipo | Descripcion |
|---------|------|-------------|
| symbol | TEXT PK | Ticker |
| name | TEXT | Nombre de la empresa |
| exchange | TEXT | NYSE, NASDAQ, ARCA, BATS |
| tradable | INTEGER | 1 si es tradeable |
| shortable | INTEGER | 1 si permite short |
| updated_at | TEXT | Ultima actualizacion |

**Refresh:** Cada 24 horas via `UniverseProvider`.

## Tabla: `scan_results`

Resultados historicos de todos los scans. Tabla mas grande del sistema.

**Total columnas:** 39

### Columnas principales

| Columna | Tipo | Valores |
|---------|------|---------|
| id | INTEGER | Autoincrement PK |
| run_date | TEXT | "2026-02-09 19:57" |
| symbol | TEXT | Ticker |
| signal | TEXT | BUY, WATCHLIST, WAIT, SKIP |
| scan_type | TEXT | manual, sli_233m, full_close |
| total_score | INTEGER | 0-27 |
| confidence | TEXT | ALTA, MEDIA, BAJA, MINIMA |
| sli_score | INTEGER | 0-9 |
| mtf_score | INTEGER | 0-18 |
| mtf_score_1d | INTEGER | 0-9 |
| mtf_score_3d | INTEGER | 0-9 |

### Columnas de indicadores (27 booleans)

9 indicadores x 3 timeframes = 27 columnas `INTEGER (0/1)`:

| Indicador | SLI 233m | MTF 1D | MTF 3D |
|-----------|----------|--------|--------|
| Christmas Cross | `ind_christmas_cross` | `mtf_xmas_1d` | `mtf_xmas_3d` |
| Stoch RSI | `ind_stoch_rsi` | `mtf_stoch_1d` | `mtf_stoch_3d` |
| MACD | `ind_macd` | `mtf_macd_1d` | `mtf_macd_3d` |
| DMI Cross | `ind_dmi_cross` | `mtf_dmi_cross_1d` | `mtf_dmi_cross_3d` |
| DMI Trigger | `ind_dmi_trigger` | `mtf_dmi_trig_1d` | `mtf_dmi_trig_3d` |
| Bollinger Bottom | `ind_bollinger_bottom` | `mtf_boll_1d` | `mtf_boll_3d` |
| Div. StochRSI | `ind_div_srsi` | `mtf_div_srsi_1d` | `mtf_div_srsi_3d` |
| Div. MACD | `ind_div_macd` | `mtf_div_macd_1d` | `mtf_div_macd_3d` |
| Tweezer Bottom | `ind_tweezer_bottom` | `mtf_tweezer_1d` | `mtf_tweezer_3d` |

### Columnas de estructura de mercado

| Columna | Tipo | Valores |
|---------|------|---------|
| struct_1w | TEXT | BULL, BEAR, RANGE |
| struct_1d | TEXT | BULL, BEAR, RANGE |

**Indices:**
- `idx_scan_date` ON `(run_date)`

## Tabla: `market_calendar`

Calendario NYSE/NASDAQ sincronizado desde Alpaca.

| Columna | Tipo | Descripcion |
|---------|------|-------------|
| date | TEXT | Fecha YYYY-MM-DD |
| open_time | TEXT | Hora apertura (09:30) |
| close_time | TEXT | Hora cierre (16:00 o 13:00) |

**Refresh:** Sync anual (current year + next year).

## Auto-Migration

El sistema detecta columnas faltantes al inicializar y las agrega automaticamente con `ALTER TABLE`:

```python
existing = {row[1] for row in conn.execute('PRAGMA table_info(scan_results)').fetchall()}
for col in ('ind_bollinger_bottom', 'mtf_boll_1d', 'mtf_boll_3d'):
    if col not in existing:
        conn.execute(f'ALTER TABLE scan_results ADD COLUMN {col} INTEGER DEFAULT 0')
```

Esto permite agregar nuevos indicadores sin perder datos historicos.

## Queries de Dashboard

### Obtener precio actual (JOIN)
```sql
SELECT s.*, b.close
FROM scan_results s
LEFT JOIN (
  SELECT symbol, close FROM bars
  WHERE timeframe="1D"
  GROUP BY symbol HAVING timestamp = MAX(timestamp)
) b ON s.symbol = b.symbol
WHERE s.run_date = ?
ORDER BY s.total_score DESC
```

### Resumen de senales
```sql
SELECT signal, COUNT(*) FROM scan_results
WHERE run_date = ? AND scan_type = ?
GROUP BY signal
```

### Scan types disponibles
```sql
SELECT scan_type, MAX(run_date) FROM scan_results
GROUP BY scan_type ORDER BY MAX(run_date) DESC
```

## WAL Mode

SQLite WAL (Write-Ahead Logging) permite lecturas concurrentes mientras el scanner escribe:

```python
conn.execute("PRAGMA journal_mode=WAL")
```

**Beneficios:**
- El dashboard puede leer mientras el scanner escribe
- ThreadPoolExecutor con 10 workers puede escribir concurrentemente
- Mejor rendimiento que el journal mode default

**Archivos generados:**
- `bff_cache.db` - Base de datos principal
- `bff_cache.db-shm` - Shared memory (WAL)
- `bff_cache.db-wal` - Write-ahead log

## Tamano Tipico

| Metrica | Valor |
|---------|-------|
| DB principal | ~5 GB |
| WAL file | ~37 MB |
| SHM file | ~98 KB |
| Bars cacheados | Millones |
| Scan results | Miles por run |

---

**Anterior:** [Flujo de Datos](01-Arquitectura-Flujo-de-Datos) | **Indice:** [Home](Home)
