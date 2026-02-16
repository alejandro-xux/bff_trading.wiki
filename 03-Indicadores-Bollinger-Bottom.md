# Indicador: Bollinger Bottom

| Campo | Valor |
|-------|-------|
| **Categoria** | Sobreventa / Reversion a la media |
| **Archivo** | `indicators/bollinger.py` |
| **Input** | close, open prices |
| **Output** | bool (body toca banda inferior) |
| **Agregado en** | Fase 2 (indicador #6) |

## Que detecta

El cuerpo de la vela actual toca o penetra la banda inferior de Bollinger. Estadisticamente, el precio pasa el 95% del tiempo dentro de las bandas, asi que tocar la banda inferior indica una condicion de **sobreventa extrema** con potencial de rebote.

## Concepto de Bollinger Bands

```
Banda Superior = SMA(close, N) + K * StdDev(close, N)
Banda Media    = SMA(close, N)
Banda Inferior = SMA(close, N) - K * StdDev(close, N)
```

Donde N = periodo y K = multiplicador de desviacion estandar.

## Deteccion

```python
bb = ta.bbands(close_prices, length=20, std=2.0)
lower_band = bb['BBL_20_2.0'].iloc[-1]

body_bottom = min(open_prices.iloc[-1], close_prices.iloc[-1])

touch = body_bottom <= lower_band
```

**Importante:** Se usa el **cuerpo** de la vela (`min(open, close)`), no el wick (`low`). Esto filtra toques superficiales donde solo la mecha toca pero el cuerpo no.

## Parametros

| Parametro | Valor | Config Key |
|-----------|-------|------------|
| Periodo | 20 | `length` |
| Desviacion std | 2.0 | `std` |

## Diagrama

```
Precio
  ^
  |  === Banda Superior (SMA + 2*StdDev) ===
  |
  |     /\    /\
  |    /  \  /  \
  |  ---- SMA(20) ----
  |          \  /
  |           \/
  |  === Banda Inferior (SMA - 2*StdDev) ===
  |            |
  |            X ← Body toca banda inferior = SENAL
  +-----------------------------------------> Tiempo
```

## Compatible con estrategia BUY-only

El Bollinger Bottom solo busca toques en la banda **inferior** (zona de compra). La banda superior se usaria para senales SHORT, que estan fuera del alcance actual del sistema.

## Diferencia con StochRSI

| Aspecto | Bollinger Bottom | StochRSI |
|---------|-----------------|----------|
| Base | Precio vs bandas | Momentum vs zona |
| Tipo | Touch (estatico) | Crossover (dinamico) |
| Pregunta | "El precio esta extremo?" | "El momentum gira?" |
| Complemento | Identifica zona | Confirma reversion |

Ambos cubren la categoria "Sobreventa" pero desde angulos diferentes.

---

**Anterior:** [DMI](03-Indicadores-DMI) | **Siguiente:** [Divergence StochRSI](03-Indicadores-Divergence-StochRSI) | **Indice:** [Home](Home)
