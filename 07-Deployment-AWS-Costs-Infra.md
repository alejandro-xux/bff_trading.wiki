# AWS Costs (Infraestructura)

| Campo | Valor |
|-------|-------|
| **Archivo** | `deploy/aws/COST_TRACKING.md` |
| **Metodo** | Tags de AWS + Cost Explorer API |
| **Dashboard** | Integrado en frontend (AwsCostsModal) |

## Recursos y costos

### Con Free Tier (primer ano)

| Recurso | Especificacion | Costo Free Tier | Costo sin Free Tier |
|---------|---------------|-----------------|---------------------|
| EC2 | t3.micro (1 vCPU, 1GB) | $0.00 | $7.59/mes |
| EBS | 20 GB gp3, encrypted | $0.00 | $1.60/mes |
| Elastic IP | 1 (asociada) | $0.00 | $0.00 |
| Data Transfer | < 100 GB/mes | $0.00 | $0.00 |
| **Total** | | **$0.00/mes** | **~$9.19/mes** |

### Free Tier limites

| Servicio | Limite mensual |
|----------|---------------|
| EC2 t3.micro | 750 horas (suficiente para 1 instancia 24/7) |
| EBS | 30 GB (usamos 20 GB) |
| Data Transfer | 100 GB salida |

## Tags para cost tracking

Todos los recursos de CloudFormation tienen tags:

```yaml
Tags:
  - Key: Project
    Value: xtrading          # Filtro principal en Cost Explorer
  - Key: Environment
    Value: staging           # staging | production
  - Key: CostCenter
    Value: xtrading-compute  # compute | network | infrastructure
  - Key: ManagedBy
    Value: cloudformation
```

### Filtrado en Cost Explorer

```python
# aws_costs.py
response = client.get_cost_and_usage(
    Filter={
        'Tags': {
            'Key': 'Project',
            'Values': ['xtrading']
        }
    }
)
```

## Monitoreo integrado

El dashboard tiene un modal de AWS Costs accesible desde el avatar menu. Ver [AWS Costs Backend](05-Backend-AWS-Costs) para la implementacion del API.

### Metricas mostradas

- **Month-to-date**: Costo acumulado del mes
- **Forecast**: Proyeccion a fin de mes
- **Daily average**: Promedio diario
- **Free Tier status**: Uso de cada servicio vs limites
- **Alerts**: Tendencias de costos anormales

## Optimizacion de costos

| Estrategia | Implementada | Detalle |
|------------|-------------|---------|
| Free Tier | Si | t3.micro + 20GB gp3 |
| Spot instances | No | Podria reducir ~70% (riesgo de interrupcion) |
| ARM (t4g) | Opcional | ~20% mas barato que t3 |
| Auto-stop | No | Tag `AutoStop: false` (se necesita 24/7 para scans) |
| Reserved Instance | No | Requiere compromiso de 1 ano |

## Costo de monitoreo

```
Cost Explorer API: $0.01 por request
Cache: 24 horas → ~$0.30/mes si se consulta cada dia
```

---

**Anterior:** [CI/CD](07-Deployment-CICD) | **Siguiente:** [SSL/TLS](07-Deployment-SSL-TLS) | **Indice:** [Home](Home)
