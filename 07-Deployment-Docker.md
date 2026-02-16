# Docker

| Campo | Valor |
|-------|-------|
| **Archivos** | `Dockerfile`, `docker-compose.yml` |
| **Base image** | `python:3.12-slim` |
| **Frontend build** | `node:20-alpine` (multi-stage) |
| **Puerto** | 8000 |

## Multi-Stage Build

El Dockerfile tiene 2 stages para optimizar el tamano de la imagen:

```
Stage 1: frontend-builder (node:20-alpine)
  ├── npm ci
  ├── npm run build
  └── Output: /app/frontend/dist/

Stage 2: python backend (python:3.12-slim)
  ├── pip install requirements.txt + gunicorn
  ├── COPY application code
  ├── COPY --from=frontend-builder /app/frontend/dist
  └── CMD gunicorn
```

### Stage 1: Frontend

```dockerfile
FROM node:20-alpine AS frontend-builder
WORKDIR /app/frontend

ARG VITE_GOOGLE_CLIENT_ID
ENV VITE_GOOGLE_CLIENT_ID=$VITE_GOOGLE_CLIENT_ID

COPY frontend/package*.json ./
RUN npm ci --silent
COPY frontend/ ./
RUN npm run build
```

**Nota:** `VITE_GOOGLE_CLIENT_ID` se pasa como build arg porque Vite lo embebe en el bundle.

### Stage 2: Backend

```dockerfile
FROM python:3.12-slim
WORKDIR /app

RUN apt-get update && apt-get install -y --no-install-recommends \
    gcc curl tzdata && rm -rf /var/lib/apt/lists/*

ENV TZ=America/New_York

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt gunicorn

COPY . .
COPY --from=frontend-builder /app/frontend/dist /app/frontend/dist

RUN mkdir -p /app/data /app/logs

EXPOSE 8000

HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
    CMD curl -f http://localhost:8000/api/health || exit 1

CMD ["gunicorn", "api.server:app", "-w", "2", "-k", "uvicorn.workers.UvicornWorker", \
     "-b", "0.0.0.0:8000", "--access-logfile", "-", "--error-logfile", "-"]
```

## Gunicorn config

| Parametro | Valor | Razon |
|-----------|-------|-------|
| Workers | 2 | t3.micro tiene 1GB RAM, 2 workers es el maximo viable |
| Worker class | UvicornWorker | FastAPI es async, necesita ASGI worker |
| Bind | 0.0.0.0:8000 | Accesible desde Nginx |

## Docker Compose

```yaml
services:
  bff-trading:
    build:
      context: .
      args:
        - VITE_GOOGLE_CLIENT_ID=${GOOGLE_CLIENT_ID}
    container_name: bff-trading
    ports:
      - "8000:8000"
    environment:
      - ALPACA_API_KEY=${ALPACA_API_KEY}
      - ALPACA_SECRET_KEY=${ALPACA_SECRET_KEY}
      - ALPACA_BASE_URL=${ALPACA_BASE_URL:-https://paper-api.alpaca.markets}
      - TRADING_MODE=${TRADING_MODE:-paper}
      - GOOGLE_CLIENT_ID=${GOOGLE_CLIENT_ID}
      - JWT_SECRET=${JWT_SECRET}
      - AWS_ACCESS_KEY_ID=${AWS_ACCESS_KEY_ID}
      - AWS_SECRET_ACCESS_KEY=${AWS_SECRET_ACCESS_KEY}
    volumes:
      - ./data:/app/data    # SQLite DB persistente
      - ./logs:/app/logs    # Logs persistentes
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/api/health"]
      interval: 30s
      timeout: 10s
      retries: 3

  nginx:
    image: nginx:alpine
    container_name: bff-nginx
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./deploy/nginx/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./deploy/nginx/ssl:/etc/nginx/ssl:ro
    depends_on:
      - bff-trading
    profiles:
      - production   # Solo se activa con --profile production
```

### Volumes

| Volume | Host | Container | Proposito |
|--------|------|-----------|-----------|
| data | `./data` | `/app/data` | SQLite DB (bff_cache.db) |
| logs | `./logs` | `/app/logs` | Log files |

Estos volumes aseguran que los datos persisten entre rebuilds.

## Comandos utiles

```bash
# Build
docker-compose build

# Run
docker-compose up -d

# Rebuild + restart
docker-compose down && docker-compose up -d --build

# Logs
docker-compose logs -f bff-trading

# Shell en container
docker exec -it bff-trading bash
```

---

**Siguiente:** [AWS EC2](07-Deployment-AWS-EC2) | **Indice:** [Home](Home)
