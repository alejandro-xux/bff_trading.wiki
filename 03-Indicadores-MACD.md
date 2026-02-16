# Indicador: MACD

| Campo | Valor |
|-------|-------|
| **Categoria** | Emergencia de tendencia |
| **Archivo** | `indicators/macd.py` |
| **Input** | close prices |
| **Output** | bool (MACD cruza Signal) |

## Que detecta

Cruce bullish de la linea MACD sobre la linea Signal. Indica que el momentum alcista esta emergiendo.

## Concepto

```
MACD Line = EMA(fast) - EMA(slow)
Signal Line = EMA(MACD, signal_length)
Histogram = MACD - Signal
```

Cuando MACD cruza arriba de Signal, el momentum a corto plazo supera al de largo plazo.

## Deteccion de crossover

```python
macd_df = ta.macd(close_prices, fast=8, slow=21, signal=5)
macd_line = macd_df['MACD_8_21_5']
signal_line = macd_df['MACDs_8_21_5']

crossover = (macd_line.iloc[-2] <= signal_line.iloc[-2]) and \
            (macd_line.iloc[-1] > signal_line.iloc[-1])
```

## Parametros

| Parametro | Valor | Standard | Config Key |
|-----------|-------|----------|------------|
| Fast EMA | **8** | 12 | `fast_length` |
| Slow EMA | **21** | 26 | `slow_length` |
| Signal EMA | **5** | 9 | `signal_length` |
| Method | EMA | EMA | `method` |

Los parametros BFF (8/21/5) son **mas rapidos** que los standard (12/26/9), lo que genera senales mas tempranas a costa de mas ruido. En el contexto del sistema BFF, el ruido se filtra con la confluencia de multiples indicadores.

## Diagrama

```
MACD
  ^
  |       /MACD Line
  |      /
  |     / Signal
  |    / /
  |   / /
  |  X← Cruce bullish
  | / \
  |/   \
--+-----------> Tiempo
  |
```

## Relacion con Div. MACD

El histograma MACD (MACD - Signal) se usa por separado en el indicador [Divergence MACD](03-Indicadores-Divergence-MACD) para detectar divergencias bullish. Son senales **complementarias pero diferentes**:
- **MACD crossover**: Momentum cambia de direccion ahora
- **MACD divergence**: Momentum pierde fuerza progresivamente

---

**Anterior:** [Stoch RSI](03-Indicadores-Stoch-RSI) | **Siguiente:** [DMI](03-Indicadores-DMI) | **Indice:** [Home](Home)
