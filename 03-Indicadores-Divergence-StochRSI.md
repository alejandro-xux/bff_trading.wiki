# Indicador: Divergence StochRSI

| Campo | Valor |
|-------|-------|
| **Categoria** | Divergencia |
| **Archivo** | `indicators/divergence_srsi.py` |
| **Input** | close prices, low prices |
| **Output** | bool (divergencia bullish detectada) |
| **Dependencia** | `indicators/swing.py` (find_swing_lows) |
| **Agregado en** | Fase 3 (indicador #7) |

## Que detecta

**Divergencia bullish**: el precio hace un **lower low** pero el StochRSI hace un **higher low**. Esto indica que aunque el precio cae, la presion vendedora se esta **agotando** → potencial reversion al alza.

## Concepto visual

```
Precio
  ^
  |   /\
  |  /  \
  | /    \     /\
  |/      \   /  \
  |        \ /    \
  |         V      \
  |        Swing1   V    ← Lower Low en precio
  |                Swing2
  +-------------------------> Tiempo

StochRSI %K
  ^
  |         /\
  |        /  \      /\
  |       /    \    /  \
  |      /      \  /    \
  |     /     V  \/   V  ← Higher Low en StochRSI
  |    /     Swing1  Swing2
  +-------------------------> Tiempo

  Precio: Swing2 < Swing1  (lower low)  ↘
  StochRSI: Swing2 > Swing1 (higher low) ↗  → DIVERGENCIA BULLISH
```

## Algoritmo (4 pasos)

### 1. Calcular StochRSI

Reutiliza los mismos parametros que el indicador [Stoch RSI](03-Indicadores-Stoch-RSI):

```python
stochrsi = ta.stochrsi(close, length=13, rsi_length=13, k=5, d=3)
srsi_k = stochrsi['STOCHRSIk_13_13_5_3']
```

### 2. Encontrar Swing Lows en precio

Usa la utilidad compartida [Swing Low](03-Indicadores-Swing-Low):

```python
swing_lows = find_swing_lows(low_prices, swing_size=3, lookback=25)
```

### 3. Verificar recencia

El ultimo swing low debe estar dentro de las ultimas 8 barras para ser "activo":

```python
max_dist = min(8, lookback // 3)
if len(low_prices) - 1 - idx2 > max_dist:
    return False  # Divergencia demasiado vieja
```

### 4. Comparar direcciones

```python
# Precio: lower low
if low_prices.iloc[idx2] >= low_prices.iloc[idx1]:
    return False

# StochRSI: higher low
if srsi_k.iloc[idx2] <= srsi_k.iloc[idx1]:
    return False

return True  # Divergencia confirmada!
```

## Parametros

| Parametro | Valor | Config Key |
|-----------|-------|------------|
| Lookback | 25 barras | `divergence.lookback` |
| Swing size | 3 barras | `divergence.swing_size` |
| Max distancia | 8 barras | Calculado: `min(8, lookback//3)` |
| StochRSI params | 13/13/5/3 | Hereda de `stoch_rsi` config |

**Nota:** El lookback de 25 (vs tipico 50) es reducido porque Alpaca solo proporciona ~31 barras de 233m.

## Diferencia con StochRSI simple

| Aspecto | StochRSI (ind. #2) | Div. StochRSI (ind. #7) |
|---------|-------------------|------------------------|
| Tipo | Crossover instantaneo | Comparacion de 2 swing points |
| Pregunta | "%K cruza %D ahora?" | "La presion vendedora se agota?" |
| Temporalidad | Ultima vela | Ultimas 25 barras |
| Sensibilidad | Alta (senales frecuentes) | Baja (senales raras pero fuertes) |

---

**Anterior:** [Bollinger Bottom](03-Indicadores-Bollinger-Bottom) | **Siguiente:** [Divergence MACD](03-Indicadores-Divergence-MACD) | **Indice:** [Home](Home)
