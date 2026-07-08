# Guía: Despliegue con AWS Fargate (ECS)

Guía práctica paso a paso para desplegar aplicaciones containerizadas en AWS Fargate. Este tema se trabaja fuera de notebooks porque el ciclo completo (build → push → deploy) involucra Docker, registros de imágenes y tiempos de espera largos.

---

## ¿Qué es Fargate?

Fargate es un motor de cómputo **serverless para containers**. Ejecutas containers sin gestionar servidores.

```
                    ┌─────────────────────────────────────────┐
                    │              AWS ECS                      │
                    │                                           │
┌────────┐         │  ┌─────────┐    ┌─────────────────────┐  │
│ Docker  │──push──▶│  │   ECR   │    │     Fargate         │  │
│ Image   │         │  │(registry)│──▶│  ┌────┐ ┌────┐     │  │
└────────┘         │  └─────────┘    │  │Task│ │Task│ ... │  │
                    │                   │  └────┘ └────┘     │  │
                    │                   └─────────────────────┘  │
                    │                                           │
                    │  ┌─────────────────────────────────────┐  │
                    │  │ Service (mantiene N tasks running)  │  │
                    │  └─────────────────────────────────────┘  │
                    └─────────────────────────────────────────┘
```

### Conceptos clave

| Concepto | Qué es | Analogía |
|----------|--------|----------|
| **Cluster** | Agrupación lógica de servicios | El edificio |
| **Task Definition** | Blueprint del container (imagen, CPU, RAM, puertos) | Plano arquitectónico |
| **Task** | Container ejecutándose | Una oficina funcionando |
| **Service** | Gestiona N tasks (auto-scaling, health checks) | El administrador |
| **ECR** | Registro de imágenes Docker de AWS | Tu almacén de planos |

### Fargate vs EC2 launch type

| Aspecto | Fargate | EC2 |
|---------|---------|-----|
| Gestión de servidores | No | Sí (tú manejas las instancias) |
| Pricing | Por vCPU + RAM por segundo | Por instancia EC2 |
| Escalamiento | Automático, sin pre-provisionar | Debes gestionar el capacity |
| Ideal para | Microservicios, batch jobs | Workloads predecibles, GPU |

---

## Prerequisitos

### Instalar Docker Desktop

**Windows:**
1. Descarga desde [docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop)
2. Instala y reinicia
3. Verifica:
```powershell
docker --version
docker run hello-world
```

**Mac:**
```bash
brew install --cask docker
# Abre Docker Desktop desde Applications
docker --version
```

**Linux:**
```bash
sudo apt update
sudo apt install docker.io docker-compose-v2
sudo usermod -aG docker $USER
# Cierra y reabre terminal
docker --version
```

### Verificar AWS CLI
```bash
aws --version
aws sts get-caller-identity
```

---

## Lab 1: Desplegar una aplicación web en Fargate

### Paso 1: Crear la aplicación

Crea una carpeta `fargate-app/` con estos archivos:

**app.py:**
```python
from flask import Flask, jsonify
import os
import socket
from datetime import datetime

app = Flask(__name__)

@app.route('/')
def home():
    return jsonify({
        'message': 'Hola desde Fargate!',
        'hostname': socket.gethostname(),
        'timestamp': datetime.now().isoformat(),
        'version': os.environ.get('APP_VERSION', '1.0')
    })

@app.route('/health')
def health():
    return jsonify({'status': 'healthy'}), 200

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=8080)
```

**requirements.txt:**
```
flask==3.0.0
gunicorn==21.2.0
```

**Dockerfile:**
```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

EXPOSE 8080

CMD ["gunicorn", "--bind", "0.0.0.0:8080", "--workers", "2", "app:app"]
```

### Paso 2: Build y test local

```bash
cd fargate-app

# Build
docker build -t curso-aws-app .

# Test local
docker run -p 8080:8080 curso-aws-app

# En otro terminal:
curl http://localhost:8080
# {"message":"Hola desde Fargate!","hostname":"abc123",...}

# Detener: Ctrl+C
```

### Paso 3: Crear repositorio ECR

```bash
# Crear repositorio en ECR
aws ecr create-repository \
    --repository-name curso-aws-app \
    --region us-east-1

# Obtener URI del repositorio (guárdalo)
ECR_URI=$(aws ecr describe-repositories \
    --repository-names curso-aws-app \
    --query 'repositories[0].repositoryUri' \
    --output text)

echo "ECR URI: $ECR_URI"
```

### Paso 4: Push imagen a ECR

```bash
# Login en ECR
aws ecr get-login-password --region us-east-1 | \
    docker login --username AWS --password-stdin $ECR_URI

# Tag la imagen
docker tag curso-aws-app:latest $ECR_URI:latest
docker tag curso-aws-app:latest $ECR_URI:v1

# Push
docker push $ECR_URI:latest
docker push $ECR_URI:v1

echo "Imagen subida exitosamente a ECR"
```

### Paso 5: Crear el Cluster ECS

**Opción A - CLI:**
```bash
aws ecs create-cluster \
    --cluster-name curso-aws-cluster \
    --capacity-providers FARGATE \
    --default-capacity-provider-strategy capacityProvider=FARGATE,weight=1
```

**Opción B - Consola:**
1. **Console → ECS → Clusters → Create Cluster**
2. Nombre: `curso-aws-cluster`
3. Infrastructure: **AWS Fargate** (solo Fargate)
4. Click Create

### Paso 6: Crear Task Definition

**Opción A - CLI (crear archivo `task-definition.json`):**
```json
{
    "family": "curso-aws-app",
    "networkMode": "awsvpc",
    "requiresCompatibilities": ["FARGATE"],
    "cpu": "256",
    "memory": "512",
    "executionRoleArn": "arn:aws:iam::TU_ACCOUNT_ID:role/ecsTaskExecutionRole",
    "containerDefinitions": [
        {
            "name": "app",
            "image": "TU_ACCOUNT_ID.dkr.ecr.us-east-1.amazonaws.com/curso-aws-app:latest",
            "portMappings": [
                {
                    "containerPort": 8080,
                    "protocol": "tcp"
                }
            ],
            "environment": [
                {"name": "APP_VERSION", "value": "1.0"}
            ],
            "logConfiguration": {
                "logDriver": "awslogs",
                "options": {
                    "awslogs-group": "/ecs/curso-aws-app",
                    "awslogs-region": "us-east-1",
                    "awslogs-stream-prefix": "ecs"
                }
            },
            "healthCheck": {
                "command": ["CMD-SHELL", "curl -f http://localhost:8080/health || exit 1"],
                "interval": 30,
                "timeout": 5,
                "retries": 3,
                "startPeriod": 60
            }
        }
    ]
}
```

Registrar:
```bash
aws ecs register-task-definition \
    --cli-input-json file://task-definition.json
```

**Opción B - Consola:**
1. **ECS → Task Definitions → Create new**
2. Family: `curso-aws-app`
3. Launch type: Fargate
4. CPU: 0.25 vCPU | Memory: 0.5 GB
5. Container:
   - Name: `app`
   - Image URI: `<tu-ECR-URI>:latest`
   - Port: 8080
6. Click Create

### Paso 7: Crear el ecsTaskExecutionRole (si no existe)

```bash
# Crear el role
aws iam create-role \
    --role-name ecsTaskExecutionRole \
    --assume-role-policy-document '{
        "Version": "2012-10-17",
        "Statement": [{
            "Effect": "Allow",
            "Principal": {"Service": "ecs-tasks.amazonaws.com"},
            "Action": "sts:AssumeRole"
        }]
    }'

# Adjuntar política
aws iam attach-role-policy \
    --role-name ecsTaskExecutionRole \
    --policy-arn arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy
```

### Paso 8: Crear el Service

**Opción A - CLI:**
```bash
aws ecs create-service \
    --cluster curso-aws-cluster \
    --service-name curso-aws-service \
    --task-definition curso-aws-app \
    --desired-count 2 \
    --launch-type FARGATE \
    --network-configuration '{
        "awsvpcConfiguration": {
            "subnets": ["subnet-xxxxx", "subnet-yyyyy"],
            "securityGroups": ["sg-xxxxx"],
            "assignPublicIp": "ENABLED"
        }
    }'
```

**Opción B - Consola:**
1. **ECS → Clusters → curso-aws-cluster → Services → Create**
2. Launch type: FARGATE
3. Task definition: `curso-aws-app` (latest)
4. Service name: `curso-aws-service`
5. Desired tasks: `2`
6. Networking:
   - VPC: Tu VPC
   - Subnets: Públicas (para acceso directo) o privadas (con ALB)
   - Security Group: Permitir inbound TCP 8080
   - Public IP: ENABLED (si no usas ALB)
7. Click Create

### Paso 9: Verificar el despliegue

```bash
# Ver estado del service
aws ecs describe-services \
    --cluster curso-aws-cluster \
    --services curso-aws-service \
    --query 'services[0].{status:status,running:runningCount,desired:desiredCount}'

# Listar tasks
aws ecs list-tasks \
    --cluster curso-aws-cluster \
    --service-name curso-aws-service

# Obtener IP pública de una task
TASK_ARN=$(aws ecs list-tasks --cluster curso-aws-cluster --service curso-aws-service --query 'taskArns[0]' --output text)

aws ecs describe-tasks \
    --cluster curso-aws-cluster \
    --tasks $TASK_ARN \
    --query 'tasks[0].attachments[0].details[?name==`networkInterfaceId`].value' \
    --output text
```

O simplemente ve a la consola:
1. **ECS → Clusters → curso-aws-cluster → Tasks**
2. Click en una task
3. En "Network" verás la IP pública
4. Abre `http://<IP>:8080` en el navegador

---

## Lab 2: Agregar un Application Load Balancer (ALB)

En producción nunca expones las tasks directamente. Usas un ALB.

### Paso 1: Crear ALB

1. **EC2 → Load Balancers → Create → Application Load Balancer**
2. Nombre: `curso-aws-alb`
3. Scheme: Internet-facing
4. Listeners: HTTP:80
5. AZs: Selecciona 2+ subnets públicas
6. Security Group: Permitir HTTP (80) desde 0.0.0.0/0

### Paso 2: Crear Target Group

1. **EC2 → Target Groups → Create**
2. Target type: **IP addresses** (requerido para Fargate)
3. Nombre: `curso-aws-tg`
4. Protocol: HTTP, Port: 8080
5. Health check path: `/health`
6. Click Create (no registres targets manualmente, ECS lo hace)

### Paso 3: Configurar listener del ALB

1. **Load Balancers → curso-aws-alb → Listeners → HTTP:80**
2. Default action: Forward to `curso-aws-tg`

### Paso 4: Actualizar el Service con ALB

1. **ECS → Services → curso-aws-service → Update**
2. Load balancing:
   - Type: Application Load Balancer
   - ALB: `curso-aws-alb`
   - Container: `app:8080`
   - Target group: `curso-aws-tg`
3. Click Update

### Paso 5: Verificar

```bash
ALB_DNS=$(aws elbv2 describe-load-balancers \
    --names curso-aws-alb \
    --query 'LoadBalancers[0].DNSName' \
    --output text)

echo "Accede a: http://$ALB_DNS"
curl http://$ALB_DNS
```

Haz múltiples requests y verás que el `hostname` cambia (el ALB balancea entre tasks).

---

## Lab 3: Auto Scaling

### Configurar scaling automático

```bash
# Registrar scalable target
aws application-autoscaling register-scalable-target \
    --service-namespace ecs \
    --scalable-dimension ecs:service:DesiredCount \
    --resource-id service/curso-aws-cluster/curso-aws-service \
    --min-capacity 2 \
    --max-capacity 10

# Crear política de scaling por CPU
aws application-autoscaling put-scaling-policy \
    --service-namespace ecs \
    --scalable-dimension ecs:service:DesiredCount \
    --resource-id service/curso-aws-cluster/curso-aws-service \
    --policy-name cpu-scaling \
    --policy-type TargetTrackingScaling \
    --target-tracking-scaling-policy-configuration '{
        "TargetValue": 70.0,
        "PredefinedMetricSpecification": {
            "PredefinedMetricType": "ECSServiceAverageCPUUtilization"
        },
        "ScaleInCooldown": 300,
        "ScaleOutCooldown": 60
    }'
```

Esto escala automáticamente:
- Agrega tasks cuando CPU > 70%
- Reduce tasks cuando CPU baja (mínimo 2, máximo 10)

---

## Lab 4: Despliegue con nueva versión (Rolling Update)

### Paso 1: Modificar la app

Cambia `app.py`:
```python
'version': os.environ.get('APP_VERSION', '2.0')  # Cambio de versión
```

### Paso 2: Build y push nueva versión

```bash
docker build -t curso-aws-app .
docker tag curso-aws-app:latest $ECR_URI:latest
docker tag curso-aws-app:latest $ECR_URI:v2
docker push $ECR_URI:latest
docker push $ECR_URI:v2
```

### Paso 3: Actualizar la Task Definition

Crea una nueva revisión de la task definition con la imagen `:v2` o simplemente con `:latest` (si ya hiciste push de la nueva).

```bash
# Si usas :latest, fuerza nuevo deployment
aws ecs update-service \
    --cluster curso-aws-cluster \
    --service curso-aws-service \
    --force-new-deployment
```

### Paso 4: Observar el rolling update

```bash
# Monitorear
watch -n 5 "aws ecs describe-services \
    --cluster curso-aws-cluster \
    --services curso-aws-service \
    --query 'services[0].deployments[*].{status:status,running:runningCount,desired:desiredCount,taskDef:taskDefinition}' \
    --output table"
```

Verás:
1. Primero: 2 tasks OLD (PRIMARY) + 0 tasks NEW (ACTIVE)
2. Después: 2 tasks OLD + 2 tasks NEW (arrancando)
3. Luego: 0 tasks OLD + 2 tasks NEW (completado)

---

## Lab 5: Ver logs

```bash
# Crear log group (si no existe)
aws logs create-log-group --log-group-name /ecs/curso-aws-app

# Ver logs recientes
aws logs tail /ecs/curso-aws-app --follow

# O en la consola:
# ECS → Cluster → Task → Logs tab
```

---

## Cleanup completo

**IMPORTANTE**: Fargate cobra por segundo de vCPU + RAM. Elimina todo al terminar.

```bash
# 1. Eliminar el Service (esto termina las tasks)
aws ecs update-service \
    --cluster curso-aws-cluster \
    --service curso-aws-service \
    --desired-count 0

aws ecs delete-service \
    --cluster curso-aws-cluster \
    --service curso-aws-service \
    --force

# 2. Eliminar ALB y Target Group
ALB_ARN=$(aws elbv2 describe-load-balancers --names curso-aws-alb --query 'LoadBalancers[0].LoadBalancerArn' --output text)
TG_ARN=$(aws elbv2 describe-target-groups --names curso-aws-tg --query 'TargetGroups[0].TargetGroupArn' --output text)

aws elbv2 delete-load-balancer --load-balancer-arn $ALB_ARN
sleep 30
aws elbv2 delete-target-group --target-group-arn $TG_ARN

# 3. Deregistrar Task Definition
aws ecs deregister-task-definition --task-definition curso-aws-app:1

# 4. Eliminar Cluster
aws ecs delete-cluster --cluster curso-aws-cluster

# 5. Eliminar imágenes de ECR
aws ecr delete-repository \
    --repository-name curso-aws-app \
    --force

# 6. Eliminar Log Group
aws logs delete-log-group --log-group-name /ecs/curso-aws-app

echo "Cleanup completo"
```

### Desde la consola (más visual):
1. ECS → Services → Delete service
2. ECS → Clusters → Delete cluster
3. EC2 → Load Balancers → Delete
4. EC2 → Target Groups → Delete
5. ECR → Repositories → Delete
6. CloudWatch → Log Groups → Delete

---

## Costos de referencia

| Recurso | Costo aproximado |
|---------|-----------------|
| Fargate (0.25 vCPU + 0.5GB) | ~$0.012/hora por task |
| 2 tasks corriendo 24/7 | ~$17/mes |
| ALB | ~$16/mes + $0.008 por conexión |
| ECR | $0.10/GB almacenamiento |
| NAT Gateway (si usas subnet privada) | ~$32/mes |

**Para el lab**: Si corres 2 horas, el costo es < $0.10

---

## Comparativa: Cuándo usar cada opción

| Necesidad | Servicio | Por qué |
|-----------|----------|---------|
| Función corta (< 15 min) | Lambda | Más simple, sin containers |
| Microservicio web | Fargate | Serverless, auto-scaling |
| Aplicación stateful/legacy | EC2 | Control total del servidor |
| ML training con GPU | EC2 (GPU) o SageMaker | Fargate no soporta GPU |
| Batch jobs paralelos | Fargate + Step Functions | Escala a 0 cuando no hay trabajo |
| Kubernetes | EKS con Fargate | Compatibilidad K8s sin gestionar nodos |

---

## Recursos adicionales

- [ECS Workshop](https://ecsworkshop.com/)
- [Fargate Getting Started Guide](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/getting-started-fargate.html)
- [ECS Best Practices](https://docs.aws.amazon.com/AmazonECS/latest/bestpracticesguide/)
- [Docker Fundamentals (si necesitas repasar)](https://docs.docker.com/get-started/)
- [AWS Copilot CLI](https://aws.github.io/copilot-cli/) - CLI que simplifica el deploy a Fargate (automatiza todo lo de esta guía)
