# Guía de Configuración - Paso a Paso

Sigue esta guía **antes** de abrir cualquier notebook. Al final verificarás que todo funciona.

---

## Paso 1: Instalar Python

### Windows

1. Descarga Python 3.10+ desde [python.org](https://www.python.org/downloads/)
2. **IMPORTANTE**: Marca la casilla "Add Python to PATH" durante la instalación
3. Verifica en la terminal:

```powershell
python --version
# Debe mostrar Python 3.10.x o superior
```

### Mac

```bash
brew install python
# o descarga desde python.org
```

### Linux

```bash
sudo apt update && sudo apt install python3 python3-pip python3-venv
```

---

## Paso 2: Clonar el repositorio

```bash
git clone https://github.com/dianisay/aws-cloud-course.git
cd aws-cloud-course
```

---

## Paso 3: Crear un entorno virtual (recomendado)

```bash
# Crear entorno virtual
python -m venv venv

# Activar (Windows PowerShell)
.\venv\Scripts\Activate.ps1

# Activar (Windows CMD)
.\venv\Scripts\activate.bat

# Activar (Mac/Linux)
source venv/bin/activate
```

Sabrás que está activo porque verás `(venv)` al inicio de tu terminal.

---

## Paso 4: Instalar dependencias

```bash
pip install -r requirements.txt
```

Esto instala: `boto3`, `matplotlib`, `numpy`, `langchain`, `jupyter`, etc.

---

## Paso 5: Crear cuenta de AWS

### Opción A: AWS Free Tier (cuenta personal)

1. Ve a [aws.amazon.com/free](https://aws.amazon.com/free)
2. Crea una cuenta (necesitas tarjeta de crédito, pero NO te cobrarán si te mantienes en el Free Tier)
3. **MUY IMPORTANTE**: Crea un usuario IAM para el curso (NO uses el root user)

#### Crear usuario IAM para el curso:

1. Ve a la consola de AWS → IAM → Users → Create User
2. Nombre: `curso-aws-student`
3. Permisos: Adjunta la política `AdministratorAccess` (solo para el curso)
4. Crea un Access Key (tipo "Command Line Interface")
5. **Guarda el Access Key ID y Secret Access Key** - solo se muestran una vez

### Opción B: AWS Academy Learner Lab (proporcionado por el instructor)

1. Acepta la invitación por email a AWS Academy
2. Inicia el Lab
3. Haz clic en "AWS Details" para ver tus credenciales temporales
4. Copia el Access Key ID, Secret Access Key, y Session Token

---

## Paso 6: Instalar AWS CLI

### Windows

Descarga el instalador MSI desde:
https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html

O con PowerShell:
```powershell
msiexec.exe /i https://awscli.amazonaws.com/AWSCLIV2.msi
```

### Mac

```bash
brew install awscli
```

### Linux

```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
```

### Verificar instalación

```bash
aws --version
# aws-cli/2.x.x Python/3.x.x ...
```

---

## Paso 7: Configurar credenciales de AWS

```bash
aws configure
```

Te pedirá:
```
AWS Access Key ID [None]: <tu Access Key ID>
AWS Secret Access Key [None]: <tu Secret Access Key>
Default region name [None]: us-east-1
Default output format [None]: json
```

### Si usas AWS Academy (Session Token)

Necesitas configurar también el token de sesión:

```bash
aws configure set aws_session_token <tu-session-token>
```

O edita directamente `~/.aws/credentials`:
```ini
[default]
aws_access_key_id = TU_ACCESS_KEY
aws_secret_access_key = TU_SECRET_KEY
aws_session_token = TU_SESSION_TOKEN
```

---

## Paso 8: Verificar que todo funciona

Ejecuta estos comandos y verifica que no hay errores:

```bash
# 1. Verificar identidad
aws sts get-caller-identity
# Debe mostrar tu Account ID y ARN

# 2. Verificar acceso a EC2
aws ec2 describe-regions --query "Regions[0].RegionName"
# Debe mostrar una región como "us-east-1"

# 3. Verificar acceso a S3
aws s3 ls
# Muestra tus buckets (puede estar vacío, eso está bien)
```

Si todo responde sin errores, estás listo.

---

## Paso 9: Abrir Jupyter

```bash
cd notebooks
jupyter notebook
```

Se abrirá una ventana del navegador. Haz clic en `01_computacion_en_la_nube_teoria.ipynb` para empezar.

---

## Paso 10: Habilitar Bedrock (solo para notebook 2.7)

El notebook 2.7 usa Amazon Bedrock (LLMs). Necesitas habilitar el acceso:

1. Ve a la consola de AWS → Amazon Bedrock
2. Click en "Model access" (panel izquierdo)
3. Click "Manage model access"
4. Habilita al menos: **Anthropic → Claude 3 Haiku**
5. Click "Save changes"
6. Espera ~2 minutos a que se active

---

## Troubleshooting

### "python no se reconoce como comando"
- Windows: Reinstala Python marcando "Add to PATH"
- O usa `python3` en vez de `python`

### "aws no se reconoce como comando"
- Cierra y reabre la terminal después de instalar AWS CLI

### "pip install falla"
- Intenta: `python -m pip install -r requirements.txt`
- Si falla `langchain-aws`, puedes ignorarlo (solo se usa en notebook 2.7)

### "NoCredentialsError" al ejecutar notebooks
- Ejecuta `aws configure` de nuevo
- Si usas AWS Academy, verifica que el lab está "Started" (las credenciales expiran)

### "ExpiredTokenException"
- Si usas AWS Academy: reinicia el lab y actualiza las credenciales
- Las credenciales de Learner Lab duran ~4 horas

### Jupyter no abre en el navegador
- Copia la URL que muestra la terminal (la que empieza con `http://localhost:8888/...`)
- Pégala manualmente en tu navegador

---

## Estructura de archivos de AWS CLI

Después de `aws configure`, se crean estos archivos:

```
~/.aws/
├── config          ← Región y formato
└── credentials     ← Access Key y Secret Key
```

En Windows: `C:\Users\TU_USUARIO\.aws\`

**NUNCA compartas estos archivos ni los subas a Git.**
