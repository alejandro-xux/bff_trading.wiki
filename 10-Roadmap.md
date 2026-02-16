# Roadmap

Features planeados y mejoras futuras para el BFF Trading System.

## En progreso

| Feature | Prioridad | Estado |
|---------|-----------|--------|
| Documentacion wiki completa | Alta | Completada |

## Pendiente: Corto plazo

### Order Execution (Trading real)

El modulo `broker/order_executor.py` existe pero no esta conectado al pipeline. Falta:

- [ ] Conectar senales BUY a ejecucion de ordenes
- [ ] Implementar position sizing basado en confianza
- [ ] Stop-loss y take-profit automaticos
- [ ] Validacion de risk management (max_daily_loss, max_positions)
- [ ] Modo simulacion vs modo live con confirmacion

### Testing

- [ ] Aumentar cobertura de tests (actualmente cubre indicadores y core)
- [ ] Tests de integracion para API endpoints
- [ ] Tests E2E para frontend
- [ ] Actualizar tests de `calcular_confianza` al scoring 0-27 (actualmente usan scoring viejo 0-15)

### Monitoring

- [ ] Alertas cuando un scan falla
- [ ] Dashboard de metricas (scans/dia, senales/dia, API calls/dia)
- [ ] Historico de senales para tracking de accuracy

## Pendiente: Mediano plazo

### Performance

| Mejora | Impacto | Complejidad |
|--------|---------|-------------|
| Cache de barras 1min en SQLite | Reduce API calls ~80% | Media |
| Procesamiento incremental (solo nuevos simbolos) | Reduce tiempo de scan | Alta |
| Spot instances (AWS) | -70% costo EC2 | Baja |
| ARM instances (t4g) | -20% costo EC2 | Baja |

### Indicadores adicionales

- [ ] Volume Profile (zonas de alto volumen)
- [ ] VWAP (Volume Weighted Average Price)
- [ ] RSI clasico (complemento a StochRSI)
- [ ] Fibonacci retracements automaticos

### Market Structure mejorado

- [ ] Order blocks (ICT)
- [ ] Fair Value Gaps (FVG)
- [ ] Liquidity sweeps
- [ ] Session-based analysis (London, NY, Asia)

### Multi-usuario

- [ ] Roles (admin, viewer)
- [ ] Configuracion de alertas por usuario
- [ ] Portfolio individual por usuario
- [ ] Watchlists personalizadas

## Pendiente: Largo plazo

### Machine Learning

- [ ] Modelo de clasificacion para filtrar senales falsas
- [ ] Feature engineering con indicadores actuales
- [ ] Backtesting automatizado con metricas de ML

### Multi-mercado

- [ ] Soporte para crypto (Alpaca Crypto API)
- [ ] Soporte para futuros
- [ ] Mercados internacionales

### Infraestructura

- [ ] Migracion a ECS/Fargate (si escala)
- [ ] RDS si SQLite se queda corto
- [ ] CDN para frontend (CloudFront)
- [ ] Auto-scaling con demanda

## Deuda tecnica

| Item | Descripcion | Impacto |
|------|------------|---------|
| Tests desactualizados | `test_core.py` usa scoring 0-15 en vez de 0-27 | Test incorrectos |
| `SLIAnalyzer` returns 5 signals | Deberia retornar 9 (faltan 4 nuevos indicadores en test) | Bajo |
| Holidays hardcoded | `US_MARKET_HOLIDAYS` solo tiene 2026 | Actualizar cada ano |
| CORS origins | Solo `localhost` — en produccion Nginx sirve todo | Limpiar |
| `OrderExecutor` no conectado | Modulo existe pero no se usa en el pipeline | Pendiente |
| `schedule` dependency | `requirements.txt` incluye `schedule` pero se usa `apscheduler` | Limpiar |

## Historial de evoluciones

```
v0.1 → 4 indicadores, scoring 0-12
v0.3 → 5 indicadores, scoring 0-15, backtesting
v0.5 → 5 indicadores + full market scanner
v1.0 → 9 indicadores, scoring 0-27, MTF 3 timeframes
       + Google Auth, AWS Costs, CI/CD, responsive UI
```

---

**Anterior:** [Changelog](10-Changelog) | **Indice:** [Home](Home)
