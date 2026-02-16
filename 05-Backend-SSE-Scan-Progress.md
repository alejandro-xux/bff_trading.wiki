# SSE Scan Progress

| Campo | Valor |
|-------|-------|
| **Archivo** | `api/routes.py` (lineas 112-164) |
| **Endpoint** | `GET /api/scan/progress?token=<jwt>` |
| **Protocolo** | Server-Sent Events (SSE) |
| **Auth** | JWT via query parameter |
| **Intervalo** | 3 segundos |

## Por que SSE y no WebSocket?

SSE es mas simple para un caso **unidireccional** (servidor → cliente):
- No necesita handshake bidireccional
- Funciona sobre HTTP standard
- Reconexion automatica nativa del browser
- Suficiente para reportar progreso de scan

## Mecanismo

El progreso se comunica via un **archivo JSON intermediario** (`data/scan_status.json`):

```
Scanner (subprocess)                   API Server
┌────────────────┐              ┌──────────────────┐
│ scan_full_     │              │ _sse_generator()  │
│ market()       │──writes──→   │                   │──SSE──→  Browser
│                │   JSON       │ Lee JSON cada 3s  │
│ _write_status()│              │                   │
└────────────────┘              └──────────────────┘
      data/scan_status.json
```

**Razon:** El scan corre como **subprocess** separado (via `subprocess.Popen`), asi que no comparte memoria con el servidor FastAPI. El archivo JSON es el mecanismo IPC.

## Formato del status JSON

```json
{
  "running": true,
  "stage": "analysis",
  "current": 350,
  "total": 1500
}
```

### Stages

| Stage | Descripcion |
|-------|-------------|
| `starting` | Esperando que el scan inicie |
| `universe` | Descubriendo universo de simbolos |
| `prefilter` | Filtrando por precio, volumen, ATR |
| `volatility` | Filtro de volatilidad semanal |
| `analysis` | Analisis BFF completo (SLI + MTF) |
| `done` | Scan finalizado |

## Implementacion del generador SSE

```python
async def _sse_generator():
    # Fase 1: Esperar hasta 30s a que el scan comience
    waited = 0
    while waited < 30:
        if STATUS_PATH.exists():
            data = json.loads(STATUS_PATH.read_text())
            if data.get("running", False):
                break
        yield f"data: {json.dumps({'running': True, 'stage': 'starting'})}\n\n"
        await asyncio.sleep(2)
        waited += 2

    # Fase 2: Reportar progreso cada 3s hasta que termine
    while True:
        data = json.loads(STATUS_PATH.read_text())
        yield f"data: {json.dumps(data)}\n\n"
        if not data.get("running", False):
            break
        await asyncio.sleep(3)
```

## Auth via query parameter

`EventSource` del browser no puede enviar headers HTTP. La solucion es pasar el JWT como query parameter:

```python
@public_router.get("/scan/progress")
def scan_progress(token: str = Query(default="")):
    if not token:
        raise HTTPException(status_code=401)
    try:
        jwt.decode(token, JWT_SECRET, algorithms=[JWT_ALGORITHM])
    except JWTError:
        raise HTTPException(status_code=401)
    return StreamingResponse(
        _sse_generator(),
        media_type="text/event-stream",
        headers={"Cache-Control": "no-cache", "X-Accel-Buffering": "no"},
    )
```

**Headers importantes:**
- `Cache-Control: no-cache` — Evita que proxies cacheen el stream
- `X-Accel-Buffering: no` — Desactiva buffering de Nginx

## Escritura del status (lado scanner)

```python
# scanner.py
def _write_status(stage, current=0, total=0, running=True):
    _STATUS_PATH.parent.mkdir(parents=True, exist_ok=True)
    status = {
        'running': running,
        'stage': stage,
        'current': current,
        'total': total,
    }
    _STATUS_PATH.write_text(json.dumps(status))
```

Se escribe en momentos clave del scan:
- Inicio de cada stage
- Cada 100 simbolos en volatility
- Cada 50 simbolos en analysis
- Al finalizar (`running: False`)

## Endpoint de status (polling alternativo)

Para clientes que no soportan SSE, existe un endpoint de polling:

```
GET /api/scan/status → JSON snapshot actual
```

---

**Anterior:** [API Endpoints](05-Backend-API-Endpoints) | **Siguiente:** [Autenticacion](05-Backend-Autenticacion) | **Indice:** [Home](Home)
