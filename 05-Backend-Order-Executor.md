# Order Executor

| Campo | Valor |
|-------|-------|
| **Archivo** | `broker/order_executor.py` |
| **Estado** | Implementado (basico) |
| **Integracion** | No conectado al pipeline automatico |

## Proposito

Interfaz para enviar ordenes a Alpaca. Actualmente el sistema es **solo screening** — genera senales BUY pero **no ejecuta ordenes automaticamente**. El OrderExecutor existe como preparacion para ejecucion futura.

## Implementacion

```python
class OrderExecutor:

    def __init__(self, client):
        self.client = client  # AlpacaClient

    def submit_order(self, symbol, qty, side='buy', order_type='market',
                     time_in_force='day'):
        """Envia una orden a Alpaca."""
        return self.client.api.submit_order(
            symbol=symbol,
            qty=qty,
            side=side,
            type=order_type,
            time_in_force=time_in_force
        )

    def get_positions(self):
        """Retorna lista de posiciones abiertas."""
        return self.client.api.list_positions()

    def get_orders(self, status='open'):
        """Retorna lista de ordenes."""
        return self.client.api.list_orders(status=status)
```

## Metodos

| Metodo | Descripcion |
|--------|-------------|
| `submit_order()` | Envia orden (market, limit, stop, stop_limit) |
| `get_positions()` | Lista posiciones abiertas |
| `get_orders()` | Lista ordenes por estado |

### Parametros de submit_order

| Parametro | Opciones | Default |
|-----------|----------|---------|
| `side` | `buy`, `sell` | `buy` |
| `order_type` | `market`, `limit`, `stop`, `stop_limit` | `market` |
| `time_in_force` | `day`, `gtc`, `ioc`, `fok` | `day` |

## Estado actual

```
Pipeline actual:
  Scan → Senales → Dashboard + Telegram
                    ↓
            Usuario decide manualmente
                    ↓
            Ejecuta orden en Alpaca web/app

Pipeline futuro (pendiente):
  Scan → Senales → OrderExecutor → Alpaca → Confirmacion
```

El flujo automatico de ejecucion requiere:
- Position sizing integrado con `calcular_confianza()`
- Verificacion de limites de riesgo (`MAX_POSITIONS`, `MAX_DAILY_LOSS`)
- Confirmacion del usuario (o modo fully-auto)
- Stop loss / take profit automaticos

---

**Anterior:** [Notificaciones](05-Backend-Notificaciones) | **Siguiente:** [AWS Costs](05-Backend-AWS-Costs) | **Indice:** [Home](Home)
