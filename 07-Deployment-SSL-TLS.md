# SSL/TLS

| Campo | Valor |
|-------|-------|
| **Dominio** | oceantides.ai |
| **Certificado** | Let's Encrypt (gratis) |
| **Terminacion** | Nginx |

## Arquitectura SSL

```
Browser
  │ HTTPS (:443)
  v
┌──────────────┐
│    Nginx     │  ← SSL termination aqui
│  (:80/:443)  │
└──────┬───────┘
       │ HTTP (:8000)  ← Trafico interno sin cifrar
       v
┌──────────────┐
│   Docker     │
│  (Gunicorn)  │
└──────────────┘
```

## Configuracion Nginx con SSL

```nginx
# Redireccion HTTP → HTTPS
server {
    listen 80;
    server_name oceantides.ai;
    return 301 https://$server_name$request_uri;
}

# HTTPS
server {
    listen 443 ssl http2;
    server_name oceantides.ai;

    ssl_certificate /etc/letsencrypt/live/oceantides.ai/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/oceantides.ai/privkey.pem;

    # SSL settings
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_prefer_server_ciphers on;
    ssl_ciphers 'ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256...';

    # HSTS
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;

    # ... (misma config de proxy/static que la version HTTP)
}
```

## Let's Encrypt setup

```bash
# Instalar certbot
sudo yum install -y certbot python3-certbot-nginx

# Obtener certificado
sudo certbot --nginx -d oceantides.ai

# Renovacion automatica (cron)
sudo certbot renew --dry-run
```

Certbot agrega automaticamente la configuracion SSL a Nginx y configura renovacion automatica (cada 60 dias).

## Verificacion

```bash
# Verificar certificado
curl -I https://oceantides.ai

# Verificar renovacion
sudo certbot certificates
```

## Docker Compose (modo produccion)

El servicio nginx en docker-compose monta los certificados:

```yaml
nginx:
  image: nginx:alpine
  ports:
    - "80:80"
    - "443:443"
  volumes:
    - ./deploy/nginx/ssl:/etc/nginx/ssl:ro
  profiles:
    - production
```

**Nota actual:** En la implementacion actual, Nginx corre directamente en el host (no en Docker), lo que simplifica el acceso a los certificados de Let's Encrypt.

---

**Anterior:** [AWS Costs Infra](07-Deployment-AWS-Costs-Infra) | **Siguiente:** [Backup y Recovery](07-Deployment-Backup-Recovery) | **Indice:** [Home](Home)
