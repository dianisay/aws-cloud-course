# Curso AWS Cloud Computing

Curso práctico de computación en la nube con Amazon Web Services. Aprenderás desde los fundamentos teóricos hasta implementaciones reales usando Jupyter Notebooks interactivos que puedes ejecutar paso a paso.

---

## Cómo usar este repositorio

### 1. Clona el repositorio

```bash
git clone https://github.com/dianisay/aws-cloud-course.git
cd aws-cloud-course
```

### 2. Configura tu ambiente

Sigue la guía completa en [SETUP.md](SETUP.md) para:
- Instalar Python y dependencias
- Crear tu cuenta de AWS
- Configurar credenciales
- Verificar que todo funciona

### 3. Sigue el orden de los notebooks

Los notebooks están numerados. Empieza por el `01` y avanza secuencialmente.

```bash
cd notebooks
jupyter notebook
```

---

## Estructura del Curso

```
aws-cloud-course/
├── README.md              ← Estás aquí
├── SETUP.md               ← Guía de instalación paso a paso
├── GUIA_ESTUDIANTE.md     ← Cómo aprender con este material
├── requirements.txt       ← Dependencias Python
├── .gitignore
└── notebooks/
    ├── 01_computacion_en_la_nube_teoria.ipynb
    ├── 02_1_introduccion_cloud_aws.ipynb
    ├── 02_2_servidores_virtuales_ec2.ipynb
    ├── 02_3_almacenamiento_s3.ipynb
    ├── 02_4_dynamodb_lambda_fargate.ipynb
    ├── 02_5_s3_sqs_sns_eventbridge_lambda.ipynb
    ├── 02_6_apis_rest_sagemaker.ipynb
    └── 02_7_iot_core_langchain.ipynb
```

### Mapa del curso

| # | Notebook | Qué aprenderás | Duración estimada |
|---|----------|----------------|-------------------|
| 1 | Computación en la Nube (Teoría) | Tipos de nube, IaaS/PaaS/SaaS, seguridad cloud | 1.5 hrs |
| 2.1 | Introducción a AWS | Configurar boto3, regiones, AZs, servicios | 1 hr |
| 2.2 | Servidores Virtuales EC2 | Lanzar instancias, security groups, monitoreo | 2 hrs |
| 2.3 | Almacenamiento S3 | Buckets, objetos, presigned URLs, versionado | 1.5 hrs |
| 2.4 | DynamoDB + Lambda + Fargate | Base de datos NoSQL, funciones serverless | 2 hrs |
| 2.5 | SQS + SNS + EventBridge | Mensajería, eventos, pipelines event-driven | 2 hrs |
| 2.6 | APIs REST + SageMaker | Crear APIs, entrenar modelos de ML | 2.5 hrs |
| 2.7 | IoT Core + LangChain | Dispositivos IoT, LLMs con IA generativa | 2 hrs |

**Tiempo total estimado: ~14.5 horas**

---

## Temas complementarios (guías dedicadas)

Algunos temas se aprenden mejor fuera de Jupyter. Cada uno tiene su propia guía con instrucciones paso a paso:

| Tema | Guía | Contenido |
|------|------|-----------|
| VPCs y Networking | [GUIA_VPC_NETWORKING.md](GUIA_VPC_NETWORKING.md) | Crear VPCs, subnets, route tables, peering, Security Groups vs NACLs, Terraform |
| Seguridad y Compliance | [GUIA_SEGURIDAD_COMPLIANCE.md](GUIA_SEGURIDAD_COMPLIANCE.md) | IAM, MFA, CloudTrail, Security Hub, GuardDuty, KMS, AWS Config |
| Fargate (ECS) | [GUIA_FARGATE_ECS.md](GUIA_FARGATE_ECS.md) | Docker, ECR, Task Definitions, Services, ALB, Auto Scaling, rolling deploys |

---

## Reglas de oro

1. **Ejecuta las celdas en orden** - Cada celda depende de la anterior
2. **SIEMPRE ejecuta Cleanup** - Si no lo haces, te van a cobrar
3. **No tengas miedo de romper cosas** - Para eso existe el Cleanup
4. **Lee los errores** - Son parte del aprendizaje
5. **Haz los ejercicios** - No solo leas, escribe código

---

## Costos

| Servicio | Costo en Free Tier | Precaución |
|----------|-------------------|------------|
| EC2 (t3.micro) | 750 hrs/mes gratis (12 meses) | Siempre terminar instancias |
| S3 | 5 GB gratis | Eliminar buckets al terminar |
| Lambda | 1M requests/mes gratis | Sin preocupación |
| DynamoDB | 25 GB gratis | Sin preocupación |
| SQS/SNS | Tier gratuito generoso | Sin preocupación |
| SageMaker | ml.t2.medium limitado | **Eliminar endpoints inmediatamente** |
| Bedrock | Pay-per-token | ~$0.01-0.05 por lab |

**Si usas AWS Academy Learner Labs**: No te preocupes por costos, tienes créditos y la cuenta se limpia automáticamente.

---

## Problemas comunes

| Error | Solución |
|-------|----------|
| `NoCredentialsError` | Ejecuta `aws configure` |
| `AccessDeniedException` | Tu usuario IAM no tiene permisos suficientes |
| `ResourceNotFoundException` | El recurso no existe (¿ejecutaste las celdas anteriores?) |
| `BucketAlreadyExists` | Los nombres de bucket son globales, cambia el nombre |
| Bedrock no responde | Habilita el modelo en Console → Bedrock → Model Access |

---

## Contacto

Si tienes dudas sobre el material, abre un Issue en este repositorio.
