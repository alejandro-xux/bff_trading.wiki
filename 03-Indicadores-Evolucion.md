# Indicadores - Evolucion

Historial de como los indicadores del sistema BFF fueron agregados incrementalmente.

## Timeline

```
v1 (5 indicadores)     v2 (6 indicadores)     v3 (9 indicadores)
Score: 0-15            Score: 0-18            Score: 0-27
─────────────────────  ─────────────────────  ─────────────────────
1. Christmas Cross     1. Christmas Cross     1. Christmas Cross
2. StochRSI            2. StochRSI            2. StochRSI
3. MACD                3. MACD                3. MACD
4. DMI Cross           4. DMI Cross           4. DMI Cross
5. DMI Trigger         5. DMI Trigger         5. DMI Trigger
                       6. Bollinger Bottom    6. Bollinger Bottom
                                              7. Div. StochRSI
                                              8. Div. MACD
                                              9. Tweezer Bottom
```

---

## v1: Los 5 originales (Score 0-15)

Los primeros 5 indicadores cubrian 3 categorias:

| # | Indicador | Categoria |
|---|-----------|-----------|
| 1 | Christmas Cross | Inicio tendencia |
| 2 | StochRSI | Sobreventa |
| 3 | MACD | Emergencia tendencia |
| 4 | DMI Cross | Emergencia tendencia |
| 5 | DMI Trigger | Emergencia tendencia |

**Scoring:** 5 indicadores x 3 timeframes (233m, 1D, 3D) = 15 puntos max

**Confianza:** HIGH >= 12, MEDIUM >= 9, LOW >= 6

**Limitacion:** Solo detectan cruces y momentum. Sin deteccion de sobreventa extrema, divergencias, ni price action.

**Doc:** `docs/PROCESS.md` (aun referencia esta version)

---

## v2: Bollinger Bottom (Score 0-18)

Se agrego el indicador #6 para cubrir una nueva categoria: **sobreventa extrema**.

| Cambio | Detalle |
|--------|---------|
| Nuevo indicador | Bollinger Bottom (body toca banda inferior) |
| Nueva categoria | Sobreventa/Reversion a la media |
| Score max | 15 → 18 |
| Archivos nuevos | `indicators/bollinger.py` |
| Archivos modificados | 10 (settings, sli_analyzer, calculations, bar_cache, scanner, 5 frontend) |
| DB migration | `ALTER TABLE scan_results ADD COLUMN ind_bollinger_bottom INTEGER DEFAULT 0` |

**Confianza recalibrada:** HIGH >= 14, MEDIUM >= 11, LOW >= 7

**Analisis:** `docs/analisis-bottom-bollinger.md`
**Plan:** `docs/plan-bottom-bollinger.md`

---

## v3: Divergencias + Tweezer (Score 0-27)

Se agregaron 3 indicadores para completar las 5 categorias de cobertura.

| Cambio | Detalle |
|--------|---------|
| Nuevos indicadores | Div. StochRSI, Div. MACD, Tweezer Bottom |
| Nuevas categorias | Divergencia, Price Action |
| Score max | 18 → 27 |
| Archivos nuevos | 4 (`swing.py`, `divergence_srsi.py`, `divergence_macd.py`, `tweezer.py`) |
| Archivos modificados | 9 |
| DB migration | 9 columnas nuevas (3 SLI + 3 MTF 1D + 3 MTF 3D) |

**Confianza recalibrada:** HIGH >= 21, MEDIUM >= 16, LOW >= 10

**Analisis:** `docs/analisis-divergencias-tweezer.md`
**Plan:** `docs/plan-divergencias-tweezer.md`

### Mapa de cobertura completo (v3)

```
+-----------------------------+-------------------------------------------+
| Categoria                   | Indicadores                               |
+-----------------------------+-------------------------------------------+
| Inicio de tendencia         | Christmas Cross                           |
| Emergencia de tendencia     | MACD, DMI Cross, DMI Trigger              |
| Sobreventa / Reversion      | StochRSI, Bollinger Bottom                |
| Divergencia (NUEVO)         | Div. StochRSI, Div. MACD                  |
| Price Action (NUEVO)        | Tweezer Bottom                            |
+-----------------------------+-------------------------------------------+
```

---

## Evolucion de thresholds de confianza

| Nivel | v1 (0-15) | v2 (0-18) | v3 (0-27) | Porcentaje |
|-------|-----------|-----------|-----------|------------|
| ALTA | >= 12 | >= 14 | >= 21 | ~78% |
| MEDIA | >= 9 | >= 11 | >= 16 | ~59% |
| BAJA | >= 6 | >= 7 | >= 10 | ~37% |
| MINIMA | < 6 | < 7 | < 10 | < 37% |

Los thresholds se mantienen proporcionales al score maximo en cada version.

## Evolucion de columnas en DB

| Version | Columnas SLI | Columnas MTF | Total |
|---------|-------------|-------------|-------|
| v1 | 5 | 10 | 15 |
| v2 | 6 (+1) | 12 (+2) | 18 |
| v3 | 9 (+3) | 18 (+6) | 27 |

Las columnas se agregan automaticamente via **auto-migration** en `db/bar_cache.py`.

---

## Futuro (pendiente)

Indicadores mencionados en los docs de analisis pero aun no implementados:

| Indicador | Tipo | Estado |
|-----------|------|--------|
| 10 Fibonacci EMAs | Tendencia | Pendiente |
| Patrones bearish (Tweezer Top, etc.) | SHORT | Requiere estrategia SHORT |
| Bollinger Top | SHORT | Requiere estrategia SHORT |
| Index validation (SPY/QQQ/IWM) | Filtro macro | Backlog |

---

**Anterior:** [Swing Low](03-Indicadores-Swing-Low) | **Indice:** [Home](Home)
