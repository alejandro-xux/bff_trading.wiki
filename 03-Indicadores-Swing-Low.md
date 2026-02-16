# Utilidad: Swing Low Detection

| Campo | Valor |
|-------|-------|
| **Tipo** | Funcion utilitaria (no es indicador) |
| **Archivo** | `indicators/swing.py` |
| **Usada por** | [Div. StochRSI](03-Indicadores-Divergence-StochRSI), [Div. MACD](03-Indicadores-Divergence-MACD) |
| **Dependencias** | Ninguna (Python puro) |

## Proposito

Encuentra **swing lows** (minimos locales) en una serie de precios. Los indicadores de divergencia necesitan 2 swing lows para comparar.

## Que es un Swing Low?

Un punto en la serie donde el precio es **menor o igual** que todas las barras vecinas dentro de una ventana:

```
Precio
  ^
  |   /\         /\
  |  /  \       /  \
  | /    \     /    \
  |/      \   /      \
  |        \_/        ← Swing Low (minimo local)
  +-------------------------> Tiempo
            ^
            |
    low[i] <= min(low[i-N] ... low[i+N])
```

## Implementacion

```python
def find_swing_lows(prices, swing_size=5, lookback=50):
    n = len(prices)
    start = max(0, n - lookback)
    swing_lows = []

    for i in range(max(start, swing_size), n - swing_size):
        window = prices.iloc[i - swing_size : i + swing_size + 1]
        if prices.iloc[i] <= window.min():
            swing_lows.append(i)

    return swing_lows  # Lista de indices
```

## Parametros

| Parametro | Valor en BFF | Default | Descripcion |
|-----------|-------------|---------|-------------|
| `swing_size` | 3 | 5 | Barras a cada lado para confirmar |
| `lookback` | 25 | 50 | Barras hacia atras donde buscar |

**Nota:** BFF usa valores reducidos (3 y 25 vs defaults 5 y 50) porque el timeframe 233m tiene pocas barras disponibles desde Alpaca (~31 barras).

## Ejemplo

```
Input: [10, 8, 6, 4, 5, 7, 9, 8, 6, 3, 5, 7]
swing_size = 2

Indice 3 (valor 4): window[1:5] = [8,6,4,5,7] → min=4 → 4<=4 ✓ → Swing Low
Indice 9 (valor 3): window[7:11] = [8,6,3,5,7] → min=3 → 3<=3 ✓ → Swing Low

Return: [3, 9]
```

Los indicadores de divergencia luego comparan:
- **Precio** en indices 3 y 9: `prices[9] < prices[3]` → Lower Low ✓
- **Oscilador** en indices 3 y 9: `osc[9] > osc[3]` → Higher Low → Divergencia!

## Por que es una funcion separada

Ambos indicadores de divergencia (StochRSI y MACD) necesitan encontrar swing lows de la misma manera. Extraer la logica en una funcion compartida evita duplicacion.

---

**Anterior:** [Tweezer Bottom](03-Indicadores-Tweezer-Bottom) | **Siguiente:** [Evolucion](03-Indicadores-Evolucion) | **Indice:** [Home](Home)
