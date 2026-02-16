# CI/CD (GitHub Actions)

| Campo | Valor |
|-------|-------|
| **Archivo** | `.github/workflows/deploy.yml` |
| **Trigger** | Push a `master` + manual dispatch |
| **Target** | `oceantides.ai` (EC2) |
| **Metodo** | rsync + Docker rebuild |

## Pipeline

```
GitHub (push to master)
       │
       v
┌──────────────────┐
│ 1. Checkout code │
├──────────────────┤
│ 2. Setup SSH key │
├──────────────────┤
│ 3. rsync to EC2  │──→  /opt/bff-trading/
├──────────────────┤
│ 4. Docker rebuild│──→  docker-compose down + up --build
├──────────────────┤
│ 5. Health check  │──→  curl https://oceantides.ai/api/health
├──────────────────┤
│ 6. Notify failure│  (solo si falla)
└──────────────────┘
```

## Workflow completo

```yaml
name: Deploy to Production

on:
  push:
    branches: [master]
  workflow_dispatch:  # Permite ejecutar manualmente

env:
  SERVER_HOST: oceantides.ai
  SERVER_USER: ec2-user
  APP_PATH: /opt/bff-trading
```

### Step 1-2: Checkout + SSH

```yaml
- name: Checkout code
  uses: actions/checkout@v4

- name: Setup SSH key
  run: |
    mkdir -p ~/.ssh
    echo "${{ secrets.SSH_PRIVATE_KEY }}" > ~/.ssh/deploy_key
    chmod 600 ~/.ssh/deploy_key
    ssh-keyscan -H ${{ env.SERVER_HOST }} >> ~/.ssh/known_hosts
```

### Step 3: Deploy via rsync

```yaml
- name: Deploy via rsync
  run: |
    rsync -avz --delete \
      --exclude '.git' \
      --exclude 'node_modules' \
      --exclude '__pycache__' \
      --exclude 'data/*.db' \
      --exclude 'data/*.json' \
      --exclude '.env' \
      --exclude 'logs/*' \
      --exclude 'venv' \
      -e "ssh -i ~/.ssh/deploy_key" \
      ./ ${{ env.SERVER_USER }}@${{ env.SERVER_HOST }}:${{ env.APP_PATH }}/
```

**Exclusiones criticas:**
- `data/*.db` — No sobreescribir la base de datos de produccion
- `data/*.json` — No sobreescribir status/funnel
- `.env` — No sobreescribir credenciales
- `logs/*` — Preservar historial de logs

### Step 4: Docker rebuild

```yaml
- name: Rebuild and restart Docker
  run: |
    ssh -i ~/.ssh/deploy_key \
      ${{ env.SERVER_USER }}@${{ env.SERVER_HOST }} \
      "cd ${{ env.APP_PATH }} && docker-compose down && docker-compose up -d --build"
```

### Step 5: Health check

```yaml
- name: Health check
  run: |
    sleep 30
    curl -f https://${{ env.SERVER_HOST }}/api/health || exit 1
```

Espera 30 segundos para que el container arranque, luego verifica.

## GitHub Secrets

| Secret | Descripcion |
|--------|-------------|
| `SSH_PRIVATE_KEY` | Clave privada PEM para SSH al EC2 |

## Flujo alternativo: deploy.sh (manual)

Para deploys manuales sin GitHub Actions:

```bash
./deploy/aws/deploy.sh --host 54.123.45.67 --key ~/.ssh/my-key.pem

# Steps:
# [1/6] Testing SSH connection
# [2/6] Checking server setup (auto-runs setup-ec2.sh if needed)
# [3/6] Creating deployment package (rsync + tar)
# [4/6] Uploading to EC2 (scp)
# [5/6] Extracting and setting up
# [6/6] Building Docker image and starting service
```

## Downtime

El deploy actual tiene **breve downtime** durante el rebuild:

```
docker-compose down    ← ~2s downtime inicia
docker-compose up -d --build  ← ~30-60s build
                       ← servicio disponible
```

Total: ~30-60 segundos de downtime por deploy.

---

**Anterior:** [Nginx](07-Deployment-Nginx) | **Siguiente:** [AWS Costs Infra](07-Deployment-AWS-Costs-Infra) | **Indice:** [Home](Home)
