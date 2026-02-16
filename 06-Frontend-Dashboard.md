# Dashboard (App.tsx)

| Campo | Valor |
|-------|-------|
| **Archivo** | `frontend/src/App.tsx` |
| **Framework** | React 19 + TypeScript |
| **Styling** | TailwindCSS 4 |
| **Build** | Vite 7 |

## Proposito

Componente raiz del frontend. Maneja autenticacion, carga de datos, y orquesta el layout del dashboard.

## Flujo de renderizado

```
main.tsx
  └── GoogleOAuthProvider
        └── AuthProvider
              └── App
                    ├── authLoading? → Spinner
                    ├── !user?      → LoginPage
                    └── user        → Dashboard
```

## Estado del Dashboard

```typescript
const [summary, setSummary]           // {BUY: N, WATCHLIST: N, WAIT: N, SKIP: N}
const [scanDate, setScanDate]         // "2026-02-16 13:25"
const [mode, setMode]                 // "paper" | "live"
const [funnel, setFunnel]             // {universe, prefilter, volatility, buy, ...}
const [buys, setBuys]                 // Signal[] (senales BUY)
const [watchlist, setWatchlist]       // Signal[] (senales WATCHLIST)
const [stats, setStats]              // {bars, symbols_cached, assets, ...}
const [scanStatus, setScanStatus]     // {running, stage, current, total}
const [scanTypes, setScanTypes]       // [{scan_type, label, last_scan}]
const [activeScanType, setActiveScanType]  // "sli_233m" | "full_close" | "manual"
const [marketAlerts, setMarketAlerts] // [{date, type, name}]
const [showAwsCosts, setShowAwsCosts] // boolean (modal)
```

## Carga inicial de datos

Al montar, se ejecutan 3 cargas en paralelo:

```typescript
useEffect(() => {
  // 1. Market alerts (holidays, early closes)
  get('/market-alerts').then(setMarketAlerts)

  // 2. Scan types → determina scan activo → carga datos
  loadScanTypes().then((types) => {
    const initial = types[0]?.scan_type ?? null
    setActiveScanType(initial)
    loadData(initial)
  })

  // 3. Check if scan already running → subscribe SSE
  get('/scan/status').then((status) => {
    if (status.running) {
      setScanStatus(status)
      subscribeScanProgress(onEvent, onDone)
    }
  })
}, [])
```

### loadData(): 7 requests en paralelo

```typescript
const [sum, date, cfg, fun, b, wl, st] = await Promise.all([
  get('/summary'),        // Conteo de senales
  get('/scan-date'),      // Fecha ultimo scan
  get('/config'),         // Modo paper/live
  get('/funnel'),         // Datos del funnel
  get('/signals/buy'),    // Senales BUY
  get('/signals/watchlist'), // Senales WATCHLIST
  get('/stats'),          // Cache stats
])
```

## Layout del Dashboard

```
┌─────────────────────────────────────────────────┐
│ Header (logo, mode, market status, avatar menu) │
│ [Scan Type Tabs: SLI 233m | Cierre | Manual]    │
├─────────────────────────────────────────────────┤
│ PipelineSignals (funnel + BUY/WATCH counts)     │
│ [Durante scan: pipeline + progress side-by-side] │
├─────────────────────────────────────────────────┤
│ Senales BUY (BuyTable)                          │
├─────────────────────────────────────────────────┤
│ Top WATCHLIST (WatchlistTable)                   │
├─────────────────────────────────────────────────┤
│ Cache & Sistema (CacheStats)                     │
└─────────────────────────────────────────────────┘
```

## Flujo de scan manual

```typescript
onScan={() => {
  // 1. Set status inmediato (optimistic UI)
  setScanStatus({ running: true, stage: 'starting', current: 0, total: 0 })

  // 2. Trigger scan en backend
  post('/scan/run', { scan_type: 'manual' })

  // 3. Esperar 2s, luego subscribir a SSE
  setTimeout(() => {
    subscribeScanProgress(
      (s) => setScanStatus(s),     // Update progress
      () => {                       // On done
        setScanStatus(null)
        loadScanTypes().then(...)   // Recargar datos
      },
    )
  }, 2000)
}}
```

## API Client

```typescript
// api/client.ts
const BASE = '/api'

export async function get<T>(path: string): Promise<T> {
  const res = await fetch(`${BASE}${path}`, { headers: authHeaders() })
  handle401(res)  // Auto-logout si token expirado
  return res.json()
}

export async function post<T>(path: string, body: unknown): Promise<T> {
  const res = await fetch(`${BASE}${path}`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json', ...authHeaders() },
    body: JSON.stringify(body),
  })
  handle401(res)
  return res.json()
}
```

### Auto-logout en 401

```typescript
function handle401(res: Response) {
  if (res.status === 401) {
    localStorage.removeItem(TOKEN_KEY)
    window.location.reload()
  }
}
```

## Tema visual

- Background: `bg-gray-950` (casi negro)
- Texto: `text-white` base
- Cards: `bg-gray-800` con `border-gray-700`
- Accent: Indigo (`indigo-500`, `indigo-600`)
- Senales: Verde (BUY), Amarillo (WATCHLIST), Rojo (SKIP)

---

**Siguiente:** [Tablas](06-Frontend-Tablas) | **Indice:** [Home](Home)
