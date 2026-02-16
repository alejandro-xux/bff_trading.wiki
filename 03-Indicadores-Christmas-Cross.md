# Indicador: Christmas Cross

| Campo | Valor |
|-------|-------|
| **Categoria** | Inicio de tendencia |
| **Archivo** | `indicators/christmas_cross.py` |
| **Input** | close prices |
| **Output** | bool (crossover detectado) |
| **Origen** | TradingView Pine Script (BFF Strategy) |

## Que detecta

Un cruce bullish de una SMA rapida sobre una SMA lenta **con offset temporal**. La SMA lenta se compara con su valor de 3 velas atras, no el valor actual.

## Logica Pine Script (original)

```pine
smaRapida = ta.sma(close, 2)
smaLenta  = ta.sma(close, 3)[3]    // valor de hace 3 barras
cruzAlcista = ta.crossover(smaRapida, smaLenta)
```

## Implementacion Python

```python
sma_fast = ta.sma(close_prices, length=2)
sma_slow = ta.sma(close_prices, length=3).shift(3)  # Valor de 3 barras atras

crossover = (sma_fast.iloc[-2] <= sma_slow.iloc[-2]) and \
            (sma_fast.iloc[-1] > sma_slow.iloc[-1])
```

## Parametros

| Parametro | Valor | Config Key |
|-----------|-------|------------|
| SMA rapida | 2 periodos | `sma_fast_period` |
| SMA lenta | 3 periodos | `sma_slow_period` |
| Offset lenta | -3 barras | `sma_slow_offset` |

## Diagrama

```
Precio
  ^
  |        SMA(2) actual
  |       /
  |      /   SMA(3) de hace 3 barras
  |     / --/
  |    /--
  |  -X---- Cruce! (SMA rapida cruza arriba de SMA lenta retrasada)
  | /
  |/
  +--------> Tiempo
     n-2  n-1  n
```

## Por que el offset?

Comparar con el valor retrasado hace que el indicador sea mas sensible a cambios recientes de direccion. La SMA lenta "se queda atras" y la rapida la cruza mas facilmente cuando hay un cambio de tendencia.

---

**Anterior:** [Overview](03-Indicadores-Overview) | **Siguiente:** [Stoch RSI](03-Indicadores-Stoch-RSI) | **Indice:** [Home](Home)
