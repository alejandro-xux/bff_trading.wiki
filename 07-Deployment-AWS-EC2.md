# AWS EC2

| Campo | Valor |
|-------|-------|
| **Archivos** | `deploy/aws/cloudformation.yaml`, `deploy/aws/setup-ec2.sh` |
| **Instancia** | t3.micro (Free Tier) |
| **AMI** | Amazon Linux 2023 |
| **Storage** | 20 GB gp3 (encrypted) |
| **Region** | us-east-1 |

## Arquitectura AWS

```
Internet
    │
    v
┌──────────────┐
│ Elastic IP   │  (IP fija, gratis si asociada)
└──────┬───────┘
       │
┌──────▼───────┐     ┌─────────────────────┐
│  Nginx (:80) │────→│ Docker (:8000)      │
│  (:443 SSL)  │     │ ├── Gunicorn (2w)   │
│              │     │ ├── FastAPI          │
│              │     │ ├── APScheduler      │
│              │     │ └── SQLite (WAL)     │
└──────────────┘     └─────────────────────┘
       │
┌──────▼───────┐
│  EBS 20GB    │  (gp3, encrypted)
│  gp3         │
└──────────────┘
```

## CloudFormation Stack

El stack crea 3 recursos:

### 1. Security Group

```yaml
SecurityGroupIngress:
  - Port 22  (SSH)     — restringido por IP
  - Port 80  (HTTP)    — abierto
  - Port 443 (HTTPS)   — abierto
```

### 2. EC2 Instance

```yaml
InstanceType: t3.micro
ImageId: Amazon Linux 2023
BlockDeviceMappings:
  - VolumeSize: 20 GB
    VolumeType: gp3
    Encrypted: true
UserData:
  - yum install docker git
  - Install Docker Compose v2.24.0
  - Install nginx
  - mkdir /opt/bff-trading
```

### 3. Elastic IP

IP publica fija asociada a la instancia. Gratis mientras la instancia este corriendo.

### Tags de costos

Todos los recursos tienen tags para tracking:

```yaml
Tags:
  - Project: xtrading
  - Environment: staging|production
  - CostCenter: xtrading-compute|network|infrastructure
  - ManagedBy: cloudformation
```

### Crear stack

```bash
./deploy/aws/create-stack.sh
# aws cloudformation create-stack \
#   --stack-name xtrading-staging \
#   --template-body file://cloudformation.yaml \
#   --parameters ParameterKey=KeyPairName,ParameterValue=my-key
```

## Setup EC2 (setup-ec2.sh)

Script para configurar una instancia EC2 desde cero:

```
[1/7] Updating system packages
[2/7] Configuring Docker
[3/7] Installing Docker Compose v2.24.0
[4/7] Creating /opt/bff-trading
[5/7] Application directory ready
[6/7] Configuring Nginx (reverse proxy)
[7/7] Creating systemd service
```

### Systemd service

```ini
[Unit]
Description=BFF Trading System
After=network.target docker.service
Requires=docker.service

[Service]
Type=simple
User=ec2-user
WorkingDirectory=/opt/bff-trading
ExecStart=/usr/local/bin/docker-compose up
ExecStop=/usr/local/bin/docker-compose down
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

Comandos:
```bash
sudo systemctl start bff-trading
sudo systemctl stop bff-trading
sudo systemctl restart bff-trading
sudo journalctl -u bff-trading -f   # Ver logs
```

## Limitaciones t3.micro

| Recurso | Limite | Impacto |
|---------|--------|---------|
| RAM | 1 GB | `SCREENER_MAX_WORKERS=3` (vs 10 en local) |
| CPU | 2 vCPU (burstable) | Scans toman ~15-20 min |
| Storage | 20 GB | DB puede crecer, monitorear |
| Network | Bajo | Rate limiter a 180 req/min |

## Costos

Ver [AWS Costs](05-Backend-AWS-Costs) para el monitoreo integrado.

```
Con Free Tier (primer ano): ~$0/mes
Sin Free Tier: ~$9.19/mes
  EC2 t3.micro: $7.59
  EBS 20GB gp3: $1.60
  Elastic IP:   $0 (asociada)
```

---

**Anterior:** [Docker](07-Deployment-Docker) | **Siguiente:** [Nginx](07-Deployment-Nginx) | **Indice:** [Home](Home)
