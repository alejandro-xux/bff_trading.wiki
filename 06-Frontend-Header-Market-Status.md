# Header & Market Status

| Campo | Valor |
|-------|-------|
| **Archivo** | `components/Header.tsx` |
| **Actualizacion** | Market status cada 30 segundos |

## Layout del Header

### Desktop

```
┌────────────────────────────────────────────────────────────────┐
│ [Logo] | Modo: PAPER     Mercado abierto ● Cierra en 2h 35m │ [Avatar]
│                          ⚠ Vie 3 Abr Good Friday (cerrado)   │
├────────────────────────────────────────────────────────────────┤
│ [SLI 233m] [Cierre] [Manual]                                  │
│ Corte: 2026-02-16 13:25 · Vela 233m cerrada (09:30→13:22 ET)│
└────────────────────────────────────────────────────────────────┘
```

### Mobile

```
┌───────────────────────────────────────────┐
│ [Logo]     Abierto ● Cierra en 2h [Avatar]│
│            ⚠ Good Friday                  │
├───────────────────────────────────────────┤
│ [SLI 233m] [Cierre] [Manual]              │
│ Corte: 2026-02-16 13:25                   │
└───────────────────────────────────────────┘
```

## Market Status Hook

```typescript
function useMarketStatus() {
  const [status, setStatus] = useState(() => getMarketStatus())

  useEffect(() => {
    const id = setInterval(() => setStatus(getMarketStatus()), 30_000)
    return () => clearInterval(id)
  }, [])

  return status  // { open: boolean, label: string }
}
```

### Logica de getMarketStatus()

Calcula el estado del mercado basado en la hora ET:

```
Dia de semana, 09:30-16:00 ET → "Mercado abierto" (● verde pulsante)
                                 "Cierra en Xh Ym"

Dia de semana, < 09:30 ET     → "Mercado cerrado" (● rojo)
                                 "Abre en Xh Ym"

Dia de semana, > 16:00 ET     → "Mercado cerrado"
                                 "Abre en Xh Ym" (calcula al dia siguiente)

Sabado/Domingo                → "Mercado cerrado"
                                 "Abre en Xh Ym" (calcula al lunes)
```

## Market Alerts

Muestra holidays y early closes proximos (de `GET /api/market-alerts`):

```typescript
// Formato: "Lun 19 Ene MLK Day (cerrado)"
//          "Hoy Presidents' Day (cerrado)"  ← resaltado en naranja
//          "Vie 3 Abr early close 13:00"
```

**Regla:** Si el evento es hoy, se muestra como "Hoy" con color `text-orange-400`.

## Avatar Menu

Dropdown al hacer click en la foto de perfil de Google:

```
┌──────────────────────────────┐
│ [Foto] Nombre Usuario        │
│         email@gmail.com       │
├──────────────────────────────┤
│ 🔍 Full Market Scan          │
│ 💰 AWS Costs                 │
├──────────────────────────────┤
│ 🚪 Cerrar sesion (rojo)      │
└──────────────────────────────┘
```

- **Full Market Scan**: Disabled si hay scan en progreso
- **AWS Costs**: Abre AwsCostsModal
- **Cerrar sesion**: Limpia token y recarga

### Click outside to close

```typescript
useEffect(() => {
  function handleClickOutside(e: MouseEvent) {
    if (!desktopMenuRef.current?.contains(target)
        && !mobileMenuRef.current?.contains(target)) {
      setMenuOpen(false)
    }
  }
  document.addEventListener('mousedown', handleClickOutside)
  return () => document.removeEventListener('mousedown', handleClickOutside)
}, [])
```

## Scan Type Tabs

Tabs para filtrar resultados por tipo de scan:

```typescript
const DESCRIPTIONS = {
  sli_233m:   'Vela 233m cerrada (09:30→13:22 ET)',
  full_close: 'Cierre diario (16:00 ET)',
  manual:     'Scan manual completo',
}
```

Tab activo: `bg-indigo-600 text-white`
Tab inactivo: `bg-gray-800 text-gray-400`

Debajo de los tabs se muestra:
- **Corte**: Fecha/hora del ultimo scan de ese tipo
- **Descripcion**: Solo en desktop

---

**Anterior:** [Scan Progress](06-Frontend-Scan-Progress) | **Siguiente:** [Modales](06-Frontend-Modales) | **Indice:** [Home](Home)
