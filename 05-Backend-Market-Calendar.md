# Market Calendar

| Campo | Valor |
|-------|-------|
| **Archivo** | `market_calendar.py` |
| **Fuente** | Alpaca API (`get_calendar()`) |
| **Storage** | SQLite (`market_calendar` table) |
| **Sync** | Al iniciar servidor (lifespan) |

## Proposito

Detecta holidays y early closes del NYSE/NASDAQ para:
1. **Scheduler**: No ejecutar scans en dias no laborables
2. **Frontend**: Mostrar alertas de proximos holidays/early closes
3. **API**: Endpoint `GET /api/market-alerts`

## Tabla en SQLite

```sql
CREATE TABLE market_calendar (
    date TEXT PRIMARY KEY,      -- '2026-02-16'
    open_time TEXT NOT NULL,     -- '09:30'
    close_time TEXT NOT NULL     -- '16:00' o '13:00' (early close)
);
```

**Nota:** Los dias que NO aparecen en la tabla son holidays (no se opera). Los que tienen `close_time != '16:00'` son early closes.

## Sincronizacion

Al iniciar el servidor, `sync_calendar()` se ejecuta automaticamente:

```python
def sync_calendar(year=None):
    if year is None:
        year = date.today().year

    # Sincroniza ano actual y siguiente
    years_to_sync = [year, year + 1]

    for y in years_to_sync:
        # Verificar si ya hay datos (> 200 dias = ya sincronizado)
        count = query('SELECT COUNT(*) WHERE date BETWEEN start AND end')
        if count > 200:
            continue  # Ya sincronizado

        # Fetch desde Alpaca API
        calendar = client.api.get_calendar(start='YYYY-01-01', end='YYYY-12-31')
        # Almacenar en SQLite
        conn.executemany('INSERT OR REPLACE INTO market_calendar ...', records)
```

### Por que 2 anos?

Para que las alertas de fin de ano puedan mostrar holidays de enero del ano siguiente.

## Funciones de consulta

### is_market_day(date)

```python
def is_market_day(d):
    row = query('SELECT 1 FROM market_calendar WHERE date=?', d)
    return row is not None  # True si el dia esta en el calendario
```

Usado por el scheduler para decidir si ejecutar scans.

### is_early_close(date)

```python
def is_early_close(d):
    close = get_close_time(d)
    return close is not None and close != '16:00'
```

### get_close_time(date)

```python
def get_close_time(d):
    row = query('SELECT close_time FROM market_calendar WHERE date=?', d)
    return row[0]  # '16:00' o '13:00'
```

### get_upcoming_events(days_ahead)

Retorna holidays y early closes dentro de los proximos N dias:

```python
def get_upcoming_events(days_ahead=7):
    # Para cada dia de semana en el rango:
    #   - Si NO esta en market_calendar → holiday
    #   - Si close_time != '16:00'      → early close
```

Output:

```json
[
  {"date": "2026-02-16", "type": "holiday", "close_time": null, "name": "Presidents' Day"},
  {"date": "2026-04-03", "type": "early_close", "close_time": "13:00", "name": "Good Friday"}
]
```

## Holidays conocidos (fallback)

Para nombrar holidays correctamente, hay un diccionario de fallback:

```python
# config/settings.py
US_MARKET_HOLIDAYS = {
    '2026-01-01': "New Year's Day",
    '2026-01-19': 'MLK Day',
    '2026-02-16': "Presidents' Day",
    '2026-04-03': 'Good Friday',
    '2026-05-25': 'Memorial Day',
    '2026-07-03': 'Independence Day (observed)',
    '2026-09-07': 'Labor Day',
    '2026-11-26': 'Thanksgiving',
    '2026-11-27': 'Day after Thanksgiving',
    '2026-12-24': 'Christmas Eve',
    '2026-12-25': 'Christmas',
}
```

### Alert Window

```python
ALERT_DAYS_AHEAD = 7  # Dias hacia adelante para alertas
```

## Endpoint API

```
GET /api/market-alerts → Lista de eventos proximos
```

---

**Anterior:** [Scheduler](05-Backend-Scheduler) | **Siguiente:** [Notificaciones](05-Backend-Notificaciones) | **Indice:** [Home](Home)
