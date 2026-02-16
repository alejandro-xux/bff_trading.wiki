# Scripts de Utilidad

| Campo | Valor |
|-------|-------|
| **Directorio** | `scripts/` |
| **Ejecucion** | `python scripts/<script>.py` |

## Scripts disponibles

| Script | Descripcion | Requiere Alpaca |
|--------|------------|-----------------|
| `verify_connection.py` | Verificar conexion a Alpaca API | Si |
| `symbol_analysis.py` | Analisis completo de un simbolo | Si |
| `backtest.py` | Backtesting historico de senales | Si |

## verify_connection.py

Verifica que las credenciales de Alpaca funcionan y que hay acceso a datos de mercado.

```bash
python scripts/verify_connection.py
```

**Que verifica:**
1. API key configurada (no es el default de `.env.example`)
2. Conexion exitosa a Alpaca REST API
3. Datos de la cuenta (cash, portfolio value, buying power)
4. Acceso a datos de mercado (AAPL 1D bar)

**Salida:**

```
BFF Trading System - Alpaca Connection Verification
Base URL: https://paper-api.alpaca.markets
Trading Mode: paper
API Key: PKXX...XX4J

Connection successful!
  Account ID: abc-123-...
  Status: ACTIVE
  Cash: $100,000.00
  Portfolio Value: $100,000.00
  Buying Power: $200,000.00
  Day Trade Count: 0
  Pattern Day Trader: False

Market data test (AAPL):
  Last bar: O=185.20 H=186.50 L=184.30 C=185.80 V=52341234

All checks passed!
```

## symbol_analysis.py

Analisis profundo de uno o mas simbolos a traves de todas las fases del pipeline BFF.

```bash
# Un simbolo
python scripts/symbol_analysis.py SONY

# Multiples simbolos
python scripts/symbol_analysis.py IFS AAPL TSLA

# Con detalles extra
python scripts/symbol_analysis.py SONY --verbose

# Solo tabla resumen (sin detalles por fase)
python scripts/symbol_analysis.py IFS AAPL TSLA -q
```

**Fases que ejecuta:**
1. **Fase 0:** Verifica el simbolo en Alpaca (nombre, exchange, tradable)
2. **Pre-filtro:** Precio, volumen promedio, ATR%
3. **Fase 1:** Volatilidad semanal (2 semanas >5%)
4. **Fase 2:** SLI 233m (9 indicadores)
5. **Fase 3:** MTF (1D + 3D)
6. **Scoring final:** Total/27, confianza, senal

**Salida ejemplo:**

```
======================================================================
ANALISIS BFF: SONY
======================================================================

[FASE 0] Sony Group Corporation
         Exchange: NYSE | Status: active

[PRE-FILTRO]
  Precio:     $23.45   PASS
  Volumen:    3,234,567  PASS
  ATR%:        4.52%     PASS (min: 3%)
  Resultado:  PASS

[FASE 1] Volatilidad Semanal (min 5.0%)
  2026-02-02:  6.32% PASS
  2026-02-09:  5.81% PASS
  Resultado:  PASS

[FASE 2] SLI 233m (28 barras)
  Score: 5/9
  Activos:    christmas_cross, stoch_rsi, macd, dmi_cross, bollinger_bottom
  Resultado:  PASS (min: 3)

[FASE 3] MTF (1D + 3D)
  Score 1D:   4/9
  Score 3D:   3/9
  Total:      7/18
  Resultado:  PASS (min: 3)

----------------------------------------------------------------------
SCORE TOTAL:  12/27 | BAJA (44.4%)
SENAL:        BUY
----------------------------------------------------------------------
```

**Tabla resumen (multiples simbolos):**

```
Symbol  Price   ATR%  PreF  Vol  SLI   MTF     Total  Conf    Signal
SONY    $23.45  4.5%  Y     Y    5/9   7/18    12/27  BAJA    BUY
AAPL    $185.20 2.1%  Y     Y    3/9   4/18     7/27  MINIMA  WATCHLIST
TSLA    $245.00 5.8%  Y     Y    2/9   0/18     2/27  -       SKIP
```

## backtest.py

Simula el scanner sobre datos historicos para validar la calidad de las senales.

```bash
# Backtest de 30 dias (default) con 3 simbolos
python scripts/backtest.py --symbols TSLA NVDA AMD

# Backtest de 60 dias con medicion de retorno a 10 dias
python scripts/backtest.py --symbols TSLA NVDA AMD --days 60 --lookback 10
```

**Argumentos:**

| Argumento | Default | Descripcion |
|-----------|---------|-------------|
| `--symbols` | (requerido) | Lista de tickers a analizar |
| `--days` | 30 | Dias de trading hacia atras |
| `--lookback` | 5 | Dias post-senal para medir retorno |

**Que hace:**
1. Genera lista de dias de trading (lun-vie) hacia atras
2. Para cada dia y cada simbolo, ejecuta el pipeline completo
3. Registra senales BUY, WATCHLIST, WAIT encontradas
4. Para senales BUY, calcula retorno N dias despues
5. Genera reporte con estadisticas

**Reporte:**

```
REPORTE DE BACKTESTING - BFF Trading System

--- Resumen por tipo de senal ---
  BUY            5 senales
  WATCHLIST     12 senales
  WAIT          23 senales
  TOTAL         40

--- Senales BUY (retorno a 5 dias) ---
FECHA        SIMBOLO   SCORE   CONF     ENTRY   FUTURE   RET%
2026-01-15   NVDA       18/27  MEDIA    $130.50 $135.20  3.60%
2026-01-20   AMD        21/27  ALTA     $165.30 $168.10  1.69%
...

--- Estadisticas de retorno (5d post-senal) ---
  Senales con datos: 5
  Retorno promedio:  2.15%
  Retorno mediano:   1.69%
  Mejor:             3.60%
  Peor:             -0.80%
  Win rate:          80.0%
```

## main.py (Entry Point)

No esta en `scripts/` pero es el punto de entrada CLI principal:

```bash
# Scan manual unico
python main.py --scan-type manual

# Scan tipo SLI 233m
python main.py --scan-type sli_233m

# Scan tipo cierre
python main.py --scan-type full_close

# Con schedule recurrente (cada 60 min)
python main.py --schedule 60 --scan-type manual
```

| Argumento | Default | Opciones |
|-----------|---------|----------|
| `--scan-type` | `manual` | `manual`, `sli_233m`, `full_close` |
| `--schedule` | `0` | Intervalo en minutos (0 = una vez) |

---

**Anterior:** [Testing](09-Desarrollo-Testing) | **Siguiente:** [Troubleshooting](09-Desarrollo-Troubleshooting) | **Indice:** [Home](Home)
