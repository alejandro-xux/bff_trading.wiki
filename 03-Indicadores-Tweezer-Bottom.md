# Indicador: Tweezer Bottom

| Campo | Valor |
|-------|-------|
| **Categoria** | Price Action (patron de velas) |
| **Archivo** | `indicators/tweezer.py` |
| **Input** | open, high, low, close |
| **Output** | bool (patron detectado) |
| **Dependencia** | Ninguna (calculo puro) |
| **Agregado en** | Fase 3 (indicador #9) |

## Que detecta

Patron de **dos velas consecutivas** con minimos que coinciden: la primera bearish (roja) y la segunda bullish (verde). El nivel de soporte fue **defendido dos veces** → evidencia de compradores fuertes.

## Condiciones (4 reglas)

```
1. Vela 1: bearish (close < open)     → Los vendedores empujan abajo
2. Vela 2: bullish (close > open)     → Los compradores responden
3. Lows coinciden (dentro del 1%)     → Mismo nivel de soporte
4. Bodies >= 25% del rango            → No son dojis (velas indecisas)
```

## Concepto visual

```
        Vela 1 (bearish)    Vela 2 (bullish)
        ┌───┐
        │ ↓ │               ┌───┐
        │   │               │ ↑ │
        │   │               │   │
        └───┘               └───┘
          |                   |
          └─── Low1 ≈ Low2 ──┘   ← Lows coinciden (1% tolerancia)

   Soporte defendido 2 veces = senal bullish
```

## Implementacion

```python
for i in range(start, n - 1):
    o1, h1, l1, c1 = ...  # Vela 1
    o2, h2, l2, c2 = ...  # Vela 2

    # Regla 1: Vela 1 bearish
    if c1 >= o1: continue

    # Regla 2: Vela 2 bullish
    if c2 <= o2: continue

    # Regla 3: Lows coinciden (1% tolerancia)
    avg_price = (l1 + l2) / 2
    if abs(l1 - l2) / avg_price > 0.01: continue

    # Regla 4: Bodies no son dojis
    if body1 / range1 < 0.25: continue
    if body2 / range2 < 0.25: continue

    return True
```

## Parametros

| Parametro | Valor | Historia | Config Key |
|-----------|-------|----------|------------|
| Tolerancia | **1%** | Era 0.15% (demasiado restrictivo) | `tolerance` |
| Min body % | 25% | Sin cambios | `min_body_pct` |
| Lookback | 5 velas | Sin cambios | `lookback` |

### Evolucion de la tolerancia

- **v1**: 0.15% → Casi nunca detectaba tweezers (lows deben ser practicamente identicos)
- **v2**: 1% → Balance entre precision y deteccion

## Por que es unico

El Tweezer Bottom es el **unico indicador de pure price action** en el sistema. Los demas dependen de osciladores matematicos (RSI, MACD, etc.). Esto le da un angulo completamente diferente:

| Otros indicadores | Tweezer Bottom |
|-------------------|---------------|
| Osciladores calculados | Observacion directa del precio |
| Momentum/tendencia | Soporte y demanda |
| "El calculo dice X" | "Los compradores actuaron aqui" |

## Filtro de dojis

Las velas doji (cuerpo muy pequeno) se excluyen porque no representan conviccion:

```
Body = |close - open|
Range = high - low
Body ratio = Body / Range

Si ratio < 25% → doji → se ignora
```

---

**Anterior:** [Divergence MACD](03-Indicadores-Divergence-MACD) | **Siguiente:** [Swing Low](03-Indicadores-Swing-Low) | **Indice:** [Home](Home)
