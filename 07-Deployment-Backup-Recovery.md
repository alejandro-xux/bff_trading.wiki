# Backup y Recovery

| Campo | Valor |
|-------|-------|
| **Datos criticos** | `data/bff_cache.db` (SQLite) |
| **Datos secundarios** | `data/last_funnel.json`, `data/scan_status.json` |
| **Config** | `.env` (credenciales) |

## Que se necesita respaldar

| Archivo | Tipo | Criticidad | Tamano tipico |
|---------|------|------------|---------------|
| `data/bff_cache.db` | SQLite DB | Alta | 40-100 MB |
| `.env` | Credenciales | Alta | < 1 KB |
| `logs/` | Logs | Baja | Variable |

### Que NO se necesita respaldar

- **Codigo fuente**: Vive en GitHub
- **Docker images**: Se reconstruyen desde Dockerfile
- **Frontend dist**: Se reconstruye con `npm run build`
- **Calendar data**: Se resincroniza automaticamente al arrancar

## SQLite: Seguridad de datos

### WAL Mode

La base de datos usa **WAL (Write-Ahead Logging)**, lo que permite:
- Lecturas concurrentes durante escrituras
- Backup seguro sin bloquear la DB

```python
conn.execute("PRAGMA journal_mode=WAL")
```

### Auto-migration

Las columnas se agregan automaticamente si no existen:

```python
existing = {row[1] for row in conn.execute('PRAGMA table_info(scan_results)')}
for col in ('ind_bollinger_bottom', 'mtf_boll_1d', 'mtf_boll_3d'):
    if col not in existing:
        conn.execute(f'ALTER TABLE scan_results ADD COLUMN {col} INTEGER DEFAULT 0')
```

Esto significa que la DB se actualiza sola al cambiar el schema — no hay migraciones manuales.

## Backup manual

```bash
# En el servidor EC2
cd /opt/bff-trading

# Backup de la DB (safe con WAL mode)
sqlite3 data/bff_cache.db ".backup /tmp/bff_backup.db"

# O simplemente copiar (el WAL hace esto seguro si no hay escritura activa)
cp data/bff_cache.db /tmp/bff_backup_$(date +%Y%m%d).db

# Descargar al local
scp -i key.pem ec2-user@oceantides.ai:/tmp/bff_backup.db ./
```

## Recovery

### Escenario 1: DB corrupta

```bash
# Parar servicio
sudo systemctl stop bff-trading

# Restaurar backup
cp /path/to/backup.db /opt/bff-trading/data/bff_cache.db

# Reiniciar
sudo systemctl start bff-trading
# Auto-migration se ejecutara si faltan columnas
```

### Escenario 2: Instancia EC2 perdida

```bash
# 1. Crear nueva instancia (CloudFormation o manual)
./deploy/aws/create-stack.sh

# 2. Configurar EC2
./deploy/aws/setup-ec2.sh

# 3. Deploy aplicacion
./deploy/aws/deploy.sh --host <NEW_IP> --key my-key.pem

# 4. Crear .env con credenciales
# 5. Restaurar backup de DB (si existe)
# 6. La DB se reconstruira en el proximo scan si no hay backup
```

### Escenario 3: Sin backup de DB

Si no hay backup, la DB se recrea automaticamente:
- **Tablas**: Se crean en `_init_db()`
- **Calendar**: Se resincroniza al arrancar (`sync_calendar()`)
- **Assets**: Se recargan en el proximo scan (`get_tradable_universe()`)
- **Bars cache**: Se rellena durante scans
- **Scan results**: Se pierden (se generan nuevos en el proximo scan)

## Datos del deploy (CI/CD)

El pipeline de CI/CD protege datos en produccion:

```yaml
rsync --exclude 'data/*.db'     # No sobreescribir DB
      --exclude 'data/*.json'   # No sobreescribir status
      --exclude '.env'          # No sobreescribir credenciales
      --exclude 'logs/*'        # No sobreescribir logs
```

## EBS Snapshots (opcional)

Para backup automatico del volumen completo:

```bash
# Crear snapshot manual
aws ec2 create-snapshot --volume-id vol-xxx --description "BFF backup"

# Automatizar con AWS Backup o Data Lifecycle Manager
# (agrega costo adicional)
```

---

**Anterior:** [SSL/TLS](07-Deployment-SSL-TLS) | **Indice:** [Home](Home)
