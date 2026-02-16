# Pipeline - Fase 2: Market Structure (Zig-Zag)

## Proposito

Determina la tendencia del mercado para cada accion usando el metodo **ICT/Smart Money Concepts** con un algoritmo de **Zig-Zag**.

Clasifica en: **BULL**, **BEAR**, o **RANGE**.

Se aplica en dos timeframes: **Weekly (1W)** y **Daily (1D)**.

## Algoritmo (5 pasos)

### Paso 1: Detectar Swing Points

Un **Swing High** es una vela cuyo `high` es mayor o igual que todas las velas vecinas en una ventana de N velas a cada lado.

Un **Swing Low** es una vela cuyo `low` es menor o igual que todas las velas vecinas.

```
Swing High (swing_len=3):
                    H
                   / \
                  /   \
              H-3  H-2  H-1  [H]  H+1  H+2  H+3
              todas las vecinas son menores → es Swing High

Swing Low (swing_len=3):
              L-3  L-2  L-1  [L]  L+1  L+2  L+3
                  \   /
                   \ /
                    L
              todas las vecinas son mayores → es Swing Low
```

**Config:** `swing_len=1` (1 vela a cada lado para mayor sensibilidad)

### Paso 2: Construir Zig-Zag alternante

Los swings deben alternar: H-L-H-L. Si hay dos Highs consecutivos, se queda el mas alto. Si hay dos Lows consecutivos, se queda el mas bajo.

```
Raw:   H  H  L  H  L  L  H
       ↓  ↓     ↓     ↓  ↓
ZZ:    [H max]  L  H  [L min]  H
       H --- L --- H --- L --- H    (alternante)
```

### Paso 3: Clasificar Swings

Cada swing se compara con el anterior del mismo tipo:

| Label | Significado | Condicion |
|-------|-------------|-----------|
| **HH** | Higher High | High actual > High anterior |
| **LH** | Lower High | High actual < High anterior |
| **HL** | Higher Low | Low actual > Low anterior |
| **LL** | Lower Low | Low actual < Low anterior |

```
Precio
  ^
  |     HH          Tendencia BULL: HH + HL
  |    /  \
  |   /    \  HH
  |  / HL   \/  \
  | /  /\   /    \
  |/  /  \ /  HL  \
  | HL    HL       \
  +-------------------> Tiempo
```

### Paso 4: Determinar Estado

Se evaluan los **ultimos 4 labels** clasificados:

| Estado | Condicion |
|--------|-----------|
| **BULL** | >= 3 labels bullish (HH o HL) |
| **BEAR** | >= 3 labels bearish (LL o LH) |
| **RANGE** | Empate sin desempate |

**Tie-breakers** (en orden):
1. Ultimos 2 labels (momentum reciente)
2. Posicion del precio actual vs punto medio del zig-zag
3. Si ningun tie-breaker resuelve → RANGE

### Paso 5: CHoCH (Change of Character)

**CHoCH** detecta cambios de tendencia via ruptura de niveles clave:

- En tendencia **BULL**: Cada HH crea un **Strong Low** (el low antes del HH)
- En tendencia **BEAR**: Cada LL crea un **Strong High** (el high antes del LL)

```
BULL → BEAR (CHoCH):
  Si el precio actual cae por debajo del Strong Low
  → La tendencia cambia a BEAR

BEAR → BULL (CHoCH):
  Si el precio actual sube por encima del Strong High
  → La tendencia cambia a BULL
```

## Configuracion

| Parametro | Weekly | Daily |
|-----------|--------|-------|
| Bars input | 52 (1 ano) | 100 |
| `swing_len` | 1 | 1 |
| Min bars requeridas | 3 (2*N+1) | 3 |

## Uso en el Scanner

```python
# Market structure (weekly + daily)
struct_1w = detect_structure(df_weekly, swing_len=1)
df_1d_struct = fetcher.get_daily(symbol)
struct_1d = detect_structure(df_1d_struct, swing_len=1)
```

El resultado se almacena en `scan_results.struct_1w` y `scan_results.struct_1d`.

## Impacto en Dashboard

La estructura de mercado se muestra en las tablas de senales como dos columnas:
- **W** (Weekly): BULL/BEAR/RANGE con color
- **D** (Daily): BULL/BEAR/RANGE con color

Colores: Verde = BULL, Rojo = BEAR, Gris = RANGE

## Estadisticas de clasificacion

Con `swing_len=1`:
- Weekly: ~20% RANGE (era 57% con `swing_len=3`)
- Daily: ~26% RANGE (era 59% con `swing_len=3`)

La reduccion de RANGE se logro bajando `swing_len` de 3 a 1, lo que detecta mas swings.

## Archivo

`core/market_structure.py` → `detect_structure(df, swing_len)`

---

**Anterior:** [Fase 1: Volatility](02-Pipeline-Fase-1-Volatility) | **Siguiente:** [Fase 3: SLI 233m](02-Pipeline-Fase-3-SLI-233m) | **Indice:** [Home](Home)
