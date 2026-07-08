# Guía del Estudiante

Cómo sacarle el máximo provecho a este curso de forma autónoma.

---

## Ruta de aprendizaje recomendada

```
Semana 1                    Semana 2                    Semana 3
─────────────────────────   ─────────────────────────   ─────────────────────────
 01 - Teoría Cloud           02.4 - DynamoDB + Lambda    02.6 - APIs + SageMaker
 02.1 - Intro AWS            02.5 - SQS/SNS/Events      02.7 - IoT + LangChain
 02.2 - EC2                                              Proyecto final
 02.3 - S3
```

Si tienes menos tiempo, la ruta mínima es: `01` → `02.1` → `02.3` → `02.4` → `02.5`

---

## Cómo trabajar con cada notebook

### Antes de empezar
- Lee el título y los objetivos (primera celda)
- Asegúrate de que tu ambiente está activo (`venv` activado, credenciales vigentes)

### Durante el lab
1. **Lee** la celda markdown antes de cada bloque de código
2. **Ejecuta** la celda de código (Shift + Enter)
3. **Observa** la salida - ¿entiendes lo que pasó?
4. **Experimenta** - cambia parámetros, rompe cosas, vuelve a intentar
5. Si algo falla, lee el error completo antes de buscar ayuda

### Al terminar
1. **SIEMPRE** ejecuta la sección de Cleanup (celdas marcadas con 🧹)
2. Intenta el ejercicio del final **sin ver las celdas anteriores**
3. Si no puedes resolver el ejercicio, vuelve a leer el notebook y reintenta

### Atajos de Jupyter que necesitas

| Atajo | Acción |
|-------|--------|
| `Shift + Enter` | Ejecutar celda y avanzar |
| `Ctrl + Enter` | Ejecutar celda sin avanzar |
| `Esc + A` | Insertar celda arriba |
| `Esc + B` | Insertar celda abajo |
| `Esc + M` | Convertir a Markdown |
| `Esc + Y` | Convertir a código |
| `Esc + DD` | Eliminar celda |
| `Ctrl + Z` | Deshacer (dentro de celda) |
| `Ctrl + Shift + -` | Dividir celda |

---

## Nivel de dificultad por notebook

| Notebook | Dificultad | Prerequisitos |
|----------|-----------|---------------|
| 01 Teoría | ⭐ Principiante | Ninguno |
| 02.1 Intro | ⭐ Principiante | Saber usar terminal |
| 02.2 EC2 | ⭐⭐ Intermedio | Entender redes básicas |
| 02.3 S3 | ⭐⭐ Intermedio | 02.1 completado |
| 02.4 DynamoDB + Lambda | ⭐⭐⭐ Intermedio-Alto | Python intermedio, 02.1 |
| 02.5 SQS/SNS/Events | ⭐⭐⭐ Intermedio-Alto | 02.3 y 02.4 completados |
| 02.6 APIs + SageMaker | ⭐⭐⭐⭐ Avanzado | Todos los anteriores |
| 02.7 IoT + LangChain | ⭐⭐⭐⭐ Avanzado | Todos los anteriores |

---

## Qué hacer si algo falla

### Antes de pedir ayuda:

1. **Lee el error completo** - Python siempre dice qué falló y en qué línea
2. **Verifica prerrequisitos** - ¿Ejecutaste las celdas anteriores en orden?
3. **Revisa credenciales** - `aws sts get-caller-identity` funciona?
4. **Busca en la tabla de errores** del README.md

### Errores más comunes y sus causas:

```
AccessDeniedException
→ Tu usuario no tiene permisos. Revisa tu política IAM.

ResourceNotFoundException
→ El recurso no existe. ¿Olvidaste ejecutar una celda anterior?

BucketAlreadyExists
→ Alguien más tiene un bucket con ese nombre. Cambia el nombre.

EndpointConnectionError
→ Revisa tu conexión a internet.

ExpiredTokenException
→ Si usas AWS Academy, reinicia el lab.

ResourceInUseException
→ El recurso ya existe de una ejecución anterior. Haz cleanup primero.
```

---

## Temas que se ven mejor fuera del notebook

Estos temas son parte del curso pero se practican directamente en la consola de AWS o con otras herramientas:

### VPCs y Networking
- **Por qué no en notebook**: La configuración de redes es muy visual (subnets, route tables, NACLs, Internet Gateways)
- **Cómo practicar**:
  1. Consola AWS → VPC → "Create VPC" (opción con wizard)
  2. Crea una VPC con 2 subnets públicas y 2 privadas
  3. Lanza una instancia EC2 en cada tipo de subnet
  4. Verifica que la pública tiene internet y la privada no
- **Recurso**: [VPC Workshop](https://catalog.workshops.aws/networking/en-US)

### Seguridad y Compliance
- **Por qué no en notebook**: Requiere navegar dashboards, revisar findings, configurar policies complejas
- **Cómo practicar**:
  1. Consola → IAM → Crea policies con el visual editor
  2. Consola → Security Hub → Revisa findings
  3. Consola → GuardDuty → Habilita y explora
  4. Usa AWS Trusted Advisor para ver recomendaciones
- **Recurso**: [AWS Security Workshop](https://catalog.workshops.aws/security)

### Fargate (despliegue completo)
- **Por qué no en notebook**: El ciclo de build → push a ECR → deploy → esperar es largo (~10 min)
- **Cómo practicar**:
  1. Instala Docker Desktop
  2. Crea un Dockerfile simple (app Flask de hello world)
  3. Push a ECR: `docker push <tu-ecr-repo>`
  4. Crea un Cluster ECS y un Service con Fargate
  5. Verifica que tu app responde en la IP pública
- **Recurso**: [ECS Workshop](https://ecsworkshop.com/)
- **Nota**: En el notebook 02.4 sí invocamos y monitoreamos Fargate tasks, solo el deploy completo queda fuera.

---

## Proyecto final sugerido

Una vez completados todos los notebooks, construye este proyecto integrador:

### "Sistema de Monitoreo Inteligente"

Combina todo lo aprendido:

1. **IoT Core** - Simula 5 sensores publicando datos cada minuto
2. **Lambda** - Procesa los datos en tiempo real
3. **DynamoDB** - Almacena el histórico
4. **S3** - Guarda reportes diarios (CSV)
5. **EventBridge** - Programa generación de reportes cada hora
6. **SNS + SQS** - Sistema de alertas
7. **API Gateway** - API REST para consultar el estado
8. **SageMaker** - Modelo que predice anomalías
9. **Bedrock + LangChain** - Chatbot que explica el estado del sistema en lenguaje natural

Este proyecto usa TODOS los servicios del curso. Desarróllalo incrementalmente (un servicio a la vez).

---

## Recursos adicionales

### Documentación oficial
- [AWS Documentation](https://docs.aws.amazon.com/)
- [boto3 Documentation](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html)
- [LangChain Docs](https://python.langchain.com/)

### Certificaciones AWS (si quieres seguir aprendiendo)
1. **Cloud Practitioner** (CLF-C02) - Fundamentos, ideal como siguiente paso
2. **Solutions Architect Associate** (SAA-C03) - Diseño de arquitecturas
3. **Developer Associate** (DVA-C02) - Desarrollo en AWS

### Práctica gratuita
- [AWS Skill Builder](https://skillbuilder.aws/) - Cursos gratuitos de AWS
- [AWS Workshops](https://workshops.aws/) - Labs guiados
- [AWS Well-Architected Labs](https://wellarchitectedlabs.com/)

---

## Checklist antes de cada sesión

- [ ] Entorno virtual activado (`venv`)
- [ ] Credenciales vigentes (`aws sts get-caller-identity`)
- [ ] Jupyter corriendo (`jupyter notebook`)
- [ ] Notebook anterior completado (incluyendo cleanup)
- [ ] Leíste los objetivos del notebook que vas a empezar
