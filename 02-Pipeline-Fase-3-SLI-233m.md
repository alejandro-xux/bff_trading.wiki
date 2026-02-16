# Pipeline - Fase 3: SLI 233m

## Proposito

**SLI (Strong Line Information)** evalua 9 indicadores tecnicos simultaneamente en el timeframe custom de 233 minutos. Busca **confluencia**: multiples indicadores confirmando una senal bullish al mismo tiempo.

## Por que 233 minutos?

El timeframe de 233m es una convencional del sistema BFF (originado en TradingView):

```
Sesion RTH: 09:30 - 16:00 ET = 390 minutos

Vela 1: 09:30 → 13:22 ET (233 minutos)  ← Sesion de manana + inicio tarde
Vela 2: 13:23 → 16:00 ET (157 minutos)  ← Resto de la tarde
```

- Se construye desde barras de **1 minuto** (no existe como timeframe nativo en Alpaca)
- El scan `sli_233m` (1:25 PM ET) usa solo la Vela 1 cerrada (`closed_only=True`)
- El scan `full_close` (4:05 PM ET) usa ambas velas

## Los 9 Indicadores

| # | Indicador | Categoria | Que detecta |
|---|-----------|-----------|-------------|
| 1 | [Christmas Cross](03-Indicadores-Christmas-Cross) | Inicio de tendencia | SMA(2) cruza SMA(3) con offset |
| 2 | [Stochastic RSI](03-Indicadores-Stoch-RSI) | Sobreventa | %K cruza arriba de %D |
| 3 | [MACD](03-Indicadores-MACD) | Emergencia de tendencia | MACD cruza arriba de Signal |
| 4 | [DMI Cross](03-Indicadores-DMI) | Emergencia de tendencia | +DI cruza arriba de -DI |
| 5 | [DMI Trigger](03-Indicadores-DMI) | Emergencia de tendencia | +DI cruza arriba de 10 |
| 6 | [Bollinger Bottom](03-Indicadores-Bollinger-Bottom) | Sobreventa/Reversion | Body toca banda inferior |
| 7 | [Divergence StochRSI](03-Indicadores-Divergence-StochRSI) | Divergencia | Price LL + StochRSI HL |
| 8 | [Divergence MACD](03-Indicadores-Divergence-MACD) | Divergencia | Price LL + MACD Hist HL |
| 9 | [Tweezer Bottom](03-Indicadores-Tweezer-Bottom) | Price Action | 2 velas con lows iguales |

### Mapa de cobertura (5 categorias)

```
Inicio de tendencia:    Christmas Cross
Emergencia de tendencia: MACD, DMI Cross, DMI Trigger
Sobreventa/Reversion:   StochRSI, Bollinger Bottom
Divergencia:            Div. StochRSI, Div. MACD
Price Action:           Tweezer Bottom
```

## Scoring

Cada indicador es **binario** (activo = 1, inactivo = 0).

```
Score SLI = suma de los 9 indicadores = 0 a 9
```

### Threshold y senales

| Score SLI | Resultado | Accion |
|-----------|-----------|--------|
| 0 | WAIT | Sin indicadores, esperar |
| 1-2 | WATCHLIST | Algo se mueve, monitorear |
| **>= 3** | **Continua a MTF** | **Confluencia suficiente** |

El threshold de 3 significa que al menos 3 de las 5 categorias estan activas.

## Logica en codigo

```python
class SLIAnalyzer:
    def evaluate(self, df):
        signals = {
            'christmas_cross': christmas_cross.detect(df['close'], config),
            'stoch_rsi': stoch_rsi.detect(df['close'], config),
            'macd': macd.detect(df['close'], config),
            'dmi_cross': dmi.detect_cross(df['high'], df['low'], df['close'], config),
            'dmi_trigger': dmi.detect_trigger(df['high'], df['low'], df['close'], config),
            'bollinger_bottom': bollinger.detect_bottom(df['close'], df['open'], config),
            'div_bullish_srsi': divergence_srsi.detect_bullish(df['close'], df['low'], ...),
            'div_bullish_macd': divergence_macd.detect_bullish(df['close'], df['low'], ...),
            'tweezer_bottom': tweezer.detect_bottom(df['open'], df['high'], df['low'], df['close'], ...),
        }
        score = sum(signals.values())
        return {
            'score': score,        # 0-9
            'signals': signals,    # dict de booleans
            'valid': score >= 3    # threshold
        }
```

## Optimizacion clave

Si `SLI < 3`, el scanner **NO descarga** barras 1D y 3D para MTF. Esto ahorra ~60% de llamadas API porque la mayoria de simbolos tienen score bajo.

```python
sli_result = bff.sli_analyzer.evaluate(df_233m)
if not sli_result['valid']:
    # NO se hace fetch de 1D/3D → ahorra 2 API calls por simbolo
    signal = 'WAIT' if sli_result['score'] == 0 else 'WATCHLIST'
    return result  # Early exit
```

## Parametros de indicadores (config/settings.py)

```python
'sli': {
    'timeframe': '233m',
    'min_indicators': 3,
    'christmas_cross': {'sma_fast_period': 2, 'sma_slow_period': 3, 'sma_slow_offset': -3},
    'stoch_rsi': {'rsi_length': 13, 'stoch_length': 13, 'smooth_k': 5, 'smooth_d': 3},
    'macd': {'fast_length': 8, 'slow_length': 21, 'signal_length': 5},
    'dmi': {'length': 5, 'trigger_level': 10},
    'bollinger': {'length': 20, 'std': 2.0},
    'divergence': {'lookback': 25, 'swing_size': 3},
    'tweezer': {'tolerance': 0.01, 'min_body_pct': 0.25, 'lookback': 5},
}
```

## Archivos

- `core/sli_analyzer.py` → `SLIAnalyzer.evaluate()`
- `indicators/*.py` → Cada indicador individual
- `utils/timeframe_utils.py` → Construccion de velas 233m

---

**Anterior:** [Fase 2: Market Structure](02-Pipeline-Fase-2-Market-Structure) | **Siguiente:** [Fase 4-5: MTF](02-Pipeline-Fase-4-5-MTF) | **Indice:** [Home](Home)
