# Seguridad

| Campo | Valor |
|-------|-------|
| **Autenticacion** | Google OAuth + JWT |
| **Autorizacion** | Email whitelist (3 usuarios) |
| **Cifrado** | HTTPS (Let's Encrypt) |

## Capas de seguridad

```
Internet
   │
   │  HTTPS (TLS 1.2/1.3)
   v
┌──────────────┐
│    Nginx     │  ← SSL termination
│              │  ← Security headers
│              │  ← Gzip compression
└──────┬───────┘
       │  HTTP (interno)
       v
┌──────────────┐
│   FastAPI    │  ← CORS middleware
│              │  ← JWT validation
│              │  ← Email whitelist
└──────────────┘
```

## Autenticacion: Google OAuth + JWT

### Flujo completo

```
1. Frontend: Google OAuth login
2. Frontend → POST /api/auth/google {access_token}
3. Backend → Google userinfo API (verifica token)
4. Backend: Verifica email en whitelist
5. Backend → Frontend: JWT (24h)
6. Frontend: Almacena JWT en localStorage
7. Frontend → Backend: Authorization: Bearer <JWT>
```

### Email whitelist

```python
# config/settings.py
ALLOWED_EMAILS = [
    'alejandromaytac@gmail.com',
    'luisfedelapuente@gmail.com',
    'khalilht@gmail.com',
]
```

Solo estos 3 emails pueden acceder. Cualquier otro email recibe `403 Forbidden`.

### JWT

```python
# config/settings.py
JWT_SECRET = os.getenv('JWT_SECRET', 'bff-trading-secret-change-me')
JWT_ALGORITHM = 'HS256'
JWT_EXPIRE_HOURS = 24
```

| Campo | Valor | Nota |
|-------|-------|------|
| Algoritmo | HS256 | HMAC + SHA-256 |
| Expiracion | 24 horas | Requiere re-login diario |
| Payload | email, name, picture, exp | Sin datos sensibles |
| Storage | localStorage | Persistente entre recargas |

### Middleware de autenticacion

```python
# api/middleware.py
async def get_current_user(authorization: str = Header(default="")) -> dict:
    if not authorization.startswith("Bearer "):
        raise HTTPException(status_code=401, detail="No autenticado")
    token = authorization[7:]
    try:
        payload = jwt.decode(token, JWT_SECRET, algorithms=[JWT_ALGORITHM])
        return {"email": payload["email"], ...}
    except JWTError:
        raise HTTPException(status_code=401, detail="Token invalido o expirado")
```

### Endpoints protegidos vs publicos

| Tipo | Endpoints | Autenticacion |
|------|-----------|---------------|
| **Publico** | `/api/health`, `/api/scan/progress` | No requiere |
| **Protegido** | Todos los demas `/api/*` | JWT requerido |

```python
# api/routes.py
public_router = APIRouter()    # Sin auth
router = APIRouter(dependencies=[Depends(get_current_user)])  # Con auth
```

## CORS

```python
# api/server.py
origins = [
    "http://localhost:5173",   # Vite dev server
    "http://localhost:8000",   # API local
]
app.add_middleware(CORSMiddleware, allow_origins=origins, ...)
```

En produccion, Nginx sirve frontend y API desde el mismo dominio, asi que CORS no es necesario. La config actual es solo para desarrollo local.

## Security Headers (Nginx)

```nginx
add_header X-Frame-Options "SAMEORIGIN" always;
add_header X-Content-Type-Options "nosniff" always;
add_header X-XSS-Protection "1; mode=block" always;
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
```

| Header | Proteccion |
|--------|------------|
| X-Frame-Options | Previene clickjacking (no permitir iframes) |
| X-Content-Type-Options | Previene MIME sniffing |
| X-XSS-Protection | Filtro XSS del browser |
| HSTS | Fuerza HTTPS por 1 ano |

## SSL/TLS

| Campo | Valor |
|-------|-------|
| Certificado | Let's Encrypt (auto-renovacion) |
| Protocolos | TLS 1.2, TLS 1.3 |
| Terminacion | Nginx |

El trafico interno (Nginx → Docker/Gunicorn) es HTTP plano en localhost, lo cual es seguro ya que no sale de la maquina.

## Secretos

### Que se almacena en `.env`

| Secreto | Proposito |
|---------|-----------|
| `ALPACA_API_KEY` | Acceso a datos de mercado y trading |
| `ALPACA_SECRET_KEY` | Autenticacion con Alpaca |
| `JWT_SECRET` | Firma de tokens JWT |
| `TELEGRAM_BOT_TOKEN` | API del bot de notificaciones |
| `TELEGRAM_CHAT_ID` | Destino de notificaciones |
| `GOOGLE_CLIENT_ID` | OAuth (no es secreto, pero es config) |

### Proteccion de secretos

| Capa | Mecanismo |
|------|-----------|
| Git | `.gitignore` excluye `.env` |
| CI/CD | `rsync --exclude '.env'` |
| Docker | Variables via `env_file` en docker-compose |
| GitHub | `SSH_PRIVATE_KEY` como GitHub Secret |

## Auto-logout en frontend

```typescript
// frontend/src/api/client.ts
if (response.status === 401) {
    localStorage.removeItem('jwt_token');
    window.location.href = '/';
}
```

Si el JWT expira o es invalido, el frontend hace logout automatico y redirige al login.

## Seguridad de la base de datos

| Aspecto | Implementacion |
|---------|----------------|
| Almacenamiento | SQLite local (no expuesto a red) |
| Acceso | Solo via FastAPI (no hay puerto DB expuesto) |
| Encripcion | EBS encrypted (en reposo) |
| Backup | rsync excluye DB en deploys |

## AWS Security Group

```yaml
# CloudFormation
SecurityGroup:
  SecurityGroupIngress:
    - IpProtocol: tcp
      FromPort: 22     # SSH
      ToPort: 22
      CidrIp: 0.0.0.0/0
    - IpProtocol: tcp
      FromPort: 80     # HTTP (redirect a HTTPS)
      ToPort: 80
      CidrIp: 0.0.0.0/0
    - IpProtocol: tcp
      FromPort: 443    # HTTPS
      ToPort: 443
      CidrIp: 0.0.0.0/0
```

Solo puertos 22 (SSH), 80 (HTTP), 443 (HTTPS) estan abiertos. El puerto 8000 de Gunicorn NO esta expuesto al exterior — solo accesible via Nginx en localhost.

---

**Anterior:** [Settings](08-Configuracion-Settings) | **Indice:** [Home](Home)
