# Scan Progress + Pipeline Signals

| Campo | Valor |
|-------|-------|
| **Archivos** | `components/PipelineSignals.tsx`, `components/ScanProgress.tsx` |
| **Protocolo** | SSE via `api/client.ts` → `subscribeScanProgress()` |

## PipelineSignals

Componente unificado que muestra el funnel del pipeline y las senales. Tiene 2 modos:

### Modo normal (post-scan)

```
┌──────────────────────────────────────────────────────────────┐
│ PIPELINE + SEÑALES                          Duracion: 12 min │
│                                                              │
│ [11,234] → [2,456] → [1,523] → [89]  →  [5 BUY] [84 WATCH]│
│ UNIVERSO   PREFILT   VOLAT    ANALISIS                       │
└──────────────────────────────────────────────────────────────┘
```

### Modo scan (durante scan)

```
┌────────────────────────────┬────────────────────────────────┐
│ PIPELINE + SEÑALES         │ Scan en Progreso               │
│                            │                                │
│ [11,234] → [2,456] →      │ ● Fase 0: Universo            │
│ → [1,523] → [89]          │ ● Fase 1: Pre-filtro          │
│ → [5 BUY] [84 WATCH]      │ ◉ Fase 2: Volatilidad  350/1523│
│                            │ ○ Fase 3-5: Analisis BFF      │
│                            │                                │
│                            │ Fase 2: Volatilidad    23%    │
│                            │ ████████░░░░░░░░░░░░░░░       │
└────────────────────────────┴────────────────────────────────┘
```

### Pipeline Steps

```typescript
const PIPELINE_STEPS = [
  { key: 'universe',  label: 'UNIVERSO', color: 'bg-indigo-600' },
  { key: 'prefilter', label: 'PREFILT',  color: 'bg-violet-600' },
  { key: 'volatility',label: 'VOLAT',    color: 'bg-purple-500' },
  { key: 'analysis',  label: 'ANALISIS', color: 'bg-amber-500' },
]
```

### Signal Boxes

```typescript
<SignalBox label="BUY"   value={summary.BUY}       color="bg-green-600" />
<SignalBox label="WATCH"  value={summary.WATCHLIST}  color="bg-yellow-600" />
```

## ScanProgressPanel

Panel de progreso que muestra las fases del scan con indicadores visuales:

```typescript
const SCAN_STAGES = {
  starting:   { label: 'Iniciando...',          order: -1 },
  universe:   { label: 'Fase 0: Universo',      order: 0 },
  prefilter:  { label: 'Fase 1: Pre-filtro',    order: 1 },
  volatility: { label: 'Fase 2: Volatilidad',   order: 2 },
  analysis:   { label: 'Fase 3-5: Analisis BFF',order: 3 },
  done:       { label: 'Completado',            order: 4 },
}
```

Cada fase tiene un indicador:
- `bg-green-500` — Completada
- `bg-yellow-400 animate-pulse` — Activa
- `bg-gray-700` — Pendiente

### Barra de progreso

```typescript
const pct = status.total > 0
  ? Math.round((status.current / status.total) * 100)
  : 0
```

## SSE Subscription (client-side)

```typescript
// api/client.ts
export function subscribeScanProgress(
  onEvent: (status: ScanStatus) => void,
  onDone: () => void,
): () => void {
  function connect() {
    const token = localStorage.getItem(TOKEN_KEY)
    const url = `${BASE}/scan/progress?token=${encodeURIComponent(token)}`
    const es = new EventSource(url)

    es.onmessage = (e) => {
      const data: ScanStatus = JSON.parse(e.data)
      onEvent(data)
      if (!data.running) {
        es.close()
        onDone()
      }
    }

    es.onerror = () => {
      es.close()
      // Reconexion: verificar si scan sigue corriendo
      get('/scan/status').then((status) => {
        if (status.running) {
          setTimeout(connect, 3000)  // Reintentar en 3s
        } else {
          onDone()
        }
      })
    }
  }

  connect()
  return () => { cancelled = true }  // Cleanup function
}
```

## Responsive

| Viewport | Layout |
|----------|--------|
| Desktop (`md:`) | Pipeline horizontal + Progress al lado |
| Mobile | Pipeline en grid 4 columnas + Progress encima |

---

**Anterior:** [Tablas](06-Frontend-Tablas) | **Siguiente:** [Header & Market Status](06-Frontend-Header-Market-Status) | **Indice:** [Home](Home)
