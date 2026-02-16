# Indicador: Divergence MACD

| Campo | Valor |
|-------|-------|
| **Categoria** | Divergencia |
| **Archivo** | `indicators/divergence_macd.py` |
| **Input** | close prices, low prices |
| **Output** | bool (divergencia bullish detectada) |
| **Dependencia** | `indicators/swing.py` (find_swing_lows) |
| **Agregado en** | Fase 3 (indicador #8) |

## Que detecta

**Divergencia bullish**: el precio hace un **lower low** pero el histograma MACD hace un **higher low** (menos negativo). El momentum bajista esta **perdiendo fuerza** → potencial reversion.

## Por que el histograma y no la linea MACD?

El histograma (MACD - Signal) es **mas sensible** que la linea MACD porque amplifica los cambios de momentum. Un histograma que se vuelve "menos negativo" indica desaceleracion de la caida antes de que la linea MACD cruce.

## Concepto visual

```
Precio
  ^
  |   /\
  |  /  \       /\
  | /    \     /  \
  |/      \   /    \
  |        \_/      \_
  |       Sw1       Sw2  ← Lower Low en precio
  +-------------------------> Tiempo

MACD Histogram
  ^
  |    |
  |    ||
  0 ---|-----|-----------|---
  |    ||    |     |     |
  |    ||    ||    ||    ||
  |    ||    ||    ||    ||
  |         Sw1        Sw2   ← Higher Low (menos negativo)
  +-------------------------> Tiempo

  Precio: Sw2 < Sw1       (lower low)  ↘
  MACD Hist: Sw2 > Sw1    (higher low) ↗  → DIVERGENCIA BULLISH
```

## Algoritmo

Identico a [Div. StochRSI](03-Indicadores-Divergence-StochRSI) pero usando el histograma MACD:

```python
# 1. Calcular MACD histogram
macd_df = ta.macd(close, fast=8, slow=21, signal=5)
macd_hist = macd_df['MACDh_8_21_5']

# 2. Encontrar swing lows en precio
swing_lows = find_swing_lows(low_prices, swing_size=3, lookback=25)

# 3. Verificar recencia (max 8 barras)
# 4. Precio: lower low
# 5. Histograma: higher low (menos negativo)
if macd_hist.iloc[idx2] > macd_hist.iloc[idx1]:
    return True
```

## Parametros

| Parametro | Valor | Config Key |
|-----------|-------|------------|
| Lookback | 25 barras | `divergence.lookback` |
| Swing size | 3 barras | `divergence.swing_size` |
| Max distancia | 8 barras | Calculado |
| MACD params | 8/21/5 | Hereda de `macd` config |

## Diferencia con MACD simple

| Aspecto | MACD (ind. #3) | Div. MACD (ind. #8) |
|---------|---------------|---------------------|
| Que mide | MACD vs Signal | Histograma vs swing previo |
| Tipo | Crossover instantaneo | Comparacion de 2 valleys |
| Pregunta | "Momentum cambia ahora?" | "Momentum bajista se agota?" |
| Temporalidad | Ultima vela | Ultimas 25 barras |

## Complemento con Div. StochRSI

Las dos divergencias cubren **osciladores diferentes**:
- **Div. StochRSI**: Mide agotamiento en momentum de sobreventa
- **Div. MACD**: Mide agotamiento en momentum de tendencia

Cuando ambas se activan simultaneamente, la probabilidad de reversion es mas alta.

---

**Anterior:** [Divergence StochRSI](03-Indicadores-Divergence-StochRSI) | **Siguiente:** [Tweezer Bottom](03-Indicadores-Tweezer-Bottom) | **Indice:** [Home](Home)
