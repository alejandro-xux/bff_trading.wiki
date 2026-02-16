# Modales y Tooltips

| Componente | Archivo | Trigger |
|------------|---------|---------|
| MtfModal | `components/MtfModal.tsx` | Click en score MTF |
| ConfidenceTooltip | `components/ConfidenceTooltip.tsx` | Click en nivel Confianza |
| AwsCostsModal | `components/AwsCostsModal.tsx` | Avatar menu → AWS Costs |

## MtfModal

Popover posicionado debajo del elemento clickeado. Muestra el desglose de los 9 indicadores en 1D y 3D:

```
┌───────────────────────────────────────┐
│ MTF Detail — AAPL                  ✕  │
├───────────────────────────────────────┤
│ Indicator        │  1D (4/9)  │ 3D (3/9) │
├──────────────────┼────────────┼──────────┤
│ Christmas Cross  │     ✓      │     ✗    │
│ StochRSI         │     ✗      │     ✓    │
│ MACD             │     ✓      │     ✓    │
│ DMI Cross        │     ✓      │     ✗    │
│ DMI Trigger      │     ✓      │     ✗    │
│ Bollinger Bottom │     ✗      │     ✗    │
│ Div. StochRSI    │     ✗      │     ✓    │
│ Div. MACD        │     ✗      │     ✗    │
│ Tweezer Bottom   │     ✗      │     ✗    │
├───────────────────────────────────────┤
│            Total: 7/18                │
└───────────────────────────────────────┘
```

### Posicionamiento

```typescript
if (anchor) {
  const rect = anchor.getBoundingClientRect()
  const popoverWidth = 280
  let left = rect.left + rect.width / 2 - popoverWidth / 2
  // Keep within viewport
  if (left < 8) left = 8
  if (left + popoverWidth > window.innerWidth - 8)
    left = window.innerWidth - 8 - popoverWidth
  style.position = 'fixed'
  style.top = rect.bottom + 6
  style.left = left
}
```

## ConfidenceTooltip

Popover que muestra el breakdown del score y el position sizing:

```
┌──────────────────────────────┐
│ Confianza — AAPL          ✕  │
├──────────────────────────────┤
│ SLI (233m)           5/9     │
│ MTF (1D+3D)          8/18    │
│ ─────────────────────────    │
│ Total       13/27 (48%)      │
│ ████████████░░░░░░░░░░░░░    │
│                              │
│   ALTA (≥21)     Pos: 100%   │
│   MEDIA (≥16)    Pos: 62.5%  │
│ ▶ BAJA (≥10)     Pos: 37.5%  │ ← Nivel actual resaltado
│   MINIMA (<10)   Pos: 25%    │
└──────────────────────────────┘
```

### Colores por nivel

```typescript
const THRESHOLDS = [
  { min: 21, level: 'ALTA',   size: '100%',  color: 'text-green-400' },
  { min: 16, level: 'MEDIA',  size: '62.5%', color: 'text-yellow-400' },
  { min: 10, level: 'BAJA',   size: '37.5%', color: 'text-orange-400' },
  { min: 0,  level: 'MINIMA', size: '25%',   color: 'text-red-400' },
]
```

### Progress bar color

```typescript
total_score >= 21 → 'bg-green-400'
total_score >= 16 → 'bg-yellow-400'
total_score >= 10 → 'bg-orange-400'
else              → 'bg-red-400'
```

## AwsCostsModal

Modal fullscreen (overlay) que muestra costos de infraestructura AWS:

```
┌─────────────────────────────────────────────────┐
│ AWS Infrastructure Costs                     ✕  │
│ Project: xtrading                               │
├─────────────────────────────────────────────────┤
│ [✓ Within Free Tier] [ℹ 366 EC2 hours left]    │
│                                                 │
│ ┌─────────┐ ┌──────────┐ ┌────────┐ ┌────────┐ │
│ │Mes Actual│ │Proyeccion│ │Prom.   │ │Free    │ │
│ │ $0.00   │ │ $0.00    │ │Diario  │ │Tier    │ │
│ │         │ │ Fin mes  │ │ $0.00  │ │Activo  │ │
│ └─────────┘ └──────────┘ └────────┘ └────────┘ │
│                                                 │
│ Uso del Free Tier                               │
│ EC2 (t3.micro)  [████████░░░] 384/750h   51.2% │
│ EBS Storage     [██████████░░]  20/30GB   67%  │
│ Data Transfer   [░░░░░░░░░░░░]   0/100GB   0% │
│ Elastic IP      [████████████]  1/1     100%   │
│                                                 │
│ Por Servicio                                    │
│ Amazon EC2              $2.50                   │
│ Amazon EBS              $0.80                   │
│                                                 │
│ Ultimos Dias                                    │
│ ▌▌▌▌▌▌▌▌▌▌▌▌▌▌  (bar chart)                    │
│                                                 │
│      Ultima actualizacion: 16/2/2026 10:30      │
└─────────────────────────────────────────────────┘
```

### Sub-componentes

| Componente | Uso |
|------------|-----|
| `AlertBadge` | Badges de alerta (success, info, warning, error) |
| `ProgressBar` | Barras de uso del Free Tier (verde/amarillo/rojo) |
| `CostCard` | Cards de resumen (mes actual, proyeccion, etc.) |

### Carga de datos

```typescript
useEffect(() => {
  async function fetchCosts() {
    const res = await fetch('/api/aws/costs?project=xtrading', {
      headers: { Authorization: `Bearer ${token}` },
    })
    setData(await res.json())
  }
  fetchCosts()
}, [token])
```

## Patron compartido: Click outside to close

Los 3 modales usan el mismo patron:

```typescript
useEffect(() => {
  function handleClick(e: MouseEvent) {
    if (ref.current && !ref.current.contains(e.target as Node)) {
      onClose()
    }
  }
  document.addEventListener('mousedown', handleClick)
  return () => document.removeEventListener('mousedown', handleClick)
}, [onClose])
```

---

**Anterior:** [Header & Market Status](06-Frontend-Header-Market-Status) | **Siguiente:** [Login Page](06-Frontend-Login-Page) | **Indice:** [Home](Home)
