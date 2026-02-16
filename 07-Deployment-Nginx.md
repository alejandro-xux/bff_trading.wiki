# Nginx

| Campo | Valor |
|-------|-------|
| **Archivo** | `deploy/aws/setup-ec2.sh` (inline config) |
| **Config path** | `/etc/nginx/conf.d/bff-trading.conf` |
| **Rol** | Reverse proxy + static files + SSL termination |

## Proposito

Nginx sirve como capa frontal:
1. **Reverse proxy**: Redirige `/api/*` al backend (Gunicorn :8000)
2. **Static files**: Sirve el frontend React desde `/opt/bff-trading/frontend/dist`
3. **SSL termination**: Maneja HTTPS (con Let's Encrypt)
4. **Compression**: Gzip para responses
5. **Security headers**: X-Frame-Options, X-Content-Type-Options, X-XSS-Protection

## Configuracion

```nginx
server {
    listen 80;
    server_name _;

    # Security headers
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;

    # Gzip compression
    gzip on;
    gzip_types text/plain text/css application/json application/javascript;
    gzip_min_length 1000;

    # API proxy → FastAPI backend
    location /api/ {
        proxy_pass http://127.0.0.1:8000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 300s;     # Scans pueden tardar
        proxy_connect_timeout 75s;
    }

    # SSE endpoint (special handling)
    location /api/scan/progress {
        proxy_pass http://127.0.0.1:8000;
        proxy_http_version 1.1;
        proxy_set_header Connection '';   # No upgrade
        proxy_buffering off;              # No buffering para streaming
        proxy_cache off;
        chunked_transfer_encoding off;
        proxy_read_timeout 86400s;        # 24h para SSE larga
    }

    # Frontend (SPA)
    location / {
        root /opt/bff-trading/frontend/dist;
        try_files $uri $uri/ /index.html;  # SPA fallback
        expires 1d;
        add_header Cache-Control "public, immutable";
    }

    # Health check (para load balancers)
    location /health {
        access_log off;
        return 200 "OK\n";
    }
}
```

## Flujo de requests

```
Browser
  │
  ├── GET /                    → Nginx → frontend/dist/index.html
  ├── GET /assets/main.js      → Nginx → frontend/dist/assets/main.js
  ├── GET /api/summary         → Nginx → proxy → Gunicorn:8000
  ├── GET /api/scan/progress   → Nginx → proxy (SSE, no buffer)
  └── GET /api/health          → Nginx → proxy → FastAPI health
```

## SSE: Configuracion especial

Server-Sent Events requieren configuracion especifica para evitar que Nginx almacene en buffer:

| Setting | Valor | Razon |
|---------|-------|-------|
| `proxy_buffering` | off | No acumular datos antes de enviar |
| `proxy_cache` | off | No cachear stream |
| `chunked_transfer_encoding` | off | SSE no usa chunked |
| `proxy_read_timeout` | 86400s | 24h — el stream puede durar minutos |
| `Connection` header | '' (vacio) | No enviar Upgrade |

**Nota:** El header `X-Accel-Buffering: no` tambien se envia desde FastAPI como defensa adicional.

## Cache de assets

Los archivos estaticos del frontend tienen cache agresivo:

```nginx
location / {
    expires 1d;
    add_header Cache-Control "public, immutable";
}
```

Esto funciona porque Vite genera filenames con hash (ej: `main-abc123.js`), asi que cambios en el codigo generan nuevos filenames.

## Security headers

| Header | Valor | Proteccion |
|--------|-------|------------|
| X-Frame-Options | SAMEORIGIN | Previene clickjacking |
| X-Content-Type-Options | nosniff | Previene MIME sniffing |
| X-XSS-Protection | 1; mode=block | XSS filter del browser |

---

**Anterior:** [AWS EC2](07-Deployment-AWS-EC2) | **Siguiente:** [CI/CD](07-Deployment-CICD) | **Indice:** [Home](Home)
