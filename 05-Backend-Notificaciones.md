# Notificaciones (Telegram)

| Campo | Valor |
|-------|-------|
| **Archivo** | `utils/notifications.py` |
| **Servicio** | Telegram Bot API |
| **Formato** | Markdown |
| **Trigger** | Senales BUY al finalizar scan |

## Proposito

Envia alertas de senales BUY por Telegram para que el usuario pueda actuar rapidamente sin necesidad de estar viendo el dashboard.

## Configuracion

```python
# config/settings.py
TELEGRAM_BOT_TOKEN = os.getenv('TELEGRAM_BOT_TOKEN', '')
TELEGRAM_CHAT_ID = os.getenv('TELEGRAM_CHAT_ID', '')
```

| Variable | Descripcion |
|----------|-------------|
| `TELEGRAM_BOT_TOKEN` | Token del bot (obtenido de @BotFather) |
| `TELEGRAM_CHAT_ID` | ID del chat/grupo donde enviar |

Si cualquiera esta vacio, las notificaciones se desactivan silenciosamente.

## Implementacion

```python
def send_telegram(message):
    if not TELEGRAM_BOT_TOKEN or not TELEGRAM_CHAT_ID:
        logger.warning("Telegram no configurado, mensaje no enviado")
        return False

    url = f"https://api.telegram.org/bot{TELEGRAM_BOT_TOKEN}/sendMessage"
    payload = {
        'chat_id': TELEGRAM_CHAT_ID,
        'text': message,
        'parse_mode': 'Markdown'
    }

    try:
        resp = requests.post(url, json=payload, timeout=10)
        return resp.status_code == 200
    except Exception as e:
        logger.error(f"Telegram exception: {e}")
        return False
```

## Formato del mensaje

```python
# scanner.py
def _notify_buys(buy_signals):
    if not buy_signals:
        return

    lines = ["*BFF Trading - Senales de Compra*\n"]
    for r in buy_signals:
        conf = r['confidence']
        lines.append(
            f"*{r['symbol']}* | Score: {r['total_score']}/15 | "
            f"{conf['level']} ({conf['confidence_pct']}%)"
        )

    send_telegram("\n".join(lines))
```

### Ejemplo de mensaje

```
*BFF Trading - Senales de Compra*

*AAPL* | Score: 18/27 | MEDIA (66.7%)
*TSLA* | Score: 22/27 | ALTA (81.5%)
*NVDA* | Score: 14/27 | BAJA (51.9%)
```

## Cuando se envia

La notificacion se envia **una vez** al finalizar el scan, con todas las senales BUY del scan:

```python
# scanner.py - scan_full_market()
_print_summary(results)
_notify_buys(results['BUY'])  # ← Solo si hay BUY signals
```

## Flujo

```
Scan finaliza
      │
      v
  BUY signals > 0?
      │
   NO → (nada)
   SI → _notify_buys()
            │
            v
      send_telegram()
            │
            v
      Telegram Bot API
            │
            v
      Mensaje en chat/grupo
```

## Manejo de errores

- Si Telegram no esta configurado: log warning, retorna `False`
- Si API retorna error: log error, retorna `False`
- Si timeout (10s): log error, retorna `False`
- **El scan nunca falla por un error de Telegram** — las notificaciones son fire-and-forget

---

**Anterior:** [Market Calendar](05-Backend-Market-Calendar) | **Siguiente:** [Order Executor](05-Backend-Order-Executor) | **Indice:** [Home](Home)
