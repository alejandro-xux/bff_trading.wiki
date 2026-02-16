# Position Sizing

| Campo | Valor |
|-------|-------|
| **Archivo** | `utils/calculations.py` |
| **Configuracion adicional** | `config/settings.py` (env vars) |
| **Estrategia** | Proporcional al nivel de confianza |

## Modelo de Position Sizing

El sistema usa un modelo escalonado donde el **nivel de confianza determina el porcentaje del capital** asignado a la posicion:

| Nivel | Position Size | Logica |
|-------|--------------|--------|
| **ALTA** | 100% | Maxima confianza → posicion completa |
| **MEDIA** | 62.5% | Confianza moderada → ~5/8 de posicion |
| **BAJA** | 37.5% | Poca confianza → ~3/8 de posicion |
| **MINIMA** | 25% | Minima confianza → 1/4 de posicion |

### Interpretacion

El `position_size` es un **multiplicador** (0.0 a 1.0) que se aplica sobre el tamano maximo de posicion configurado:

```
Capital por operacion = MAX_POSITION_SIZE × position_size × Capital total

Ejemplo con $100,000 y MAX_POSITION_SIZE = 10%:
  Max por posicion = $100,000 × 10% = $10,000

  ALTA:   $10,000 × 1.000 = $10,000
  MEDIA:  $10,000 × 0.625 = $6,250
  BAJA:   $10,000 × 0.375 = $3,750
  MINIMA: $10,000 × 0.250 = $2,500
```

## Limites de riesgo

Ademas del position sizing, existen limites de riesgo configurables via variables de entorno:

```python
# config/settings.py
MAX_POSITION_SIZE = float(os.getenv('MAX_POSITION_SIZE', '0.1'))   # 10%
MAX_DAILY_LOSS = float(os.getenv('MAX_DAILY_LOSS', '0.02'))        # 2%
MAX_POSITIONS = int(os.getenv('MAX_POSITIONS', '5'))                # 5
```

| Parametro | Default | Descripcion |
|-----------|---------|-------------|
| `MAX_POSITION_SIZE` | 10% | Maximo % del capital por posicion |
| `MAX_DAILY_LOSS` | 2% | Perdida maxima diaria antes de detener trading |
| `MAX_POSITIONS` | 5 | Maximo de posiciones simultaneas |

### Configuracion consolidada

```python
BFF_CONFIG = {
    'risk': {
        'max_position_size': MAX_POSITION_SIZE,  # 0.1
        'max_daily_loss': MAX_DAILY_LOSS,        # 0.02
        'max_positions': MAX_POSITIONS            # 5
    }
}
```

## Diagrama de decision

```
Senal BUY generada
       │
       v
┌─────────────────┐
│ Score total: 18  │
│ Nivel: MEDIA     │
│ Size: 62.5%      │
└────────┬────────┘
         │
         v
┌─────────────────────────────────┐
│ Posiciones abiertas < MAX (5)?  │──NO──→ No abrir posicion
└────────┬────────────────────────┘
         │ SI
         v
┌─────────────────────────────────┐
│ Perdida diaria < MAX (2%)?      │──NO──→ No abrir posicion
└────────┬────────────────────────┘
         │ SI
         v
┌─────────────────────────────────┐
│ Capital × 10% × 62.5% = Size   │
│ $100K × 0.1 × 0.625 = $6,250   │
└────────┬────────────────────────┘
         │
         v
    Abrir posicion de $6,250
```

## Retorno del calculo

La funcion `calcular_confianza()` retorna un diccionario con toda la informacion:

```python
{
    'total_score': 18,        # Score absoluto
    'confidence_pct': 66.7,   # Porcentaje del maximo
    'level': 'MEDIA',         # Nivel textual
    'position_size': 0.625    # Multiplicador de posicion
}
```

Este diccionario se almacena en `scan_results` y se muestra en:
- **Frontend**: Tabla de resultados (columna Confianza)
- **Telegram**: Notificacion de senales BUY
- **Logs**: Resumen del scan

---

**Anterior:** [Niveles de Confianza](04-Scoring-Niveles-de-Confianza) | **Siguiente:** [Optimizacion SLI Skip](04-Scoring-Optimizacion-SLI-Skip) | **Indice:** [Home](Home)
