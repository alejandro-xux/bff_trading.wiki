# Indicador: DMI (Cross + Trigger)

| Campo | Valor |
|-------|-------|
| **Categoria** | Emergencia de tendencia |
| **Archivo** | `indicators/dmi.py` |
| **Input** | high, low, close |
| **Output** | 2 booleans (cross + trigger) |
| **Cuenta como** | 2 indicadores separados en SLI |

## Que detecta

El DMI (Directional Movement Index) tiene **dos senales independientes** que cuentan por separado en el score:

### 1. DMI Cross (+DI cruza -DI)

Cuando la fuerza alcista (+DI) supera la fuerza bajista (-DI).

```python
crossover = (plus_di.iloc[-2] <= minus_di.iloc[-2]) and \
            (plus_di.iloc[-1] > minus_di.iloc[-1])
```

### 2. DMI Trigger (+DI cruza nivel 10)

Cuando la fuerza alcista supera un umbral minimo de activacion.

```python
trigger = (plus_di.iloc[-2] <= 10) and \
          (plus_di.iloc[-1] > 10)
```

## Concepto

```
ADX(high, low, close, length) → retorna:
  +DI (Directional Movement Positive)  = fuerza compradora
  -DI (Directional Movement Negative)  = fuerza vendedora
  ADX (Average Directional Index)      = fuerza de la tendencia
```

## Parametros

| Parametro | Valor | Standard | Config Key |
|-----------|-------|----------|------------|
| Length | **5** | 14 | `length` |
| Method | Wilders | Wilders | `method` |
| Trigger level | **10** | - | `trigger_level` |

El periodo de **5** (vs standard 14) hace el DMI muy **reactivo**, detectando cambios de direccion rapido. El trigger level de 10 es bajo, capturando el inicio temprano del momentum.

## Diagrama

```
DI
  ^
  |         +DI
  |        / \
  |       /   \      +DI
  |      /     \    /
  |  ---X1------\--X2---  Trigger Level = 10
  |    /  -DI    \/
  |   /    \    / \
  |  / X←Cross /   \
  | /       \/
  +--/------/-----------> Tiempo
  |
  X1 = DMI Trigger (+DI cruza 10)
  X  = DMI Cross (+DI cruza -DI)
```

## Por que 2 senales separadas?

- **DMI Cross**: Confirma que los compradores dominan sobre los vendedores
- **DMI Trigger**: Confirma que la fuerza compradora tiene un minimo de intensidad

Pueden activarse de forma **independiente**, y ambas cuentan en el score SLI. Esto da al DMI un peso mayor en la confluencia (2 de 9 puntos posibles).

## Calculo via pandas_ta

```python
dmi = ta.adx(high, low, close, length=5)
plus_di  = dmi['DMP_5']   # +DI
minus_di = dmi['DMN_5']   # -DI
# ADX no se usa directamente en la deteccion
```

---

**Anterior:** [MACD](03-Indicadores-MACD) | **Siguiente:** [Bollinger Bottom](03-Indicadores-Bollinger-Bottom) | **Indice:** [Home](Home)
