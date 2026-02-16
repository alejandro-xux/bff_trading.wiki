# Sistema de Scoring

| Campo | Valor |
|-------|-------|
| **Archivo** | `utils/calculations.py` |
| **Rango** | 0-27 puntos |
| **Composicion** | SLI (0-9) + MTF 1D (0-9) + MTF 3D (0-9) |
| **Usado por** | `signal_generator.py`, `scanner.py`, frontend |

## Como se calcula

El score total es la **suma directa** de indicadores activos en 3 timeframes:

```
Total Score = SLI score + MTF 1D score + MTF 3D score
            = (0-9)     + (0-9)         + (0-9)
            = 0 a 27
```

### Desglose por componente

| Componente | Timeframe | Indicadores | Rango |
|------------|-----------|-------------|-------|
| SLI | 233m | 9 indicadores | 0-9 |
| MTF 1D | 1 Dia | 9 indicadores | 0-9 |
| MTF 3D | 3 Dias | 9 indicadores | 0-9 |

Cada indicador contribuye **1 punto** cuando esta activo (True) y **0** cuando no.

### Los 9 indicadores

```
1. Christmas Cross    (Inicio tendencia)
2. StochRSI           (Sobreventa)
3. MACD               (Emergencia tendencia)
4. DMI Cross          (Emergencia tendencia)
5. DMI Trigger        (Emergencia tendencia)
6. Bollinger Bottom   (Sobreventa extrema)
7. Div. StochRSI      (Divergencia)
8. Div. MACD          (Divergencia)
9. Tweezer Bottom     (Price Action)
```

## Flujo de calculo

```
           SLI (233m)                 MTF
    ┌─────────────────┐     ┌─────────────────────┐
    │ 9 indicadores   │     │ 1D: 9 indicadores   │
    │ Score: 0-9      │     │ Score: 0-9           │
    │                 │     │                      │
    │ >= 3 → valido   │     │ 3D: 9 indicadores   │
    │ < 3  → STOP     │     │ Score: 0-9           │
    └────────┬────────┘     │                      │
             │              │ Total MTF: 0-18      │
             │              │ >= 3 → valido         │
             v              └──────────┬───────────┘
        SLI valido?                    │
         NO → WAIT/WATCHLIST           │
         SI ───────────────────────────┤
                                       v
                              Total = SLI + MTF
                              Rango: 3 a 27
                                       │
                                       v
                              calcular_confianza()
```

## Implementacion

```python
# utils/calculations.py
MAX_SCORE = 27  # SLI(0-9) + MTF_1D(0-9) + MTF_3D(0-9)

def calcular_confianza(sli_score, mtf_score):
    total = sli_score + mtf_score
    confidence_pct = (total / MAX_SCORE) * 100

    if total >= 21:   level, position_size = 'ALTA',   1.0
    elif total >= 16:  level, position_size = 'MEDIA',  0.625
    elif total >= 10:  level, position_size = 'BAJA',   0.375
    else:              level, position_size = 'MINIMA', 0.25

    return {
        'total_score': total,
        'confidence_pct': round(confidence_pct, 1),
        'level': level,
        'position_size': position_size
    }
```

## Donde se usa el score

| Contexto | Uso |
|----------|-----|
| `signal_generator.py` | Calcula score total y confianza para senales BUY |
| `scanner.py` | Almacena en `scan_results` y muestra en resumen |
| Frontend (tabla) | Muestra score como `X/27` con color segun nivel |
| Telegram | Notifica score y nivel de confianza |

## Evolucion del scoring

| Version | Indicadores | Max Score |
|---------|-------------|-----------|
| v1 | 5 | 15 |
| v2 | 6 | 18 |
| v3 (actual) | 9 | 27 |

Ver [Evolucion](03-Indicadores-Evolucion) para detalle completo.

---

**Siguiente:** [Niveles de Confianza](04-Scoring-Niveles-de-Confianza) | **Indice:** [Home](Home)
