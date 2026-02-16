# AWS Costs Integration

| Campo | Valor |
|-------|-------|
| **Archivo** | `aws_costs.py` |
| **Servicio AWS** | Cost Explorer API |
| **Cache** | 24 horas (costos), 6 horas (free tier) |
| **Costo API** | $0.01 por request a Cost Explorer |

## Proposito

Monitoreo de costos de la infraestructura AWS directamente desde el dashboard. Permite ver cuanto cuesta correr el sistema y si se esta dentro del Free Tier.

## Endpoints API

| Endpoint | Metodo | Descripcion |
|----------|--------|-------------|
| `GET /api/aws/costs?project=xtrading` | GET | Resumen completo de costos |
| `GET /api/aws/costs/by-project` | GET | Costos agrupados por tag Project |
| `POST /api/aws/costs/refresh` | POST | Limpiar cache (usar con cuidado) |

## Estructura de respuesta

### GET /api/aws/costs

```json
{
  "period": {"start": "2026-02-01", "end": "2026-02-16"},
  "summary": {
    "month_to_date": 3.42,
    "daily_average": 0.2138,
    "days_elapsed": 16,
    "forecast_end_of_month": 5.98
  },
  "by_service": [
    {"service": "Amazon Elastic Compute Cloud", "cost": 2.50},
    {"service": "Amazon Elastic Block Store", "cost": 0.80},
    {"service": "AWS Data Transfer", "cost": 0.12}
  ],
  "by_day": [
    {"date": "2026-02-01", "cost": 0.21},
    {"date": "2026-02-02", "cost": 0.22}
  ],
  "free_tier": {
    "status": "within",
    "services": {
      "ec2": {"name": "EC2 (t3.micro)", "limit": 750, "unit": "hours/month", "used": 384, "percentage": 51.2},
      "ebs": {"name": "EBS Storage", "limit": 30, "unit": "GB", "used": 20, "percentage": 67},
      "data_transfer": {"name": "Data Transfer", "limit": 100, "unit": "GB/month", "used": 0, "percentage": 0},
      "elastic_ip": {"name": "Elastic IP", "limit": 1, "unit": "associated", "used": 1, "percentage": 100}
    }
  },
  "alerts": [
    {"type": "success", "message": "Within Free Tier limits"},
    {"type": "info", "message": "366 EC2 hours remaining this month"}
  ],
  "project": "xtrading",
  "last_updated": "2026-02-16T10:30:00"
}
```

## Cache strategy

Cada request a Cost Explorer cuesta **$0.01**, asi que el cache es critico:

```python
CACHE_TTL_COSTS = 86400      # 24 horas para datos de costos
CACHE_TTL_FREE_TIER = 21600  # 6 horas para status free tier
```

```python
_cache = {}  # {key: (value, timestamp)}

def _get_cached(key, ttl):
    if key in _cache:
        value, timestamp = _cache[key]
        if time.time() - timestamp < ttl:
            return value
    return None
```

## Filtrado por Project tag

Los costos se filtran por el tag `Project` de AWS:

```python
response = client.get_cost_and_usage(
    Filter={
        'Tags': {
            'Key': 'Project',
            'Values': [project]  # 'xtrading'
        }
    },
    GroupBy=[{'Type': 'DIMENSION', 'Key': 'SERVICE'}]
)
```

Esto permite tener multiples proyectos en la misma cuenta AWS y ver costos separados.

## Forecast

Usa `get_cost_forecast()` para estimar el costo a fin de mes:

```python
def _get_forecast(client, project):
    response = client.get_cost_forecast(
        TimePeriod={'Start': tomorrow, 'End': end_of_month},
        Metric='UNBLENDED_COST',
        Granularity='MONTHLY',
        Filter={'Tags': {'Key': 'Project', 'Values': [project]}}
    )
    return float(response['Total']['Amount'])
```

## Free Tier status

Estimacion basada en limites conocidos del Free Tier de AWS (primer ano):

| Servicio | Limite Free Tier |
|----------|-----------------|
| EC2 (t3.micro) | 750 horas/mes |
| EBS (gp3) | 30 GB |
| Data Transfer | 100 GB/mes |
| Elastic IP | 1 (asociada a instancia running) |

**Nota:** AWS no tiene API directa para consumo de Free Tier, asi que se estima.

## Alertas automaticas

El sistema genera alertas basadas en:
1. **Free Tier**: Dentro o excedido
2. **EC2 horas restantes**: Cuantas quedan este mes
3. **Tendencia de costos**: Si el promedio de los ultimos 3 dias > 1.5x el promedio general

## Costos estimados (con Free Tier)

```
EC2 t3.micro:  $0.0104/hora × 730h = $7.59/mes → $0 con Free Tier
EBS 20GB gp3:  $0.08/GB × 20 = $1.60/mes      → $0 con Free Tier
Elastic IP:    $0/mes (asociada)
─────────────────────────────────────────────────
Total sin Free Tier: ~$9.19/mes
Total con Free Tier: ~$0.00/mes
```

---

**Anterior:** [Order Executor](05-Backend-Order-Executor) | **Indice:** [Home](Home)
