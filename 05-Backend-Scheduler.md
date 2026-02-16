# Scheduler

| Campo | Valor |
|-------|-------|
| **Archivo** | `scan_scheduler.py` |
| **Libreria** | APScheduler (`BackgroundScheduler`) |
| **Trigger** | CronTrigger (Lunes-Viernes) |
| **Timezone** | America/New_York (ET) |

## Proposito

Ejecuta scans automaticos a horas especificas durante dias de mercado. Los scans se ejecutan como **subprocesos** para no bloquear el servidor FastAPI.

## Scans programados

| Scan Type | Hora (ET) | Descripcion |
|-----------|-----------|-------------|
| `sli_233m` | 13:25 | Vela 233m cerrada (09:30→13:22) |
| `full_close` | 16:05 | Cierre diario del mercado |

### Configuracion

```python
# config/settings.py
SCAN_SCHEDULE = {
    'sli_233m': {'hour': 13, 'minute': 25, 'timezone': 'America/New_York'},
    'full_close': {'hour': 16, 'minute': 5, 'timezone': 'America/New_York'},
}
```

## Ciclo de vida

El scheduler se integra con el **lifespan** de FastAPI:

```python
# api/server.py
@asynccontextmanager
async def lifespan(app):
    sync_calendar()     # Sincroniza calendario antes de arrancar
    start_scheduler()   # Inicia scheduler
    yield
    stop_scheduler()    # Detiene al cerrar
```

## Implementacion

### start_scheduler()

```python
def start_scheduler():
    global _scheduler
    _scheduler = BackgroundScheduler()

    for scan_type, cfg in SCAN_SCHEDULE.items():
        trigger = CronTrigger(
            day_of_week='mon-fri',
            hour=cfg['hour'],
            minute=cfg['minute'],
            timezone=cfg['timezone'],
        )
        _scheduler.add_job(
            _run_scheduled_scan,
            trigger=trigger,
            args=[scan_type],
            id=f'scan_{scan_type}',
            replace_existing=True,
        )

    _scheduler.start()
```

### _run_scheduled_scan()

Antes de ejecutar, verifica el calendario de mercado:

```python
def _run_scheduled_scan(scan_type):
    # 1. Verificar si es dia de mercado
    if not is_market_day(today):
        logger.info(f"Skipping {scan_type} — market holiday")
        return

    # 2. Verificar early close (solo informativo para full_close)
    if scan_type == 'full_close' and is_early_close(today):
        close = get_close_time(today)
        logger.info(f"Early close day ({close}), running anyway")

    # 3. Ejecutar como subprocess
    cmd = [sys.executable, 'main.py', '--scan-type', scan_type]
    subprocess.Popen(cmd, cwd=str(PROJECT_ROOT))
```

**Nota:** Usa `Popen` (no `run`) para no bloquear el thread del scheduler.

### get_next_runs()

Expone los proximos scans programados via API:

```python
def get_next_runs():
    if not _scheduler:
        return []
    jobs = []
    for job in _scheduler.get_jobs():
        jobs.append({
            'id': job.id,
            'name': job.name,
            'next_run': job.next_run_time.isoformat(),
        })
    return jobs
```

## Flujo semanal tipico

```
Lunes a Viernes:
  13:25 ET → sli_233m scan (analisis de vela 233m cerrada)
  16:05 ET → full_close scan (analisis con datos de cierre)

Sabado/Domingo:
  (scheduler inactivo — CronTrigger solo dispara mon-fri)

Holidays (ej: MLK Day):
  13:25 ET → _run_scheduled_scan → is_market_day() → False → skip
  16:05 ET → _run_scheduled_scan → is_market_day() → False → skip
```

## Endpoint API

```
GET /api/schedule → Lista de proximos scans
```

```json
[
  {"id": "scan_sli_233m", "name": "Scan sli_233m", "next_run": "2026-02-17T13:25:00-05:00"},
  {"id": "scan_full_close", "name": "Scan full_close", "next_run": "2026-02-17T16:05:00-05:00"}
]
```

---

**Anterior:** [Data Fetcher](05-Backend-Data-Fetcher) | **Siguiente:** [Market Calendar](05-Backend-Market-Calendar) | **Indice:** [Home](Home)
