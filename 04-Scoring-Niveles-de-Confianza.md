# Niveles de Confianza

| Campo | Valor |
|-------|-------|
| **Archivo** | `utils/calculations.py` |
| **Configuracion** | `BFF_CONFIG['scoring']` en `config/settings.py` |
| **Niveles** | ALTA, MEDIA, BAJA, MINIMA |

## Los 4 niveles

| Nivel | Score minimo | Porcentaje | Position Size | Significado |
|-------|-------------|------------|---------------|-------------|
| **ALTA** | >= 21 | >= 78% | 100% | Confluencia fuerte en multiples timeframes |
| **MEDIA** | >= 16 | >= 59% | 62.5% | Confluencia moderada, senal razonable |
| **BAJA** | >= 10 | >= 37% | 37.5% | Pocos indicadores alineados |
| **MINIMA** | < 10 | < 37% | 25% | Confluencia debil |

## Visualizacion

```
Score:  0    5    10   15   16   20   21   25   27
        |    |    |    |    |    |    |    |    |
        ├─────────┤    ├────┤    ├────┤    ├────┤
         MINIMA         BAJA     MEDIA     ALTA
         < 10          10-15    16-20     21-27
         25%           37.5%    62.5%     100%
```

## Como se determinan los thresholds

Los thresholds se mantienen **proporcionales** al score maximo:

```
ALTA   = ~78% del max → 0.78 × 27 ≈ 21
MEDIA  = ~59% del max → 0.59 × 27 ≈ 16
BAJA   = ~37% del max → 0.37 × 27 ≈ 10
```

Cuando se agregan indicadores (y el max sube), los thresholds se recalibran manteniendo estos porcentajes.

### Evolucion por version

| Nivel | v1 (max 15) | v2 (max 18) | v3 (max 27) |
|-------|-------------|-------------|-------------|
| ALTA | >= 12 | >= 14 | >= 21 |
| MEDIA | >= 9 | >= 11 | >= 16 |
| BAJA | >= 6 | >= 7 | >= 10 |
| MINIMA | < 6 | < 7 | < 10 |

## Configuracion

```python
# config/settings.py
BFF_CONFIG = {
    'scoring': {
        'max_score': 27,
        'confidence_high': 21,
        'confidence_medium': 16,
        'confidence_low': 10
    },
}
```

## Que nivel genera senal BUY?

**Todos los niveles** pueden generar BUY. El nivel de confianza NO determina si se genera la senal — eso lo determina el pipeline (SLI >= 3 y MTF >= 3). El nivel solo afecta el **position sizing**.

```
Pipeline: SLI >= 3 AND MTF >= 3 → BUY (con cualquier nivel)

Score  6 → BUY con confianza MINIMA (position 25%)
Score 12 → BUY con confianza BAJA   (position 37.5%)
Score 18 → BUY con confianza MEDIA  (position 62.5%)
Score 24 → BUY con confianza ALTA   (position 100%)
```

## Ejemplo real

```
Simbolo: AAPL

SLI 233m:
  Christmas Cross: 1    StochRSI: 1    MACD: 1
  DMI Cross: 1          DMI Trigger: 0  Bollinger: 0
  Div StochRSI: 0       Div MACD: 1    Tweezer: 0
  → SLI Score: 5/9 (valido, >= 3)

MTF 1D:
  Christmas Cross: 1    StochRSI: 0    MACD: 1
  DMI Cross: 1          DMI Trigger: 1  Bollinger: 0
  Div StochRSI: 0       Div MACD: 0    Tweezer: 0
  → 1D Score: 4/9

MTF 3D:
  Christmas Cross: 0    StochRSI: 1    MACD: 1
  DMI Cross: 1          DMI Trigger: 0  Bollinger: 1
  Div StochRSI: 0       Div MACD: 0    Tweezer: 0
  → 3D Score: 4/9

MTF Total: 8/18 (valido, >= 3)
Total Score: 5 + 8 = 13/27 (48.1%)
Nivel: BAJA
Position Size: 37.5%

→ Senal: BUY (confianza BAJA, 37.5% del capital disponible)
```

---

**Anterior:** [Sistema de Scoring](04-Scoring-Sistema-de-Scoring) | **Siguiente:** [Position Sizing](04-Scoring-Position-Sizing) | **Indice:** [Home](Home)
