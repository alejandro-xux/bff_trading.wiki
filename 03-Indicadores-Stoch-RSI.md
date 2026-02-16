# Indicador: Stochastic RSI

| Campo | Valor |
|-------|-------|
| **Categoria** | Sobreventa |
| **Archivo** | `indicators/stoch_rsi.py` |
| **Input** | close prices |
| **Output** | bool (crossover %K > %D) |

## Que detecta

Cruce bullish de la linea %K sobre %D del Stochastic RSI. Indica que el momentum esta girando al alza desde zona de sobreventa.

## Concepto

StochRSI aplica el oscilador Estocastico sobre el RSI (doble suavizado):

```
RSI = Relative Strength Index (fuerza relativa)
StochRSI = (RSI - RSI_min) / (RSI_max - RSI_min) sobre N periodos
%K = SMA(StochRSI, smooth_k)
%D = SMA(%K, smooth_d)
```

## Deteccion de crossover

```python
crossover = (k_line.iloc[-2] <= d_line.iloc[-2]) and \
            (k_line.iloc[-1] > d_line.iloc[-1])
```

## Parametros

| Parametro | Valor | Config Key |
|-----------|-------|------------|
| RSI length | 13 | `rsi_length` |
| Stoch length | 13 | `stoch_length` |
| Smooth K | 5 | `smooth_k` |
| Smooth D | 3 | `smooth_d` |
| Overbought | 80 | `overbought` (ref) |
| Oversold | 20 | `oversold` (ref) |

## Diagrama

```
%K, %D
100 |
 80 |--------------------------- Overbought
    |
    |          /%K
    |         /
    |    %D  /
    |     \ /
    |      X  ← Cruce bullish: %K cruza arriba de %D
    |     / \
 20 |----/--------\------------ Oversold
    |   /
  0 +--------> Tiempo
```

## Por que periodos de 13?

Los periodos iguales (13/13) proporcionan un balance entre sensibilidad y ruido. Periodos mas cortos (como 14/14 standard) son demasiado ruidosos para el timeframe de 233m.

---

**Anterior:** [Christmas Cross](03-Indicadores-Christmas-Cross) | **Siguiente:** [MACD](03-Indicadores-MACD) | **Indice:** [Home](Home)
