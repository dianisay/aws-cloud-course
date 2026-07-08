# Guía: VPCs y Networking en AWS

Guía práctica paso a paso para configurar redes virtuales en AWS. Este tema se trabaja directamente en la consola de AWS porque la configuración es visual y las relaciones entre componentes se entienden mejor con diagramas interactivos.

---

## Conceptos fundamentales

### ¿Qué es una VPC?

Una **Virtual Private Cloud (VPC)** es tu red privada aislada dentro de AWS. Piensa en ella como tu propio data center virtual donde defines:
- Rango de IPs (CIDR block)
- Subnets (segmentos de red)
- Tablas de ruteo (cómo fluye el tráfico)
- Gateways (puertas al exterior)

### Componentes principales

```
┌─────────────────────────── VPC (10.0.0.0/16) ───────────────────────────┐
│                                                                          │
│  ┌─── AZ us-east-1a ───┐       ┌─── AZ us-east-1b ───┐                │
│  │                       │       │                       │                │
│  │  ┌─────────────────┐ │       │  ┌─────────────────┐ │                │
│  │  │ Subnet Pública  │ │       │  │ Subnet Pública  │ │                │
│  │  │ 10.0.1.0/24     │ │       │  │ 10.0.2.0/24     │ │                │
│  │  │  ┌───┐ ┌───┐   │ │       │  │  ┌───┐          │ │                │
│  │  │  │EC2│ │ALB│   │ │       │  │  │EC2│          │ │                │
│  │  │  └───┘ └───┘   │ │       │  │  └───┘          │ │                │
│  │  └─────────────────┘ │       │  └─────────────────┘ │                │
│  │                       │       │                       │                │
│  │  ┌─────────────────┐ │       │  ┌─────────────────┐ │                │
│  │  │ Subnet Privada  │ │       │  │ Subnet Privada  │ │                │
│  │  │ 10.0.3.0/24     │ │       │  │ 10.0.4.0/24     │ │                │
│  │  │  ┌───┐ ┌───┐   │ │       │  │  ┌───┐ ┌────┐  │ │                │
│  │  │  │EC2│ │RDS│   │ │       │  │  │EC2│ │RDS │  │ │                │
│  │  │  └───┘ └───┘   │ │       │  │  └───┘ └────┘  │ │                │
│  │  └─────────────────┘ │       │  └─────────────────┘ │                │
│  └───────────────────────┘       └───────────────────────┘                │
│                                                                          │
│  ┌──────────────┐  ┌───────────────┐  ┌────────────────────┐           │
│  │Internet GW   │  │ NAT Gateway   │  │ Route Tables       │           │
│  │(tráfico IN)  │  │(tráfico OUT   │  │(reglas de ruteo)   │           │
│  │              │  │ desde privada)│  │                    │           │
│  └──────────────┘  └───────────────┘  └────────────────────┘           │
└──────────────────────────────────────────────────────────────────────────┘
```

### Glosario rápido

| Componente | Función | Analogía |
|-----------|---------|----------|
| **VPC** | Red privada virtual | Tu edificio de oficinas |
| **Subnet** | Segmento de red dentro de una AZ | Pisos del edificio |
| **Internet Gateway (IGW)** | Permite tráfico desde/hacia internet | La puerta principal |
| **NAT Gateway** | Permite tráfico saliente desde subnets privadas | Ventana (ves afuera, pero no entran) |
| **Route Table** | Reglas de enrutamiento | Señalización interna |
| **Security Group** | Firewall a nivel de instancia (stateful) | Guardias en cada oficina |
| **NACL** | Firewall a nivel de subnet (stateless) | Guardias en cada piso |
| **VPC Peering** | Conectar dos VPCs | Puente entre edificios |
| **VPN / Direct Connect** | Conectar VPC con tu red on-premises | Túnel subterráneo a tu casa |

---

## Lab 1: Crear una VPC con subnets públicas y privadas

### Paso 1: Crear la VPC

1. Ve a **AWS Console → VPC → Your VPCs → Create VPC**
2. Selecciona **"VPC and more"** (crea todo automático)
3. Configura:
   - Name tag: `curso-aws-vpc`
   - IPv4 CIDR: `10.0.0.0/16` (65,536 IPs disponibles)
   - Number of AZs: `2`
   - Number of public subnets: `2`
   - Number of private subnets: `2`
   - NAT gateways: `In 1 AZ` (para ahorrar costos en el lab)
   - VPC endpoints: `None` (por ahora)
4. Click **"Create VPC"**
5. Espera ~2 minutos a que se creen todos los recursos

### Paso 2: Verificar lo que se creó

Ve a cada sección y confirma:

| Recurso | Esperado |
|---------|----------|
| VPC | 1 (10.0.0.0/16) |
| Subnets | 4 (2 públicas + 2 privadas) |
| Route Tables | 3 (1 pública + 2 privadas) |
| Internet Gateway | 1 (adjunto a la VPC) |
| NAT Gateway | 1 (en una subnet pública) |

### Paso 3: Entender las Route Tables

**Route Table Pública** (asociada a subnets públicas):
```
Destino          Target
10.0.0.0/16      local        ← Tráfico interno de la VPC
0.0.0.0/0        igw-xxxxx    ← Todo lo demás va a Internet Gateway
```

**Route Table Privada** (asociada a subnets privadas):
```
Destino          Target
10.0.0.0/16      local        ← Tráfico interno de la VPC
0.0.0.0/0        nat-xxxxx    ← Todo lo demás va a NAT Gateway
```

### Paso 4: Lanzar una instancia en subnet pública

1. **EC2 → Launch Instance**
2. Nombre: `web-server-publico`
3. AMI: Amazon Linux 2023
4. Instance type: t3.micro
5. Key pair: Crea uno nuevo o usa existente
6. Network settings → Edit:
   - VPC: `curso-aws-vpc`
   - Subnet: Una de las **públicas**
   - Auto-assign public IP: **Enable**
   - Security group: Create new
     - Inbound: SSH (22) desde tu IP + HTTP (80) desde 0.0.0.0/0
7. Launch

### Paso 5: Lanzar una instancia en subnet privada

1. **EC2 → Launch Instance**
2. Nombre: `db-server-privado`
3. AMI: Amazon Linux 2023
4. Instance type: t3.micro
5. Key pair: El mismo
6. Network settings → Edit:
   - VPC: `curso-aws-vpc`
   - Subnet: Una de las **privadas**
   - Auto-assign public IP: **Disable**
   - Security group: Create new
     - Inbound: SSH (22) solo desde `10.0.0.0/16` (solo tráfico interno)
7. Launch

### Paso 6: Verificar conectividad

Desde tu terminal local:
```bash
# Conectar a la instancia pública (debe funcionar)
ssh -i tu-key.pem ec2-user@<IP-PUBLICA>

# Desde la instancia pública, conectar a la privada (debe funcionar)
ssh -i tu-key.pem ec2-user@<IP-PRIVADA-DE-LA-OTRA>

# La instancia privada puede salir a internet (vía NAT)
curl ifconfig.me
# Devuelve la IP del NAT Gateway

# Pero NO se puede conectar directamente desde internet a la privada
# (eso es lo que queremos - protección)
```

---

## Lab 2: Security Groups vs NACLs

### Security Groups (stateful)

Actúan a nivel de **instancia**. Son **stateful** (si permites tráfico de entrada, la respuesta sale automáticamente).

1. **VPC → Security Groups → Create**
2. Crea estos 3 grupos:

**SG-Web** (para servidores web):
```
Inbound:
  HTTP  (80)   desde 0.0.0.0/0
  HTTPS (443)  desde 0.0.0.0/0
  SSH   (22)   desde tu-ip/32

Outbound:
  All traffic   hacia 0.0.0.0/0
```

**SG-App** (para servidores de aplicación):
```
Inbound:
  Custom TCP (8080)  desde SG-Web    ← Solo acepta tráfico del web tier
  SSH (22)           desde SG-Web    ← Solo SSH desde el bastion/web

Outbound:
  All traffic   hacia 0.0.0.0/0
```

**SG-DB** (para bases de datos):
```
Inbound:
  MySQL (3306)   desde SG-App    ← Solo acepta tráfico del app tier
  
Outbound:
  All traffic   hacia 0.0.0.0/0
```

Esto crea un flujo: `Internet → SG-Web → SG-App → SG-DB`

### NACLs (stateless)

Actúan a nivel de **subnet**. Son **stateless** (debes permitir tráfico de entrada Y de salida explícitamente).

1. **VPC → Network ACLs → Create**
2. Ejemplo para subnet pública:

```
Inbound Rules:
  Rule#  Type    Port    Source        Allow/Deny
  100    HTTP    80      0.0.0.0/0     ALLOW
  110    HTTPS   443     0.0.0.0/0     ALLOW
  120    SSH     22      tu-ip/32      ALLOW
  130    Custom  1024-65535  0.0.0.0/0 ALLOW    ← Puertos efímeros (respuestas)
  *      ALL     ALL     0.0.0.0/0     DENY     ← Denegar todo lo demás

Outbound Rules:
  Rule#  Type    Port    Destination   Allow/Deny
  100    HTTP    80      0.0.0.0/0     ALLOW
  110    HTTPS   443     0.0.0.0/0     ALLOW
  120    Custom  1024-65535  0.0.0.0/0 ALLOW    ← Puertos efímeros
  *      ALL     ALL     0.0.0.0/0     DENY
```

### Diferencias clave

| Aspecto | Security Group | NACL |
|---------|---------------|------|
| Nivel | Instancia | Subnet |
| Stateful | Sí | No |
| Reglas | Solo ALLOW | ALLOW y DENY |
| Evaluación | Todas las reglas | En orden numérico (primera match gana) |
| Default | Deny todo inbound | Allow todo |

---

## Lab 3: VPC Peering

Conectar dos VPCs para que sus instancias se comuniquen directamente.

### Paso 1: Crear segunda VPC

1. **VPC → Create VPC** (solo VPC esta vez)
   - Name: `curso-aws-vpc-2`
   - CIDR: `10.1.0.0/16` (NO puede solaparse con la primera)
2. Crea una subnet: `10.1.1.0/24`

### Paso 2: Crear Peering Connection

1. **VPC → Peering Connections → Create**
   - Name: `vpc1-to-vpc2`
   - Requester VPC: `curso-aws-vpc` (10.0.0.0/16)
   - Accepter VPC: `curso-aws-vpc-2` (10.1.0.0/16)
2. Click Create
3. Selecciona la conexión → Actions → **Accept Request**

### Paso 3: Actualizar Route Tables

En la Route Table de VPC-1, agrega:
```
Destino          Target
10.1.0.0/16      pcx-xxxxx    ← Tráfico hacia VPC-2 va por el peering
```

En la Route Table de VPC-2, agrega:
```
Destino          Target
10.0.0.0/16      pcx-xxxxx    ← Tráfico hacia VPC-1 va por el peering
```

### Paso 4: Actualizar Security Groups

Las instancias en cada VPC necesitan permitir tráfico desde el CIDR de la otra VPC.

---

## Lab 4: VPC con Terraform (Infraestructura como Código)

### Instalar Terraform

```bash
# Windows (chocolatey)
choco install terraform

# Mac
brew install terraform

# Linux
sudo apt install terraform
```

### Crear la configuración

Crea un archivo `main.tf`:

```hcl
provider "aws" {
  region = "us-east-1"
}

# VPC
resource "aws_vpc" "main" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_hostnames = true
  enable_dns_support   = true

  tags = {
    Name    = "curso-aws-vpc-terraform"
    Project = "CursoAWS"
  }
}

# Internet Gateway
resource "aws_internet_gateway" "main" {
  vpc_id = aws_vpc.main.id

  tags = {
    Name = "curso-aws-igw"
  }
}

# Subnet Pública AZ-1
resource "aws_subnet" "public_1" {
  vpc_id                  = aws_vpc.main.id
  cidr_block              = "10.0.1.0/24"
  availability_zone       = "us-east-1a"
  map_public_ip_on_launch = true

  tags = {
    Name = "curso-aws-public-1"
    Type = "Public"
  }
}

# Subnet Pública AZ-2
resource "aws_subnet" "public_2" {
  vpc_id                  = aws_vpc.main.id
  cidr_block              = "10.0.2.0/24"
  availability_zone       = "us-east-1b"
  map_public_ip_on_launch = true

  tags = {
    Name = "curso-aws-public-2"
    Type = "Public"
  }
}

# Subnet Privada AZ-1
resource "aws_subnet" "private_1" {
  vpc_id            = aws_vpc.main.id
  cidr_block        = "10.0.3.0/24"
  availability_zone = "us-east-1a"

  tags = {
    Name = "curso-aws-private-1"
    Type = "Private"
  }
}

# Subnet Privada AZ-2
resource "aws_subnet" "private_2" {
  vpc_id            = aws_vpc.main.id
  cidr_block        = "10.0.4.0/24"
  availability_zone = "us-east-1b"

  tags = {
    Name = "curso-aws-private-2"
    Type = "Private"
  }
}

# Elastic IP para NAT Gateway
resource "aws_eip" "nat" {
  domain = "vpc"
}

# NAT Gateway (en subnet pública)
resource "aws_nat_gateway" "main" {
  allocation_id = aws_eip.nat.id
  subnet_id     = aws_subnet.public_1.id

  tags = {
    Name = "curso-aws-nat"
  }
}

# Route Table Pública
resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.main.id
  }

  tags = {
    Name = "curso-aws-rt-public"
  }
}

# Route Table Privada
resource "aws_route_table" "private" {
  vpc_id = aws_vpc.main.id

  route {
    cidr_block     = "0.0.0.0/0"
    nat_gateway_id = aws_nat_gateway.main.id
  }

  tags = {
    Name = "curso-aws-rt-private"
  }
}

# Asociar subnets públicas a route table pública
resource "aws_route_table_association" "public_1" {
  subnet_id      = aws_subnet.public_1.id
  route_table_id = aws_route_table.public.id
}

resource "aws_route_table_association" "public_2" {
  subnet_id      = aws_subnet.public_2.id
  route_table_id = aws_route_table.public.id
}

# Asociar subnets privadas a route table privada
resource "aws_route_table_association" "private_1" {
  subnet_id      = aws_subnet.private_1.id
  route_table_id = aws_route_table.private.id
}

resource "aws_route_table_association" "private_2" {
  subnet_id      = aws_subnet.private_2.id
  route_table_id = aws_route_table.private.id
}

# Security Group para Web
resource "aws_security_group" "web" {
  name        = "curso-aws-sg-web"
  description = "Allow HTTP and SSH"
  vpc_id      = aws_vpc.main.id

  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]  # En producción: solo tu IP
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name = "curso-aws-sg-web"
  }
}

# Outputs
output "vpc_id" {
  value = aws_vpc.main.id
}

output "public_subnets" {
  value = [aws_subnet.public_1.id, aws_subnet.public_2.id]
}

output "private_subnets" {
  value = [aws_subnet.private_1.id, aws_subnet.private_2.id]
}
```

### Ejecutar Terraform

```bash
# Inicializar (descarga el provider de AWS)
terraform init

# Ver qué va a crear (dry-run)
terraform plan

# Crear la infraestructura
terraform apply
# Escribe "yes" para confirmar

# Ver los outputs
terraform output
```

### Cleanup con Terraform

```bash
# Destruir TODA la infraestructura creada
terraform destroy
# Escribe "yes" para confirmar
```

La ventaja de Terraform: **un solo comando destruye todo**. No hay riesgo de olvidar recursos.

---

## Ejercicios de práctica

### Ejercicio 1: Arquitectura 3-tier
Crea una VPC con:
- Tier Web (subnet pública): ALB + EC2 con nginx
- Tier App (subnet privada): EC2 con tu aplicación
- Tier DB (subnet privada): RDS MySQL
- Solo el ALB es accesible desde internet
- La app solo habla con web y DB
- La DB solo habla con app

### Ejercicio 2: Multi-región
- Crea una VPC en us-east-1 y otra en eu-west-1
- Configura VPC Peering entre regiones
- Verifica que instancias en ambas VPCs se pueden comunicar

### Ejercicio 3: VPN simulada
- Crea un VPN Gateway en tu VPC
- Configura un Customer Gateway (puedes simular con otra VPC)
- Establece la conexión VPN

---

## Cleanup general

**IMPORTANTE**: El NAT Gateway cuesta ~$0.045/hora (~$32/mes). Siempre elimínalo al terminar.

### Desde la consola:
1. Terminar todas las instancias EC2
2. Eliminar NAT Gateway (y esperar a que se borre)
3. Liberar Elastic IP
4. Eliminar VPC (esto elimina subnets, route tables, IGW, security groups)

### Desde Terraform:
```bash
terraform destroy
```

---

## Recursos adicionales

- [AWS VPC Documentation](https://docs.aws.amazon.com/vpc/latest/userguide/)
- [VPC Networking Workshop](https://catalog.workshops.aws/networking/en-US)
- [Terraform AWS VPC Module](https://registry.terraform.io/modules/terraform-aws-modules/vpc/aws/latest)
- [AWS Networking Fundamentals (video)](https://www.youtube.com/watch?v=hiKPPy584Mg)
