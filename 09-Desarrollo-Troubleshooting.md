# Troubleshooting

Errores comunes y sus soluciones.

## Alpaca API

### "Invalid API Key"

```
ERROR connecting to Alpaca: Invalid API Key
```

**Causa:** API key no configurada o invalida.
**Solucion:**
1. Verificar `.env` tiene las keys correctas
2. Verificar que `ALPACA_BASE_URL` coincide con el tipo de key (paper vs live)
3. Ejecutar `python scripts/verify_connection.py`

### "Rate limit exceeded"

```
WARNING: Rate limiter: waiting 0.33s
```

**Causa:** Excediendo 200 calls/min de Alpaca.
**Solucion:** Es normal durante scans. El rate limiter maneja esto automaticamente. Si es excesivo:
```bash
# Reducir rate limit en .env
SCREENER_RATE_LIMIT=150   # Default: 180
```

### "No bars returned for XXXX"

**Causa:** El simbolo no tiene datos para el timeframe solicitado (comun con assets nuevos o de baja liquidez).
**Solucion:** Es normal. El scanner lo salta automaticamente.

### "RTH coverage below 85%"

**Causa:** La construccion de velas 233m requiere al menos 85% de las barras 1min del RTH (09:30-16:00 = 390 barras).
**Solucion:** Normal para dias con datos parciales. Se salta automaticamente.

## Base de Datos

### "database is locked"

```
sqlite3.OperationalError: database is locked
```

**Causa:** Multiples procesos intentando escribir a SQLite simultaneamente.
**Solucion:**
1. Verificar que no hay multiples instancias del scanner corriendo
2. SQLite en WAL mode permite lecturas concurrentes pero solo una escritura
3. Si persiste, detener el servicio y reiniciar

### "table scan_results has no column named xxx"

**Causa:** Se agrego un nuevo indicador pero la columna no existe en la DB.
**Solucion:** Automatico — la auto-migracion en `bar_cache.py` agrega columnas faltantes al arrancar. Si no funciona:

```bash
# Opcion 1: Reiniciar el servicio (triggerea auto-migration)
sudo systemctl restart bff-trading

# Opcion 2: Borrar la DB (se reconstruye en el proximo scan)
rm data/bff_cache.db
```

### DB corrupta

```bash
# Verificar integridad
sqlite3 data/bff_cache.db "PRAGMA integrity_check"

# Si falla, restaurar backup o borrar
rm data/bff_cache.db
# Se recrea automaticamente en el proximo scan
```

## Docker

### "Port 8000 already in use"

```
Error: bind: address already in use
```

**Causa:** Otro proceso ya usa el puerto 8000.
**Solucion:**
```bash
# Encontrar el proceso
lsof -i :8000

# Detener containers anteriores
docker-compose down
```

### "Cannot connect to the Docker daemon"

**Causa:** Docker no esta corriendo.
**Solucion:**
```bash
# Linux
sudo systemctl start docker

# macOS
# Abrir Docker Desktop
```

### Build lento / sin memoria

**Causa:** `npm install` consume mucha RAM en la etapa frontend.
**Solucion en t3.micro (1GB RAM):**
```bash
# Agregar swap temporalmente
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```

## Frontend

### "VITE_GOOGLE_CLIENT_ID is undefined"

**Causa:** Variable de entorno no configurada para el frontend.
**Solucion:**
```bash
# frontend/.env
VITE_GOOGLE_CLIENT_ID=tu_google_client_id
```

### Login muestra "Error al autenticar"

**Causa posibles:**
1. `GOOGLE_CLIENT_ID` no coincide entre frontend y backend
2. El dominio no esta en los origenes permitidos de la app de Google
3. JWT_SECRET no esta configurado

**Solucion:**
1. Verificar que `VITE_GOOGLE_CLIENT_ID` (frontend) = `GOOGLE_CLIENT_ID` (backend)
2. En Google Cloud Console, agregar `http://localhost:5173` a origenes autorizados
3. Configurar `JWT_SECRET` en `.env`

### CORS error en desarrollo

```
Access-Control-Allow-Origin header missing
```

**Causa:** El frontend en `localhost:5173` no puede hacer requests al backend en `localhost:8000`.
**Solucion:** Verificar que `api/server.py` tiene los origenes correctos:

```python
origins = [
    "http://localhost:5173",
    "http://localhost:8000",
]
```

### Datos no se actualizan

**Causa:** El frontend cachea los datos de la ultima request.
**Solucion:** Hard refresh: `Cmd+Shift+R` (macOS) / `Ctrl+Shift+R` (Windows/Linux)

## Produccion (EC2)

### Servicio no arranca

```bash
# Ver estado
sudo systemctl status bff-trading

# Ver logs
sudo journalctl -u bff-trading -n 50

# Ver logs de Docker
docker logs bff-trading --tail 50
```

### Health check falla

```bash
# Verificar manualmente
curl http://localhost:8000/api/health

# Si falla, verificar Docker
docker ps -a
docker logs bff-trading
```

### Scan no ejecuta a las horas programadas

**Causa posible:** Timezone incorrecto en el container.
**Verificar:**
```bash
docker exec bff-trading date
# Debe mostrar hora Eastern (ET)
```

El Dockerfile configura `TZ=America/New_York`. Si no funciona, verificar que `tzdata` esta instalado.

### Out of memory en t3.micro

**Sintoma:** Container killed por OOM.
**Solucion:**
```bash
# Reducir workers
echo "SCREENER_MAX_WORKERS=3" >> .env

# Verificar uso de memoria
docker stats bff-trading
```

### SSL certificate no renueva

```bash
# Verificar estado
sudo certbot certificates

# Renovar manualmente
sudo certbot renew

# Verificar timer de renovacion
sudo systemctl list-timers | grep certbot
```

## Logging

### Donde ver los logs

| Ubicacion | Contenido |
|-----------|-----------|
| `logs/bff_trading.log` | Log principal de la app |
| `docker logs bff-trading` | Stdout/stderr del container |
| `journalctl -u bff-trading` | Systemd service logs |
| `/var/log/nginx/access.log` | Nginx access log |
| `/var/log/nginx/error.log` | Nginx error log |

### Cambiar nivel de log

```bash
# En .env
LOG_LEVEL=DEBUG    # DEBUG, INFO, WARNING, ERROR
```

---

**Anterior:** [Scripts Utilidad](09-Desarrollo-Scripts-Utilidad) | **Indice:** [Home](Home)
