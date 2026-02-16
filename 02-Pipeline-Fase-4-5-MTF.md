# Pipeline - Fase 4-5: Validacion Multi-Timeframe (MTF)

## Proposito

Confirma que las senales SLI del timeframe 233m tambien son visibles en timeframes superiores (1D y 3D). Esto filtra **falsos positivos** que solo aparecen en un timeframe corto.

## Concepto

> "Si un cruce bullish aparece en 233m pero no en 1D ni 3D, probablemente es ruido."

La validacion MTF aplica los **mismos 9 indicadores** del SLI a barras diarias (1D) y de 3 dias (3D).

## Solo se ejecuta si SLI >= 3

Esta fase solo se activa para simbolos que pasaron el threshold SLI. Esto es critico para la performance:

```
~1,500 simbolos pasan volatilidad
   → ~400 ejecutan SLI completo (threads paralelos)
      → ~100 tienen SLI >= 3 → solo estos hacen MTF
         → ~4 terminan como BUY
```

## Scoring MTF

```
MTF Score = score_1d + score_3d

score_1d: 0-9 (mismos 9 indicadores en barras diarias)
score_3d: 0-9 (mismos 9 indicadores en barras de 3 dias)
MTF total: 0-18
```

### Threshold

```
MTF total >= 3 → PASA (BUY posible)
MTF total < 3  → WAIT
```

El threshold de 3 es intencionalmente bajo para MTF porque:
- Los indicadores en timeframes superiores se mueven mas lento
- Una confirmacion parcial (ej: 2 en 1D + 1 en 3D) ya es significativa
- El SLI ya requirio >= 3, asi que el total sera >= 6

## Score Total (SLI + MTF)

```
Total = SLI (0-9) + MTF_1D (0-9) + MTF_3D (0-9) = 0 a 27
```

Este total determina el nivel de [Confianza](04-Scoring-Niveles-de-Confianza).

## Construccion del timeframe 3D

Las barras de 3 dias no existen nativamente en Alpaca. Se construyen agregando barras diarias:

```python
def resample_to_3d(df_daily):
    return df_daily.resample('3D').agg({
        'open': 'first',
        'high': 'max',
        'low': 'min',
        'close': 'last',
        'volume': 'sum'
    }).dropna()
```

## Logica en codigo

```python
class MTFValidator:
    def validate(self, df_1d, df_3d, sli_config):
        analyzer = SLIAnalyzer(sli_config)  # Reutiliza misma config

        result_1d = analyzer.evaluate(df_1d)
        result_3d = analyzer.evaluate(df_3d)

        total_score = result_1d['score'] + result_3d['score']

        return {
            'score_1d': result_1d['score'],
            'score_3d': result_3d['score'],
            'signals_1d': result_1d['signals'],   # 9 booleans
            'signals_3d': result_3d['signals'],    # 9 booleans
            'total_score': total_score,
            'valid': total_score >= 3
        }
```

## Signal Generator: decision final

El `BFFSignalGenerator` orquesta las 3 fases con early exit:

```python
def analyze(self, df_weekly, df_233m, df_1d, df_3d):
    # Fase 1: Volatilidad
    vol = self.volatility_filter.check(df_weekly)
    if not vol['passed']: return SKIP

    # Fase 2: SLI
    sli = self.sli_analyzer.evaluate(df_233m)
    if sli['score'] == 0: return WAIT
    if sli['score'] < 3:  return WATCHLIST

    # Fase 3: MTF (solo si SLI >= 3)
    mtf = self.mtf_validator.validate(df_1d, df_3d, config)
    if not mtf['valid']: return WAIT

    # BUY!
    total = sli['score'] + mtf['total_score']
    confidence = calcular_confianza(sli['score'], mtf['total_score'])
    return BUY with total_score and confidence
```

## Almacenamiento en DB

Los resultados MTF se guardan en `scan_results` con 18 columnas individuales:

| Timeframe | Columnas |
|-----------|----------|
| 1D | `mtf_xmas_1d`, `mtf_stoch_1d`, `mtf_macd_1d`, `mtf_dmi_cross_1d`, `mtf_dmi_trig_1d`, `mtf_boll_1d`, `mtf_div_srsi_1d`, `mtf_div_macd_1d`, `mtf_tweezer_1d` |
| 3D | `mtf_xmas_3d`, `mtf_stoch_3d`, `mtf_macd_3d`, `mtf_dmi_cross_3d`, `mtf_dmi_trig_3d`, `mtf_boll_3d`, `mtf_div_srsi_3d`, `mtf_div_macd_3d`, `mtf_tweezer_3d` |

## Dashboard: MTF Modal

Al hacer click en la columna MTF de una senal, se abre un **popup modal** que muestra los 9 indicadores desglosados por timeframe 1D y 3D.

Ver [Modales](06-Frontend-Modales) para mas detalle.

## Archivos

- `core/mtf_validator.py` → `MTFValidator.validate()`
- `core/signal_generator.py` → `BFFSignalGenerator.analyze()`
- `utils/timeframe_utils.py` → `resample_to_3d()`

---

**Anterior:** [Fase 3: SLI 233m](02-Pipeline-Fase-3-SLI-233m) | **Siguiente:** [RTH Coverage Filter](02-Pipeline-RTH-Coverage-Filter) | **Indice:** [Home](Home)
