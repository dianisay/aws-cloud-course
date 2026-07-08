# Curso AWS Cloud - Notebooks

Curso práctico de computación en la nube con AWS, diseñado para enseñar desde conceptos fundamentales hasta implementaciones avanzadas usando Jupyter Notebooks interactivos.

## Estructura del Curso

### Módulo 1: Fundamentos Teóricos
| Notebook | Tema | Tipo |
|----------|------|------|
| `01_computacion_en_la_nube_teoria.ipynb` | Tipos de nube, Modelos de servicio, Seguridad cloud | Teórico + Visualizaciones |

### Módulo 2: AWS Práctico
| Notebook | Tema | Servicios AWS |
|----------|------|---------------|
| `02_1_introduccion_cloud_aws.ipynb` | Configuración, regiones, AZs | IAM, STS |
| `02_2_servidores_virtuales_ec2.ipynb` | Instancias, Security Groups, ciclo de vida | EC2, VPC, CloudWatch |
| `02_3_almacenamiento_s3.ipynb` | Buckets, objetos, versionado, lifecycle | S3 |
| `02_4_dynamodb_lambda_fargate.ipynb` | NoSQL, serverless, containers | DynamoDB, Lambda, Fargate |
| `02_5_s3_sqs_sns_eventbridge_lambda.ipynb` | Mensajería, eventos, pipelines | SQS, SNS, EventBridge, Lambda |
| `02_6_apis_rest_sagemaker.ipynb` | APIs REST, Machine Learning | API Gateway, SageMaker |
| `02_7_iot_core_langchain.ipynb` | IoT, LLMs, AI generativa | IoT Core, Bedrock, LangChain |

## Prerequisitos

- Python 3.8+
- Cuenta de AWS (Free Tier o AWS Academy)
- AWS CLI configurado (`aws configure`)

## Instalación

```bash
git clone <repo-url>
cd aws-cloud-course
pip install -r requirements.txt
```

## Configuración de AWS

```bash
# Instalar AWS CLI
# https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html

# Configurar credenciales
aws configure
# AWS Access Key ID: <tu-key>
# AWS Secret Access Key: <tu-secret>
# Default region name: us-east-1
# Default output format: json
```

## Uso

```bash
cd notebooks
jupyter notebook
```

Cada notebook sigue la estructura:
1. Explicación teórica con diagramas
2. Código ejecutable paso a paso
3. Sección de Cleanup (eliminar recursos)
4. Ejercicio práctico

## Costos

- La mayoría de labs caben en **AWS Free Tier**
- Los notebooks de SageMaker y Bedrock pueden generar costos adicionales
- **SIEMPRE ejecuta la sección de Cleanup** al finalizar cada notebook
- Considera usar AWS Academy Learner Labs para entornos sandbox

## Autor

Curso de AWS Cloud Computing
