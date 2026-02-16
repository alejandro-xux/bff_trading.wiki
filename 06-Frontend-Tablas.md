# Tablas (BuyTable + WatchlistTable)

| Campo | Valor |
|-------|-------|
| **Archivos** | `components/BuyTable.tsx`, `components/WatchlistTable.tsx` |
| **Libreria** | TanStack Table v8 (`@tanstack/react-table`) |
| **Features** | Sorting, column groups, pagination (watchlist), search (watchlist) |

## Estructura de columnas

Ambas tablas comparten la misma estructura de columnas:

```
Symbol | Price | Confianza* | Estructura | SLI 233m (9 indicadores) | MTF | Total
                              W    D      Score Xmas StRSI MACD DMI× DMIt Boll DivS DivM Twz
```

*La columna Confianza solo aparece en BuyTable.

### Column Groups

Las columnas se agrupan visualmente con colores:

| Grupo | Columnas | Color |
|-------|----------|-------|
| Estructura de Mercado | W, D | Teal (`bg-teal-900/40`) |
| SLI 233 | Score + 9 indicadores | Indigo (`bg-indigo-900/40`) |

## BuyTable

| Feature | Detalle |
|---------|---------|
| Sorting | Click en header (▲/▼) |
| Links | Symbol abre TradingView |
| Confianza | Click abre ConfidenceTooltip |
| MTF | Click abre MtfModal |
| Empty state | "No hay senales BUY en el ultimo scan" |

### Columna Symbol

Cada simbolo tiene un link directo a TradingView:

```typescript
cell: (i) => (
  <span className="flex items-center gap-1.5">
    <a href={`https://www.tradingview.com/chart/b5tSxX6D/?symbol=${i.getValue()}`}
       target="_blank">
      <img src="https://www.tradingview.com/favicon.ico" />
    </a>
    <span className="font-medium text-green-400">{i.getValue()}</span>
  </span>
)
```

### Indicadores: Check / Cross

```typescript
function Check({ value }: { value: boolean }) {
  return value
    ? <span className="text-green-400 font-bold">✓</span>
    : <span className="text-gray-600">✗</span>
}
```

### Market Structure

```typescript
function Structure({ value }: { value: string }) {
  const color = value === 'BULL' ? 'text-green-400'
              : value === 'BEAR' ? 'text-red-400'
              : 'text-yellow-400'  // RANGE
  return <span className={`font-medium ${color}`}>{value}</span>
}
```

## WatchlistTable

Extiende BuyTable con features adicionales:

| Feature | Detalle |
|---------|---------|
| Search | Input "Buscar simbolo..." con global filter |
| Pagination | 50 items por pagina con navegacion |
| Sin Confianza | No muestra columna de confianza (no son BUY) |
| Symbol color | Amarillo (`text-yellow-300`) vs verde en BuyTable |

### Pagination

```typescript
const table = useReactTable({
  ...
  getPaginationRowModel: getPaginationRowModel(),
  getFilteredRowModel: getFilteredRowModel(),
  initialState: { pagination: { pageSize: 50 } },
})
```

```
Pagina 1 de 3 · 142 simbolos    [Anterior] [Siguiente]
```

### Search

```typescript
<input
  type="text"
  placeholder="Buscar simbolo..."
  value={globalFilter}
  onChange={(e) => setGlobalFilter(e.target.value)}
/>
```

## TanStack Table setup

```typescript
import {
  useReactTable,
  getCoreRowModel,
  getSortedRowModel,
  flexRender,
  createColumnHelper,
} from '@tanstack/react-table'

const col = createColumnHelper<Signal>()

const table = useReactTable({
  data: signals,
  columns,
  state: { sorting },
  onSortingChange: setSorting,
  getCoreRowModel: getCoreRowModel(),
  getSortedRowModel: getSortedRowModel(),
  meta: { onMtf, onConf },  // Callbacks para modales
})
```

## Popovers interactivos

Ambas tablas abren popovers al hacer click:

| Click | Componente | Info |
|-------|-----------|------|
| Confianza (BuyTable) | ConfidenceTooltip | Score breakdown, position size |
| MTF score | MtfModal | 9 indicadores x 2 timeframes |

Ver [Modales](06-Frontend-Modales) para detalle.

---

**Anterior:** [Dashboard](06-Frontend-Dashboard) | **Siguiente:** [Scan Progress](06-Frontend-Scan-Progress) | **Indice:** [Home](Home)
