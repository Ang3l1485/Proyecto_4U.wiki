# Despliegue de la aplicación en AWS


## 1. Propósito

El despliegue permite que los servicios de CampusVision estén disponibles desde
Internet de manera reproducible y verificable. La infraestructura se administra
como código con Terraform y se ejecuta en AWS. Así, los cambios se revisan antes
de aplicarse y el estado de la plataforma no depende de configuraciones manuales
en computadores personales.


## 2. Arquitectura desplegada
<img width="1600" height="899" alt="WhatsApp Image 2026-11-04 at 10 07 09 AM" src="https://github.com/user-attachments/assets/941c85b7-8b45-4463-b0cb-c5d23ae6fdb6" />


La capa pública es Amazon API Gateway, que expone la API mediante HTTPS. La API,
el worker y el servicio de embeddings se ejecutan como contenedores en Amazon ECS
Fargate. La información persistente se almacena en RDS PostgreSQL con pgvector;
los archivos de datos se administran en S3 y las tareas asíncronas se coordinan
por medio de SQS. CloudWatch centraliza registros, métricas y alarmas.

## 3. Cómo se realizó el despliegue

### 3.1 Preparación de la cuenta y del estado de Terraform

Primero se ejecutó un *bootstrap* de la cuenta de AWS. Este paso creó el estado
remoto privado, cifrado y versionado de Terraform, además de los roles necesarios
para automatizar el proceso. El *bootstrap* es un paso controlado y se ejecuta de
forma manual, pues crea los permisos base de la plataforma.

Después se configuró el entorno `dev`, que utiliza módulos reutilizables para:

- Red y grupos de seguridad.
- Base de datos PostgreSQL con pgvector, almacenamiento S3, colas SQS y secretos.
- Repositorios de imágenes, clúster y servicios ECS Fargate.
- API Gateway como punto de entrada HTTPS.
- Escalamiento, logs, métricas y alarmas operativas.

### 3.2 Automatización con GitHub Actions

La infraestructura se despliega mediante el flujo de trabajo `infra.yml`. La
autenticación con AWS usa OpenID Connect (OIDC); por tanto, el repositorio no
guarda claves de acceso permanentes de AWS.

El flujo funciona así:

1. Se abre un *pull request* con un cambio de infraestructura.
2. El flujo valida el formato de Terraform, ejecuta TFLint, inicializa el entorno
   `dev`, valida la configuración y genera `terraform plan`.
3. El resultado del plan queda publicado en el *pull request* para revisión del
   equipo.
4. Una vez aprobado y fusionado el cambio a `main`, el flujo vuelve a generar el
   plan y solicita aprobación manual del entorno `dev`.
5. Con la aprobación, ejecuta `terraform apply` usando exactamente el plan que
   fue calculado en esa ejecución.
6. Terraform crea o actualiza únicamente los recursos necesarios y conserva el
   estado remoto como fuente de verdad.

```mermaid
flowchart LR
    P[Pull request] --> V[fmt, TFLint, validate y plan]
    V --> R[Revisión del plan]
    R --> M[Merge a main]
    M --> A[Aprobación manual del entorno dev]
    A --> T[terraform apply]
    T --> W[Servicios AWS actualizados]
    W --> O[Verificación y monitoreo]
```

### 3.3 Despliegue de los servicios de aplicación

Las imágenes de los servicios se publican en Amazon ECR. En cada despliegue de
aplicación, los contenedores de API, worker y embeddings reciben una nueva
revisión de tarea en ECS Fargate. La API queda conectada a los componentes de
datos y es publicada mediante API Gateway.

La API está protegida frente a reemplazos accidentales que cambiarían su URL
pública. Esto ayuda a mantener estable la dirección configurada en la aplicación
Android.

## 4. Seguridad y confiabilidad

- **Sin claves de AWS en el código:** GitHub Actions asume roles temporales por
  OIDC.
- **Menor privilegio:** el rol utilizado para generar el plan tiene permisos de
  lectura; el rol de aplicación se usa únicamente después de la aprobación
  manual.
- **Control de cambios:** no se aplica infraestructura directamente desde un PR;
  primero se revisa el plan y el cambio debe llegar a `main`.
- **Secretos fuera del repositorio:** las credenciales de los servicios se
  almacenan en AWS Secrets Manager.
- **Trazabilidad:** Terraform mantiene estado remoto y GitHub Actions conserva
  el registro de cada ejecución.
- **Observabilidad:** CloudWatch recibe logs y métricas; las alarmas notifican
  condiciones operativas relevantes.
- **Escalabilidad:** ECS Fargate y las políticas de escalamiento permiten ajustar
  los servicios según las necesidades del entorno.

## 5. Verificación posterior al despliegue

Después de cada ejecución aprobada se debe comprobar lo siguiente:

1. El flujo de GitHub Actions finalizó correctamente.
2. El *output* `api_base_url` responde por HTTPS.
3. Los servicios de ECS se encuentran activos y con las tareas esperadas.
4. La aplicación Android está configurada con la URL pública correcta y puede
   completar una operación básica contra la API.
5. Los logs de CloudWatch no muestran errores críticos durante la prueba.
6. Las alarmas y la suscripción de notificaciones están habilitadas.

Como evidencia para la Wiki se recomienda incluir una captura del *workflow*
finalizado, una captura o enlace de la respuesta HTTPS de la API, la URL pública
y una captura de la aplicación Android consumiendo el servicio.

## 6. Guion breve para explicar el despliegue

> “La aplicación se desplegó en AWS con infraestructura como código usando
> Terraform. La entrada pública es API Gateway por HTTPS y desde allí se enruta a
> nuestra API FastAPI ejecutada en ECS Fargate. La persistencia utiliza RDS con
> PostgreSQL y pgvector, mientras que los archivos y procesos asíncronos se
> gestionan con S3 y SQS. Cada cambio de infraestructura pasa por un pull request:
> el sistema ejecuta validaciones y genera un plan para revisión. Solo después de
> fusionar a main y aprobar manualmente el entorno se aplica el cambio. La
> autenticación de CI usa OIDC, por lo que no almacenamos claves permanentes de
> AWS en el repositorio. Finalmente validamos la URL HTTPS, los servicios ECS y
> los logs y alarmas en CloudWatch.”

## 7. Evidencias que deben quedar enlazadas

| Evidencia | Qué debe mostrar | Enlace o captura |
|---|---|---|
| Ejecución de CI | Ejecución exitosa de `infra.yml` | `<ENLACE>` |
| Plan revisado | Plan de Terraform en el pull request | `<ENLACE>` |
| API pública | URL HTTPS y respuesta satisfactoria | `<URL / CAPTURA>` |
| Servicios | Estado activo de API, worker y embeddings en ECS | `<CAPTURA>` |
| Monitoreo | Logs o alarmas de CloudWatch | `<CAPTURA>` |
| Aplicación Android | Uso de la API desde la aplicación | `<CAPTURA / ENLACE APK>` |

