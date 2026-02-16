# Autenticacion

| Campo | Valor |
|-------|-------|
| **Archivos** | `api/auth.py`, `api/middleware.py` |
| **Metodo** | Google OAuth 2.0 + JWT |
| **Libreria** | `python-jose` (JWT), `requests` (Google API) |
| **Expiracion** | 24 horas |

## Flujo de autenticacion

```
Browser                    BFF API                  Google
  │                          │                        │
  │ 1. Google Sign-In        │                        │
  │ ─────────────────────────────────────────────────→│
  │                          │                        │
  │ 2. access_token          │                        │
  │←─────────────────────────────────────────────────│
  │                          │                        │
  │ 3. POST /api/auth/google │                        │
  │   {access_token}         │                        │
  │─────────────────────────→│                        │
  │                          │ 4. GET /oauth2/v3/     │
  │                          │    userinfo             │
  │                          │───────────────────────→│
  │                          │                        │
  │                          │ 5. {email, name, pic}  │
  │                          │←───────────────────────│
  │                          │                        │
  │                          │ 6. Verifica email      │
  │                          │    en ALLOWED_EMAILS    │
  │                          │                        │
  │ 7. {jwt_token, user}     │                        │
  │←─────────────────────────│                        │
  │                          │                        │
  │ 8. Requests con          │                        │
  │    Bearer: jwt_token     │                        │
  │─────────────────────────→│                        │
```

## Login endpoint

```python
# api/auth.py
@router.post("/google")
def google_login(req: GoogleLoginRequest):
    # 1. Verificar access_token con Google
    resp = requests.get(
        "https://www.googleapis.com/oauth2/v3/userinfo",
        headers={"Authorization": f"Bearer {req.access_token}"},
    )
    if resp.status_code != 200:
        raise HTTPException(status_code=401, detail="Token de Google invalido")

    # 2. Verificar email en whitelist
    userinfo = resp.json()
    email = userinfo.get("email", "").lower()
    if email not in ALLOWED_EMAILS:
        raise HTTPException(status_code=403, detail="Acceso denegado")

    # 3. Generar JWT propio
    token = _create_jwt(email, name, picture)
    return {"token": token, "user": {...}}
```

## Whitelist de emails

Solo 3 emails autorizados (hardcodeados en settings):

```python
ALLOWED_EMAILS = [
    'alejandromaytac@gmail.com',
    'luisfedelapuente@gmail.com',
    'khalilht@gmail.com',
]
```

## JWT Token

### Payload

```json
{
  "email": "user@gmail.com",
  "name": "User Name",
  "picture": "https://lh3.googleusercontent.com/...",
  "exp": 1708200000
}
```

### Configuracion

```python
JWT_SECRET = os.getenv('JWT_SECRET', 'bff-trading-secret-change-me')
JWT_ALGORITHM = 'HS256'
JWT_EXPIRE_HOURS = 24
```

## Middleware de autenticacion

Todos los endpoints del `router` principal requieren JWT:

```python
# api/routes.py
router = APIRouter(dependencies=[Depends(get_current_user)])

# api/middleware.py
async def get_current_user(authorization: str = Header(default="")):
    if not authorization.startswith("Bearer "):
        raise HTTPException(status_code=401, detail="No autenticado")
    token = authorization[7:]
    try:
        payload = jwt.decode(token, JWT_SECRET, algorithms=[JWT_ALGORITHM])
        return {"email": payload["email"], "name": payload.get("name", ""), ...}
    except JWTError:
        raise HTTPException(status_code=401, detail="Token invalido o expirado")
```

## Endpoint GET /api/auth/me

Verifica y retorna datos del usuario actual:

```python
@router.get("/me")
def get_me(authorization: str = Header(default="")):
    # Decodifica JWT y retorna {email, name, picture}
```

El frontend usa este endpoint al cargar para verificar si la sesion es valida.

## Variables de entorno

| Variable | Descripcion | Default |
|----------|-------------|---------|
| `GOOGLE_CLIENT_ID` | Client ID de Google Cloud Console | (vacio) |
| `JWT_SECRET` | Clave para firmar JWT | `bff-trading-secret-change-me` |

---

**Anterior:** [SSE Scan Progress](05-Backend-SSE-Scan-Progress) | **Siguiente:** [Broker Alpaca](05-Backend-Broker-Alpaca) | **Indice:** [Home](Home)
