# Componentes Legacy

Componentes que fueron reemplazados pero siguen en el codebase.

## KpiCards (reemplazado)

| Campo | Valor |
|-------|-------|
| **Archivo** | `components/KpiCards.tsx` |
| **Reemplazado por** | `PipelineSignals.tsx` |
| **Estado** | No usado en App.tsx |

### Que hacia

Mostraba 4 tarjetas KPI con los conteos de senales:

```
┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐
│  BUY    │ │WATCHLIST│ │  WAIT   │ │  SKIP   │
│    5    │ │   84    │ │  1,200  │ │   234   │
└─────────┘ └─────────┘ └─────────┘ └─────────┘
```

### Por que se reemplazo

Se unifico con el funnel del pipeline en `PipelineSignals` para mostrar la misma informacion de forma mas visual y compacta, integrando ademas el progreso del scan.

## FunnelChart (reemplazado)

| Campo | Valor |
|-------|-------|
| **Archivo** | `components/FunnelChart.tsx` |
| **Reemplazado por** | `PipelineSignals.tsx` |
| **Estado** | No usado en App.tsx |

### Que hacia

Mostraba el funnel como un grafico de barras verticales:

```
 11,234  Universo    ████████████████████████████████
  2,456  Pre-filtro  ████████████████
  1,523  Volatilidad ██████████
     89  Analisis    ██
```

### Por que se reemplazo

`PipelineSignals` combina el funnel + senales + progreso del scan en un solo componente horizontal mas compacto.

## ActionButtons (parcialmente legacy)

| Campo | Valor |
|-------|-------|
| **Archivo** | `components/ActionButtons.tsx` |
| **Estado** | Funcionalidad movida al Avatar menu en Header |

### Que hacia

Botones standalone para acciones:
- "Full Market Scan"
- Posiblemente otros botones de accion

### Cambio

Las acciones se movieron al dropdown menu del avatar en el Header para un diseno mas limpio.

## CacheStats (activo)

| Campo | Valor |
|-------|-------|
| **Archivo** | `components/CacheStats.tsx` |
| **Estado** | **Activo** (no es legacy) |

Muestra 5 metricas del sistema en una fila:

```
┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌──────────────┐
│ 1,234,567    │ │    892       │ │  11,234      │ │   4,567      │ │   45.2 MB    │
│Bars cacheados│ │Simbolos en DB│ │   Assets     │ │Scan Results  │ │ Tamano DB    │
└──────────────┘ └──────────────┘ └──────────────┘ └──────────────┘ └──────────────┘
```

Datos del endpoint `GET /api/stats`.

---

**Anterior:** [Login Page](06-Frontend-Login-Page) | **Indice:** [Home](Home)
