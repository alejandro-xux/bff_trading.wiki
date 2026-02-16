# Indicadores - Overview

El sistema BFF utiliza **9 indicadores tecnicos** evaluados simultaneamente en cada timeframe. La confluencia de multiples indicadores aumenta la probabilidad de una senal valida.

## Tabla Resumen

| # | Indicador | Archivo | Input | Senal | Categoria |
|---|-----------|---------|-------|-------|-----------|
| 1 | [Christmas Cross](03-Indicadores-Christmas-Cross) | `christmas_cross.py` | close | SMA(2) cruza SMA(3)[-3] | Inicio tendencia |
| 2 | [Stochastic RSI](03-Indicadores-Stoch-RSI) | `stoch_rsi.py` | close | %K cruza %D | Sobreventa |
| 3 | [MACD](03-Indicadores-MACD) | `macd.py` | close | MACD cruza Signal | Emergencia tendencia |
| 4 | [DMI Cross](03-Indicadores-DMI) | `dmi.py` | H/L/C | +DI cruza -DI | Emergencia tendencia |
| 5 | [DMI Trigger](03-Indicadores-DMI) | `dmi.py` | H/L/C | +DI cruza nivel 10 | Emergencia tendencia |
| 6 | [Bollinger Bottom](03-Indicadores-Bollinger-Bottom) | `bollinger.py` | C/O | Body toca banda inferior | Sobreventa/Reversion |
| 7 | [Div. StochRSI](03-Indicadores-Divergence-StochRSI) | `divergence_srsi.py` | C/L | Price LL + StochRSI HL | Divergencia |
| 8 | [Div. MACD](03-Indicadores-Divergence-MACD) | `divergence_macd.py` | C/L | Price LL + MACD Hist HL | Divergencia |
| 9 | [Tweezer Bottom](03-Indicadores-Tweezer-Bottom) | `tweezer.py` | O/H/L/C | 2 velas lows iguales | Price Action |

## Mapa de Cobertura (5 Categorias)

```
+-----------------------------+-------------------------------------------+
| Categoria                   | Indicadores                               |
+-----------------------------+-------------------------------------------+
| Inicio de tendencia         | Christmas Cross                           |
| Emergencia de tendencia     | MACD, DMI Cross, DMI Trigger              |
| Sobreventa / Reversion      | StochRSI, Bollinger Bottom                |
| Divergencia                 | Div. StochRSI, Div. MACD                  |
| Price Action                | Tweezer Bottom                            |
+-----------------------------+-------------------------------------------+
```

Cada categoria cubre un aspecto diferente del movimiento del precio. El objetivo es que un **BUY** tenga confirmacion desde al menos 3 categorias diferentes.

## Tipo de deteccion

Todos los indicadores son **binarios**: devuelven `True` (activo) o `False` (inactivo).

La deteccion se basa en la **ultima vela** (o las ultimas 2 para crossovers):
- **Crossover**: valor[n-1] <= referencia[n-1] AND valor[n] > referencia[n]
- **Touch**: valor[n] cruza un umbral
- **Pattern**: condiciones en las ultimas N velas

## Libreria base

Todos los indicadores (excepto Tweezer y Swing) usan **pandas_ta** para el calculo matematico:
- `ta.sma()` → Christmas Cross
- `ta.stochrsi()` → StochRSI, Div. StochRSI
- `ta.macd()` → MACD, Div. MACD
- `ta.adx()` → DMI (retorna +DI, -DI, ADX)
- `ta.bbands()` → Bollinger Bands

## Timeframes

Los mismos 9 indicadores se evaluan en 3 timeframes:

| Timeframe | Fase | Score Max |
|-----------|------|-----------|
| 233m | SLI (Fase 3) | 9 |
| 1D | MTF (Fase 4-5) | 9 |
| 3D | MTF (Fase 4-5) | 9 |
| **Total** | | **27** |

## Utilidad compartida

- [Swing Low](03-Indicadores-Swing-Low): Funcion utilitaria usada por ambos indicadores de divergencia para encontrar minimos locales

## Evolucion

Los indicadores se fueron agregando en 3 fases. Ver [Evolucion de Indicadores](03-Indicadores-Evolucion) para el historial completo.

---

**Siguiente:** [Christmas Cross](03-Indicadores-Christmas-Cross) | **Indice:** [Home](Home)
