# Guía: Seguridad y Compliance en AWS

Guía práctica paso a paso para implementar seguridad en la nube. Este tema se trabaja principalmente en la consola de AWS porque requiere navegar dashboards, revisar findings y configurar políticas complejas de forma visual.

---

## Modelo de Responsabilidad Compartida

```
┌─────────────────────────────────────────────────────────────────┐
│                    RESPONSABILIDAD DEL CLIENTE                    │
│                   "Seguridad EN la nube"                         │
│                                                                  │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │ Datos del cliente (cifrado, clasificación)                │  │
│  ├───────────────────────────────────────────────────────────┤  │
│  │ Gestión de identidad y acceso (IAM)                       │  │
│  ├───────────────────────────────────────────────────────────┤  │
│  │ Configuración del SO, red y firewall                      │  │
│  ├───────────────────────────────────────────────────────────┤  │
│  │ Cifrado cliente/servidor, protección de tráfico           │  │
│  └───────────────────────────────────────────────────────────┘  │
├─────────────────────────────────────────────────────────────────┤
│                    RESPONSABILIDAD DE AWS                         │
│                   "Seguridad DE la nube"                         │
│                                                                  │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │ Software: Compute, Storage, Database, Networking          │  │
│  ├───────────────────────────────────────────────────────────┤  │
│  │ Hardware/Infraestructura global                           │  │
│  ├───────────────────────────────────────────────────────────┤  │
│  │ Regiones, AZs, Edge Locations                             │  │
│  └───────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Lab 1: IAM - Identity and Access Management

IAM es el servicio más importante de seguridad. Controla QUIÉN puede hacer QUÉ en tu cuenta.

### Conceptos clave

| Concepto | Qué es | Ejemplo |
|----------|--------|---------|
| **User** | Identidad individual | `dev-carlos` |
| **Group** | Colección de users | `Developers`, `Admins` |
| **Role** | Identidad asumible (sin password) | `LambdaExecutionRole` |
| **Policy** | Documento JSON que define permisos | `AmazonS3ReadOnly` |

### Paso 1: Crear estructura IAM

1. **Console → IAM → User Groups → Create Group**

Crea estos grupos:

| Grupo | Política a adjuntar | Propósito |
|-------|---------------------|-----------|
| `Admins` | `AdministratorAccess` | Acceso total |
| `Developers` | `PowerUserAccess` | Todo excepto IAM/Billing |
| `ReadOnly` | `ReadOnlyAccess` | Solo lectura |
| `S3Users` | `AmazonS3FullAccess` | Solo S3 |

2. **IAM → Users → Create User**

| Usuario | Grupo | Access Type |
|---------|-------|-------------|
| `admin-diana` | Admins | Console + CLI |
| `dev-carlos` | Developers | Console + CLI |
| `viewer-ana` | ReadOnly | Console only |
| `app-worker` | S3Users | CLI only (programmatic) |

### Paso 2: Crear una política personalizada (Custom Policy)

1. **IAM → Policies → Create Policy**
2. Cambia a **JSON** y pega:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AllowS3BucketSpecific",
            "Effect": "Allow",
            "Action": [
                "s3:GetObject",
                "s3:PutObject",
                "s3:ListBucket"
            ],
            "Resource": [
                "arn:aws:s3:::mi-bucket-produccion",
                "arn:aws:s3:::mi-bucket-produccion/*"
            ]
        },
        {
            "Sid": "DenyDeleteAnything",
            "Effect": "Deny",
            "Action": [
                "s3:DeleteObject",
                "s3:DeleteBucket"
            ],
            "Resource": "*"
        }
    ]
}
```

3. Nombre: `CustomS3ReadWriteNoDeletion`
4. Adjúntala a un usuario o grupo

### Paso 3: Habilitar MFA

1. **IAM → Users → tu usuario → Security credentials**
2. **MFA device → Assign MFA device**
3. Selecciona "Authenticator app"
4. Escanea el QR con Google Authenticator o Authy
5. Ingresa 2 códigos consecutivos
6. MFA activado

### Paso 4: Crear una policy que REQUIERA MFA

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "DenyAllExceptMFASignIn",
            "Effect": "Deny",
            "NotAction": [
                "iam:CreateVirtualMFADevice",
                "iam:EnableMFADevice",
                "iam:GetUser",
                "iam:ListMFADevices",
                "iam:ListVirtualMFADevices",
                "iam:ResyncMFADevice",
                "sts:GetSessionToken"
            ],
            "Resource": "*",
            "Condition": {
                "BoolIfExists": {
                    "aws:MultiFactorAuthPresent": "false"
                }
            }
        }
    ]
}
```

Esto bloquea TODO si el usuario no tiene MFA activo.

---

## Lab 2: AWS CloudTrail - Auditoría

CloudTrail registra TODAS las llamadas API en tu cuenta (quién hizo qué, cuándo, desde dónde).

### Paso 1: Verificar CloudTrail

1. **Console → CloudTrail → Dashboard**
2. Debería haber un trail por defecto
3. Si no: **Create Trail**
   - Name: `curso-aws-trail`
   - Storage: Create new S3 bucket
   - Log type: Management events (all)
   - Click Create

### Paso 2: Explorar eventos

1. **CloudTrail → Event History**
2. Filtra por:
   - Event name: `RunInstances` (quién lanzó EC2)
   - Event name: `ConsoleLogin` (quién se logueó)
   - User name: `dev-carlos` (qué hizo este usuario)
3. Haz clic en un evento para ver el detalle JSON completo

### Paso 3: Crear una alerta de seguridad

1. **CloudTrail → Create Trail → Enable CloudWatch Logs**
2. **CloudWatch → Log Groups → tu trail**
3. **CloudWatch → Alarms → Create**
   - Metric: Filtrar por `ConsoleSignIn` con `errorMessage` (login fallido)
   - Threshold: >= 3 en 5 minutos
   - Action: Enviar email vía SNS

Esto te alerta cuando alguien intenta acceder y falla 3+ veces.

---

## Lab 3: AWS Security Hub

Security Hub es un **dashboard centralizado** que agrega findings de múltiples servicios de seguridad.

### Paso 1: Habilitar Security Hub

1. **Console → Security Hub → Go to Security Hub**
2. Click **Enable Security Hub**
3. Habilita los estándares:
   - AWS Foundational Security Best Practices
   - CIS AWS Foundations Benchmark

Espera ~30 minutos para que genere findings iniciales.

### Paso 2: Revisar findings

1. **Security Hub → Findings**
2. Ordena por **Severity** (Critical → High → Medium)
3. Findings comunes que verás:

| Finding | Severidad | Qué significa |
|---------|-----------|---------------|
| Root account MFA not enabled | CRITICAL | El usuario root no tiene MFA |
| S3 bucket public access | HIGH | Un bucket es accesible públicamente |
| Security group allows 0.0.0.0/0 | MEDIUM | Un SG permite tráfico de cualquier IP |
| CloudTrail not enabled in all regions | MEDIUM | No auditas todas las regiones |
| EBS volume not encrypted | LOW | Un disco no tiene cifrado |

### Paso 3: Remediar findings

Para cada finding:
1. Click en el finding para ver detalle
2. Lee la **Remediation** sugerida
3. Ejecuta la remediación (el finding te lleva directamente al recurso)
4. Marca como "Resolved" si lo arreglaste

---

## Lab 4: Amazon GuardDuty - Detección de amenazas

GuardDuty analiza logs (CloudTrail, VPC Flow Logs, DNS) para detectar comportamiento malicioso usando ML.

### Paso 1: Habilitar GuardDuty

1. **Console → GuardDuty → Get Started → Enable GuardDuty**
2. Actívalo (es gratis los primeros 30 días)

### Paso 2: Generar findings de prueba

1. **GuardDuty → Settings → Generate sample findings**
2. Espera ~5 minutos
3. **GuardDuty → Findings**

### Paso 3: Explorar findings de ejemplo

Verás cosas como:
- `Recon:EC2/PortProbeUnprotectedPort` - Alguien escaneando puertos
- `UnauthorizedAccess:EC2/SSHBruteForce` - Ataque de fuerza bruta SSH
- `CryptoCurrency:EC2/BitcoinTool.B` - Minería de crypto no autorizada
- `Trojan:EC2/BlackholeTraffic` - Tráfico hacia IPs maliciosas

### Paso 4: Configurar notificaciones automáticas

1. **EventBridge → Rules → Create Rule**
   - Source: GuardDuty
   - Event pattern: GuardDuty Finding
   - Filter: Severity >= HIGH
2. Target: SNS Topic → tu email

Ahora recibes email cuando GuardDuty detecta algo grave.

---

## Lab 5: Cifrado de datos

### Cifrado en reposo (at rest)

**S3:**
1. **S3 → Bucket → Properties → Default Encryption**
2. Selecciona SSE-S3 (Server-Side Encryption con claves de Amazon)
3. O SSE-KMS para usar tu propia clave en KMS

**EBS:**
1. **EC2 → Volumes → Create Volume**
2. Marca "Encrypted"
3. Selecciona KMS key

**RDS:**
1. Al crear la DB: marca "Enable encryption"
2. NO se puede habilitar después de creada (debes migrar)

### Cifrado en tránsito (in transit)

**Forzar HTTPS en S3:**
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "ForceHTTPS",
            "Effect": "Deny",
            "Principal": "*",
            "Action": "s3:*",
            "Resource": [
                "arn:aws:s3:::mi-bucket",
                "arn:aws:s3:::mi-bucket/*"
            ],
            "Condition": {
                "Bool": {
                    "aws:SecureTransport": "false"
                }
            }
        }
    ]
}
```

### AWS KMS (Key Management Service)

1. **Console → KMS → Create Key**
   - Type: Symmetric
   - Usage: Encrypt and decrypt
   - Alias: `curso-aws-key`
   - Key administrators: tu usuario
   - Key users: tu usuario + roles de servicios

---

## Lab 6: AWS Config - Compliance continuo

AWS Config monitorea la configuración de tus recursos y evalúa si cumplen con reglas definidas.

### Paso 1: Habilitar AWS Config

1. **Console → AWS Config → Get Started**
2. Recording: All resources
3. S3 bucket: Create new
4. AWS Config role: Create new
5. Click "Next" → selecciona reglas

### Paso 2: Agregar reglas de compliance

Selecciona estas reglas recomendadas:

| Regla | Qué verifica |
|-------|-------------|
| `s3-bucket-public-read-prohibited` | Ningún bucket S3 es público |
| `ec2-instance-no-public-ip` | Instancias en subnets privadas sin IP pública |
| `encrypted-volumes` | Todos los EBS están cifrados |
| `iam-root-access-key-check` | El root user no tiene access keys |
| `mfa-enabled-for-iam-console-access` | Todos los users de consola tienen MFA |
| `rds-instance-public-access-check` | RDS no es accesible públicamente |
| `restricted-ssh` | SSH no está abierto a 0.0.0.0/0 |

### Paso 3: Revisar compliance

1. **AWS Config → Rules**
2. Cada regla muestra: Compliant / Non-compliant
3. Click en una regla non-compliant para ver qué recursos violan
4. Click en el recurso para ir directamente a remediarlo

---

## Checklist de seguridad mínima

Antes de considerar tu cuenta "segura para producción":

- [ ] MFA habilitado en root account
- [ ] MFA habilitado en todos los usuarios de consola
- [ ] Root account NO tiene access keys
- [ ] Todos los usuarios usan grupos (no políticas directas)
- [ ] CloudTrail habilitado en todas las regiones
- [ ] GuardDuty habilitado
- [ ] S3 buckets no son públicos (salvo los que deben serlo)
- [ ] EBS volumes cifrados
- [ ] Security Groups no tienen 0.0.0.0/0 en SSH (22)
- [ ] Billing alerts configuradas
- [ ] AWS Config habilitado con reglas básicas
- [ ] Password policy: mínimo 14 chars, rotación 90 días

---

## Frameworks de compliance

| Framework | Industria | Reglas AWS Config |
|-----------|-----------|-------------------|
| **CIS Benchmark** | General | 40+ controles automatizados |
| **PCI DSS** | Pagos/tarjetas | Cifrado, logging, access control |
| **HIPAA** | Salud | Protección de datos médicos |
| **SOC 2** | SaaS/Tech | Disponibilidad, seguridad, privacidad |
| **ISO 27001** | General | Sistema de gestión de seguridad |

AWS tiene servicios pre-configurados para cada uno. Security Hub puede evaluar tu compliance contra varios frameworks simultáneamente.

---

## Cleanup

### Servicios con costo:
- **GuardDuty**: Gratis 30 días, luego cobra. Desactívalo si solo es para el lab.
- **Security Hub**: Gratis 30 días.
- **AWS Config**: Cobra por regla evaluada (~$2/regla/mes). Desactívalo al terminar.
- **CloudTrail**: El trail default es gratis. Trails adicionales cobran por evento.
- **KMS**: $1/mes por clave + $0.03 por 10,000 requests.

### Para desactivar:
1. **GuardDuty → Settings → Suspend/Disable**
2. **Security Hub → Settings → Disable Security Hub**
3. **AWS Config → Settings → Turn off recorder**
4. **KMS → Keys → Schedule key deletion** (espera 7-30 días)

---

## Recursos adicionales

- [AWS Security Best Practices (Whitepaper)](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/)
- [IAM Policy Simulator](https://policysim.aws.amazon.com/) - Prueba políticas sin aplicarlas
- [AWS Security Workshop](https://catalog.workshops.aws/security)
- [CIS AWS Foundations Benchmark (PDF)](https://www.cisecurity.org/benchmark/amazon_web_services)
- [AWS re:Invent Security Sessions (YouTube)](https://www.youtube.com/results?search_query=aws+reinvent+security)
