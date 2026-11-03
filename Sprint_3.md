# Caso de negocio e informe de cierre — CampusVision
 
## 4. Finanzas
 
Esta sección completa el Caso de Negocio de CampusVision con el presupuesto de desarrollo (pre-operación) y el presupuesto de operación. Todos los valores están en **pesos colombianos (COP)**. Cuando una fuente publica el precio en dólares, se convirtió con una TRM de referencia de **$3.175 COP/USD** (TRM del 16 de octubre de 2026: $3.174,60).
 
### 4.1 Supuestos y fuentes
 
| Código | Supuesto | Valor | Fuente / justificación |
|--------|----------|-------|------------------------|
| S1 | Duración del desarrollo | 14 semanas (≈ 3,2 meses), desde la semana 2 o 3 del semestre hasta el 4 de noviembre de 2026 | Información del equipo |
| S2 | Personas valoradas | 7 (6 estudiantes del equipo + Product Owner) | Matriz RACI (sección 5.3) |
| S3 | Dedicación por persona | 9 h/semana (3 créditos × 3 h) | Equivalencia académica del curso |
| S4 | Tarifa de ingeniero | **$28.000 COP/hora** | Sueldo promedio de ingeniero de software en Colombia: $5.085.546/mes (Indeed, actualizado el 2 de octubre de 2026), dividido entre 182 h/mes (jornada de 42 h semanales); se redondea a $28.000 |
| S5 | Equipos | 6 portátiles y 3 celulares Android usados en el desarrollo y las pruebas | Información del equipo |
| S6 | Valor de referencia de los equipos | Portátil $3.500.000; celular $1.200.000; depreciación lineal a 36 meses | **Estimación del equipo de documentación**; ajustar al precio real |
| S7 | Claude Pro | 6 suscripciones (una por estudiante) durante 4 meses, a USD 20/mes | Precio oficial de Claude Pro (USD 20/mes, [Anthropic](https://support.anthropic.com/en/articles/8325610-how-much-does-claude-pro-cost)); el número de suscripciones es una estimación |
| S8 | Nube en desarrollo | USD 32 consumidos de los USD 50 en créditos de la universidad | Información del equipo |
| S9 | Registro de propiedad intelectual | $0: el registro de software ante la Dirección Nacional de Derecho de Autor (DNDA) es gratuito | [Colombia Tramita](https://colombiatramita.co/empresa-emprendimiento/derechos-autor-dnda/) |
| S10 | Publicación en Google Play | USD 25, pago único | [Google Play Console](https://support.google.com/googleplay/android-developer/answer/6112435) |
| S11 | Servidor de operación | Instancia AWS EC2 `t3.xlarge` (4 vCPU, 16 GiB) encendida 24/7: USD 0,1664/h × 730 h = USD 121,47/mes | [Precio de EC2 t3.xlarge en us-east-1](https://www.devzero.io/instances/aws/t3.xlarge); tamaño estimado para ejecutar la API y el servicio de embeddings en CPU |
| S12 | Almacenamiento | S3 Standard USD 0,023/GB-mes; disco del servidor 50 GB a USD 0,08/GB-mes | [Precios de S3](https://costgoat.com/pricing/amazon-s3) |
| S13 | Escenario de operación | Campus de universidades de Medellín: 3, 5 u 8 campus; se toma **5 campus** como escenario base | Estimación; ajustable |
| S14 | Modelo de negocio | Hoy el proyecto es gratuito y académico. Para el análisis se supone que el sistema podría ofrecerse a las universidades mediante una **licencia institucional anual**, gratuita para el usuario final con discapacidad visual | Supuesto del equipo |
 
### 4.2 Presupuesto pre-operación
 
Costo de desarrollar CampusVision y dejarlo listo para llevarlo al mercado.
 
| RUBROS | UNIDAD | COSTO UNITARIO | CANTIDAD | SUBTOTAL |
|--------|--------|---------------:|---------:|---------:|
| **PERSONAL** | | | | **$24.696.000** |
| Equipo de desarrollo y Product Owner (7 personas × 9 h × 14 semanas) | Hora de ingeniero | $28.000 | 882 | $24.696.000 |
| **EQUIPOS** | | | | **$2.186.667** |
| Portátiles (6): uso de 3,2 meses sobre vida útil de 36 meses | Equipo-mes | $97.222 | 19,2 | $1.866.667 |
| Celulares Android (3) para pruebas | Equipo-mes | $33.333 | 9,6 | $320.000 |
| **LICENCIAS** | | | | **$1.603.375** |
| Claude Pro (asistente de IA para desarrollo y documentación) | Suscripción-mes (USD 20) | $63.500 | 24 | $1.524.000 |
| Cuenta de desarrollador de Google Play (publicación de la app) | Pago único (USD 25) | $79.375 | 1 | $79.375 |
| **ACTIVOS DIGITALES** | | | | **$101.600** |
| Infraestructura en AWS durante el desarrollo (financiada con créditos de la universidad) | Consumo (USD 32) | $101.600 | 1 | $101.600 |
| **TRANSPORTE** | | | | **$0** |
| Recolección de fotografías y pruebas de usabilidad en el campus de EAFIT (el equipo estudia allí; los participantes no recibieron incentivo) | — | $0 | — | $0 |
| **REGISTRO DE PROPIEDAD INTELECTUAL** | | | | **$0** |
| Registro del software ante la DNDA (trámite gratuito) | Trámite | $0 | 1 | $0 |
| **PUBLICIDAD** | | | | **$0** |
| Proyecto académico sin campaña de lanzamiento | — | $0 | — | $0 |
| **TOTAL** | | | | **$28.587.642** |
 
**Lectura del presupuesto.** El 86 % del total ($24.696.000) corresponde a la valoración del tiempo del equipo; no fue un desembolso. El gasto en dinero efectivo fue mucho menor: las suscripciones de Claude Pro ($1.524.000) y los USD 32 de AWS, que se cubrieron con créditos de la universidad.
 
### 4.3 Presupuesto de la operación
 
Costos de distribuir, vender y usar CampusVision una vez desarrollado.
 
#### 4.3.1 Costos fijos
 
Costos que no dependen del número de campus ni de usuarios.
 
| Rubro | Cálculo | Valor mensual |
|-------|---------|--------------:|
| Servidor de aplicación (API y servicio de embeddings) en AWS EC2 `t3.xlarge` | USD 0,1664/h × 730 h = USD 121,47 | $385.674 |
| Disco del servidor (50 GB) | 50 GB × USD 0,08 = USD 4,00 | $12.700 |
| Soporte y mantenimiento (correcciones, actualizaciones, monitoreo) | 20 h × $28.000 | $560.000 |
| Suscripción de Claude Pro para mantenimiento | 1 × USD 20 | $63.500 |
| **TOTAL COSTOS FIJOS** | | **$1.021.874 / mes** (≈ $12.262.483 / año) |
 
#### 4.3.2 Costos variables
 
Costos asociados a cada campus nuevo y a cada usuario.
 
**Por campus nuevo (hay que entrenar el modelo con fotografías de ese campus):**
 
| Rubro | Cálculo | Valor |
|-------|---------|------:|
| *Costo único de incorporación* | | |
| Recolección de fotografías con la herramienta de captura | 32 h × $28.000 | $896.000 |
| Anonimización y preparación del dataset | 8 h × $28.000 | $224.000 |
| Entrenamiento y validación del modelo | 16 h × $28.000 | $448.000 |
| Cómputo para el entrenamiento | 8 h × USD 0,1664 | $4.227 |
| **Total incorporación (una vez por campus)** | | **$1.572.227** |
| *Costo recurrente* | | |
| Almacenamiento del dataset del campus (≈ 10 GB en S3) | 10 GB × USD 0,023 | $730 / mes |
| Actualización anual del dataset ante cambios físicos del campus (riesgo R3) | 16 h × $28.000 ÷ 12 | $37.333 / mes |
| **Total recurrente por campus** | | **$38.064 / mes** (≈ $456.763 / año) |
 
**Por usuario:**
 
| Rubro | Cálculo | Valor |
|-------|---------|------:|
| Cómputo por consulta de ubicación (5 fotografías; se estima ≈ 10 s de servidor) | 10 s × USD 0,1664/h | ≈ $1,5 por consulta |
| Usuario con 60 consultas al mes | 60 × $1,47 | ≈ $88 por usuario / mes |
 
> El tiempo de procesamiento por consulta **no se midió** en las pruebas de usabilidad (sección 7.2); el valor de 10 s es una estimación. Aun si fuera diez veces mayor, el costo por usuario seguiría siendo inferior a $900 al mes, por lo que el costo por usuario es marginal frente a los costos fijos y por campus.
 
#### 4.3.3 Escenario de operación y precio mínimo por campus
 
Se calcula el costo del primer año para 3, 5 u 8 campus de universidades de Medellín. Se muestran dos versiones: solo costos de operación, y operación más la amortización del presupuesto pre-operación en 3 años ($28.587.642 ÷ 3 = $9.529.214 por año).
 
| Concepto | 3 campus | **5 campus (base)** | 8 campus |
|----------|---------:|--------------------:|---------:|
| Costos fijos del año | $12.262.483 | $12.262.483 | $12.262.483 |
| Incorporación de los campus (una vez) | $4.716.681 | $7.861.135 | $12.577.816 |
| Costos recurrentes de los campus (12 meses) | $1.370.289 | $2.283.815 | $3.654.104 |
| **Costo de operación del primer año** | **$18.349.452** | **$22.407.431** | **$28.494.400** |
| Costo por campus (primer año) | $6.116.484 | $4.481.486 | $3.561.800 |
| Costo por campus incluyendo amortización del desarrollo | $9.292.889 | $6.387.329 | $4.752.952 |
| Costo anual desde el segundo año (sin incorporación) | $13.632.772 | $14.546.298 | $15.916.587 |
| Costo anual por campus desde el segundo año | $4.544.257 | $2.909.260 | $1.989.573 |
 
**Interpretación.** Con 5 campus, una licencia anual de **$4,5 millones por campus** cubre los costos de operación del primer año, y de **$6,4 millones** cubre además la amortización del desarrollo. A partir del segundo año el punto de equilibrio baja a unos **$2,9 millones por campus**. El precio de venta es una decisión de negocio que queda por definir; estas cifras son el piso por debajo del cual el servicio sería deficitario. Como el costo por campus baja al sumar campus, el modelo mejora con la escala, que coincide con la visión del proyecto (sección 1.1 de la página Sprint_1).
 
---
 
## 5. Riesgos
 
### 5.1 Inventario de riesgos
 
| Código | Riesgo | Descripción |
|---|---|---|
| R1 | Precisión insuficiente del modelo | El modelo de reconocimiento visual identifica un bloque distinto al real, y la aplicación anuncia una ubicación incorrecta. |
| R2 | Dataset insuficiente o desbalanceado | Pocas imágenes por zona, o imágenes tomadas en una sola condición de luz, horario o clima, reducen la capacidad del modelo para generalizar. |
| R3 | Cambios físicos en el campus | Obras, señalización nueva o cambios de fachada hacen que las imágenes de referencia dejen de representar el lugar real. |
| R4 | Caída o lentitud del servidor de inferencia | El procesamiento está centralizado en el servidor; si este falla o responde lento, el usuario no recibe su ubicación en menos de 3 segundos. |
| R5 | Falta de conectividad en zonas del campus | Sin conexión a internet, la aplicación no puede enviar la imagen al servidor ni recibir el resultado. |
| R6 | Accesibilidad deficiente en la interfaz | Etiquetas de TalkBack incompletas o gestos poco estándar impiden que la persona con discapacidad visual use la aplicación de forma autónoma. El equipo no tiene integrantes con discapacidad visual (sesgo registrado en el Sprint 0). |
| R7 | Pocos participantes para validar con usuarios reales | La disponibilidad de personas con discapacidad visual limita la muestra de las pruebas de usabilidad; la muestra planeada cambió de 6 a 2 participantes antes de la prueba y finalmente participaron 3 personas del perfil A y 1 del perfil B. |
| R8 | Exposición de datos personales en las imágenes | Las fotografías del campus pueden contener rostros o datos de terceros; su almacenamiento sin anonimizar incumpliría la Ley 1581 de 2012 de protección de datos personales. |
| R9 | Costos de nube o credenciales expuestas | Un error en la configuración de la infraestructura (Terraform) puede generar costos no previstos o publicar llaves de acceso en el repositorio. |
| R10 | Problemas de integración del código | El trabajo en varios repositorios y ramas genera conflictos, módulos faltantes o compilaciones fallidas al integrar en `devops` y `main`. |
| R11 | Decisión insegura por una ubicación errónea | Una ubicación incorrecta lleva al usuario a desplazarse hacia un lugar que no esperaba, con riesgo para su seguridad física. |
| R12 | Rendimiento en dispositivos de gama baja | Cámaras de baja calidad o poca memoria producen fotografías no válidas o cierres de la aplicación. |
 
### 5.2 Matriz de probabilidad e impacto
 
| Probabilidad \ Impacto | Despreciable | Marginal | Moderado | Crítico | Catastrófico |
|---|---|---|---|---|---|
| **Seguro** | Bajo | Moderado | Alto | Extremo | Extremo |
| **Muy probable** | Mínimo | **Bajo: R10** | **Moderado: R2, R7** | Moderado | Extremo |
| **Posible** | Mínimo | **Bajo: R12** | **Moderado: R3, R5** | **Moderado: R1, R4, R6** | Alto |
| **Poco probable** | Mínimo | Bajo | Bajo | **Moderado: R9** | **Alto: R8** |
| **Raro** | Mínimo | Mínimo | Bajo | Moderado | **Alto: R11** |
 
Resumen por nivel:
 
| Nivel | Riesgos |
|---|---|
| Alto | R8, R11 |
| Moderado | R1, R2, R3, R4, R5, R6, R7, R9 |
| Bajo | R10, R12 |
 
### 5.3 Matriz RACI
 
Roles: Product Owner (PO), Scrum Master (SM), Arquitecto (AR), Tester (TE), Diseñador de interfaz (IU), Desarrollador front-end (FE), Desarrollador back-end / DevOps (BD).
 
| Integrante | Rol |
|---|---|
| Miguel Cock | Product Owner (PO) |
| Miguel Ángel Ortiz Puerta | Scrum Master (SM) |
| Mateo Cadavid | Arquitecto (AR) |
| Jerónimo Contreras | Tester (TE) |
| Emmanuel Castaño | Diseñador de interfaz (IU) |
| Miguel Ángel García | Desarrollador front-end (FE) |
| Alejandro Posada | Desarrollador back-end / DevOps (BD) |
 
| Actividad de gestión de riesgos | PO | SM | AR | TE | IU | FE | BD |
|---|---|---|---|---|---|---|---|
| 1. Identificar riesgos | I | A | R | R | R | R | R |
| 2. Evaluar probabilidad e impacto | C | A | R | C | C | C | C |
| 3. Definir estrategias de mitigación | C | A | R | R | R | C | R |
| 4. Aprobar estrategias y riesgo residual | A | R | C | I | I | I | I |
| 5. Monitorear el modelo y el dataset (R1, R2, R3) | I | I | A | R | I | I | C |
| 6. Monitorear infraestructura y despliegue (R4, R5, R9) | I | I | C | C | I | I | A |
| 7. Monitorear accesibilidad y usabilidad (R6, R7, R11, R12) | C | I | I | R | A | R | I |
| 8. Proteger datos personales (R8) | I | I | A | C | I | I | R |
| 9. Controlar la integración del código (R10) | I | A | C | R | R | R | R |
| 10. Reportar el estado de los riesgos en las ceremonias | I | A | R | R | R | R | R |
 
R: responsable de ejecutar · A: rinde cuentas (uno por actividad) · C: consultado · I: informado.
 
### 5.4 Estrategias de mitigación
 
| Código | Nivel | Estrategia | Acciones | Responsable |
|---|---|---|---|---|
| R1 | Moderado | Mitigar | Medir la precisión por bloque con un conjunto de validación separado; si la confianza del modelo es baja, la aplicación lo informa en vez de dar un bloque. | Mateo Cadavid |
| R2 | Moderado | Mitigar | Recolectar imágenes en distintos horarios y condiciones de luz; definir un mínimo de capturas por zona antes de entrenar. | Jerónimo Contreras |
| R3 | Moderado | Mitigar | Programar recolecciones periódicas y reentrenar el modelo cuando cambie una zona; conservar los datos crudos originales. | Mateo Cadavid |
| R4 | Moderado | Mitigar | Monitorear el tiempo de respuesta del servidor, configurar reinicio automático de los servicios y avisar por voz cuando el servidor no responda. | Alejandro Posada |
| R5 | Moderado | Mitigar | Detectar la falta de conexión antes de enviar la foto y comunicarlo por voz con una acción sugerida (hipótesis 4 del protocolo de usabilidad). | Miguel Ángel García |
| R6 | Moderado | Mitigar | Revisar cada pantalla con TalkBack activo antes de cada PR y validar las tareas con usuarios reales del perfil A. | Emmanuel Castaño |
| R7 | Moderado | Mitigar | Coordinar con el cliente y la fundación sesiones adicionales con más participantes; tratar los resultados actuales como exploratorios. | Emmanuel Castaño |
| R8 | Alto | Evitar | Anonimizar rostros y datos de terceros antes de almacenar las imágenes; restringir el acceso al dataset a roles autorizados. | Alejandro Posada |
| R9 | Moderado | Mitigar | Guardar las credenciales en secretos del repositorio, nunca en el código; definir alertas de presupuesto en el proveedor de nube. | Alejandro Posada |
| R10 | Bajo | Mitigar | Mantener el flujo rama HU → `devops` → `main` con revisión de PR y ejecución de pruebas antes de integrar. | Miguel Ángel Ortiz Puerta |
| R11 | Alto | Mitigar | Anunciar la ubicación con un nivel de confianza y advertir que la aplicación complementa, y no reemplaza, el bastón o el perro guía. | Emmanuel Castaño |
| R12 | Bajo | Aceptar | Definir un dispositivo mínimo soportado y validar la calidad de la foto antes de enviarla (hipótesis 3 del protocolo de usabilidad). | Miguel Ángel García |
 
---
 
## 6. Viabilidad del proyecto
 
### 6.1 Análisis
 
#### Viabilidad técnica: **viable**
 
- CampusVision se construyó con tecnologías consolidadas: app Android (Kotlin y Jetpack Compose), backend en FastAPI, servicio de embeddings con DINOv2 e infraestructura como código en AWS con Terraform. El informe de cierre (sección 7.1) refleja el estado al 31 de octubre de 2026; después de ese corte el equipo completó el servicio de embeddings, y el producto se entrega con la funcionalidad comprometida para el Sprint 3.
- En las pruebas de usabilidad del 28 de octubre de 2026 (sección 7.2) las 3 personas con discapacidad visual obtuvieron su ubicación correcta, por lo que la hipótesis H1 se cumple en precisión.
- Quedan puntos técnicos por mejorar: el tiempo de respuesta no se midió, el umbral de confianza dio un falso aviso de imprecisión en el Bloque 38 y el comando de voz "uno" falló en 2 de 3 participantes. Son ajustes de configuración y calibración, no limitaciones de fondo de la arquitectura.
- La arquitectura por campus permite que agregar una universidad solo exija repetir el ciclo de recolección y entrenamiento (sección 2.5 de la página Sprint_0), sin cambios en el sistema.
#### Viabilidad operativa: **viable con condiciones**
 
- La usabilidad es aceptable: SUS de 71,7 en el perfil A (personas con discapacidad visual) y de 70,0 en el perfil B (recolector), ambos por encima del umbral de 68.
- La adopción depende de la confianza del usuario: los participantes no usarían la app sin el bastón, de modo que la herramienta se plantea como un **complemento** de las ayudas existentes, no como un reemplazo (riesgo R11).
- Incorporar un campus exige recolectar fotografías en ese campus (≈ 56 horas de trabajo según la sección 4.3.2) y repetirlo cuando cambie el espacio físico (R3).
- La app requiere conexión a internet y la muestra de las pruebas fue pequeña (3 + 1 participantes), por lo que sus resultados se consideran exploratorios (R7).
#### Viabilidad económica: **viable como proyecto de bajo costo, con un modelo de ingresos por definir**
 
- El desarrollo costó $28.587.642 valorando el tiempo del equipo, pero solo cerca de $1,6 millones salieron en efectivo (sección 4.2); la infraestructura se cubrió con créditos de la universidad.
- La operación cuesta cerca de $1,0 millones al mes en costos fijos, y cada campus nuevo suma unos $1,6 millones una sola vez y $38.064 al mes.
- El usuario final no paga. Si se licencia a las universidades, el precio mínimo para cubrir costos con 5 campus es de unos $4,5 millones anuales por campus en el primer año y $2,9 millones desde el segundo (sección 4.3.3).
- La competencia (Lazarillo, GoodMaps, NaviLens, BlindSquare) cobra a las instituciones el mapeo o la instalación de hardware, mientras que CampusVision usa solo fotografías de celular, lo que reduce el costo de incorporación de cada campus (sección 1.2.2 de la página Sprint_0).
- El beneficio principal es social (autonomía de personas con discapacidad visual en el campus) y de investigación, no un retorno financiero medido. No se hizo un estudio de disposición de pago de las universidades.
#### Viabilidad legal y ética: **condicionada**
 
- Las fotografías pueden contener rostros o datos de terceros, lo que exige anonimizarlas conforme a la Ley 1581 de 2012 (R8, riesgo residual alto según la sección 7.3). Es condición para recolectar datos fuera del equipo.
- Una ubicación errónea puede llevar al usuario a un lugar inesperado (R11, riesgo residual alto). Debe mitigarse mostrando el nivel de confianza y reforzando que la app no reemplaza el bastón ni el perro guía.
- El registro del software ante la DNDA no tiene costo.
### 6.2 Conclusión
 
CampusVision es **viable técnica y operativamente en su alcance actual** (Biblioteca y Bloque 38 de EAFIT, uso supervisado) y **económicamente sostenible con costos bajos**: unos $1,0 millones mensuales fijos más $1,6 millones por campus nuevo. La conclusión es coherente con el análisis de costos y riesgos de este documento: lo que falta para pasar de proyecto académico a servicio real no es tecnología sino tres condiciones:
 
1. **Seguridad del usuario:** reducir los falsos avisos de baja confianza, medir la precisión por bloque y comunicar la ubicación como apoyo y no como reemplazo del bastón (R1, R11).
2. **Protección de datos:** implementar y verificar la anonimización de rostros y datos de terceros antes de recolectar fotografías con otras personas (R8).
3. **Validación ampliada:** repetir las pruebas de usabilidad con más participantes, medir el tiempo de respuesta y mejorar el comando de voz (R6, R7).
Si se cumplen estas condiciones, el modelo de licencia institucional permite cubrir los costos desde 3 campus, y el costo por campus baja a medida que se suman universidades de Medellín. Se recomienda continuar el proyecto como piloto con las universidades de Medellín, con acompañamiento del cliente y de la fundación aliada.
 
---
 
## 7. Informe de cierre
 
Corte: 31 de octubre de 2026. Fuentes: repositorio [Proyecto_4U](https://github.com/Ang3l1485/Proyecto_4U) (ramas `main`, `devops` y ramas de HU), planes de cada carpeta (`docs/PLAN.md`), resultados de las pruebas automáticas y de la prueba de usabilidad del 28 de octubre de 2026.
 
### 7.1 Resumen ejecutivo de funcionalidades finales
 
CampusVision quedó como un monorepo con cuatro componentes: la app Android (Kotlin + Jetpack Compose), el backend (FastAPI), el servicio de embeddings (DINOv2) y la infraestructura como código (Terraform en AWS). La app es una sola aplicación con dos flujos: el público, para la persona con discapacidad visual (controlado por voz y compatible con TalkBack), y el protegido, para el administrador.
 
| Componente | Funcionalidad | Estado al cierre |
|---|---|---|
| App, flujo público | Inicio con comandos por voz, escaneo de 360° con 5 fotos, selección de destino por voz o por lista con confirmación "sí / no" | Implementado sobre datos simulados (*stubs*) |
| App, flujo administrador | Inicio de sesión, panel según el rol y gestión de usuarios con roles y activación de cuentas (HU-017) | Implementado sobre datos en memoria |
| App, flujo administrador | Ubicación manual, calibración de la longitud del paso y recolección con navegación inercial (pasos y rumbo) (HU-010) | Implementado con datos locales |
| App, flujo administrador | Editor de mapa y alertas, galería de imágenes y videos | Implementado con datos locales; sincronización simulada |
| Backend FastAPI | API de localización, ingesta y purga del dataset | Diseñado y documentado; sin código en `main` |
| Servicio de embeddings DINOv2 | Conversión de fotos en vectores para comparar lugares | Diseñado y documentado; sin código en `main` |
| Infraestructura AWS (Terraform) | Preparación de la cuenta, entorno `dev` e integración continua de Terraform (plan en cada PR, `apply` con aprobación manual) | Hecho (INF-0.1 e INF-0.2); red y grupos de seguridad en curso (INF-1.1) |
 
 
 
### 7.2 Evidencias de pruebas y calidad
 
#### Pruebas automáticas
 
Todas son pruebas unitarias en JVM (JUnit 4), ejecutadas con `./gradlew testDebugUnitTest`. Cada funcionalidad tiene al menos un caso de camino feliz y uno de flujo alternativo.
 
| HU | Responsable | Pruebas | Fallos | Rama | Ejecución |
|---|---|---|---|---|---|
| HU-02: Usuario final (Inicio, Ubicarme e Ir a un lugar) | Miguel Ángel García | 62 | 0 | `HU2-usuario` | 14 de octubre de 2026; 7,009 s |
| HU-017: Gestión de usuarios | Emmanuel Castaño | 15 | 0 | `devops` | Sprint 2; 0,82 s |
| HU-010: Recolección, calibración y sensores | Jerónimo Contreras | 19 | 0 | `devops` | 31 de octubre de 2026; 0,057 s |
| **Total** | | **96** | **0** | | |
 
Cobertura de líneas medida con JaCoCo:
 
| Clase | HU | Líneas cubiertas | Ramas cubiertas |
|---|---|---|---|
| `GestionUsuarios`, `PoliticaAcceso`, repositorio y excepciones | HU-017 | 94 % (61 de 65) | — |
| `PdrEngine` | HU-010 | 96 % (55 de 57) | 63 % (15 de 24) |
| `StepDetector` | HU-010 | 93 % (38 de 41) | 69 % (11 de 16) |
| `DisparadorCaptura` | HU-010 | 78 % (14 de 18) | 75 % (9 de 12) |
| `CalibracionPaso` | HU-010 | 65 % (13 de 20) | 92 % (11 de 12) |
 
Limitaciones:
 
- `PdrTracker` y `OrientationProvider` dependen de los sensores de Android y no se pueden ejecutar en JUnit puro; se validan en el dispositivo.
- La rama `devops` no compila por sí sola porque faltan módulos de la app aún no integrados. Las pruebas de HU-010 se ejecutaron sobre el proyecto base del 14 de octubre, cuyo código de esas clases es idéntico al de `devops`.
- Tras la reestructuración de `main` en carpetas `project/`, las 96 pruebas no están en `main`: solo quedan las pruebas de ejemplo de Android Studio.
- Análisis estático (Android Lint): 1 error en `MapaWebView.kt` (`JavascriptInterface`) y 60 advertencias, reportados en el Sprint 2.
#### Pruebas funcionales
 
Los casos de prueba de las HU-001 a HU-005 (módulo de recolección) se diseñaron y ejecutaron en el Sprint 1, con su conexión HU, caso de prueba y error corregido. 
 
#### Pruebas de usabilidad
 
Se ejecutaron el 28 de octubre de 2026 en el campus de EAFIT (Bloque 35 y Bloque 38, cerca de la Biblioteca), siguiendo el protocolo del Sprint 2. La app evaluada ya no usa una sola foto: la persona da una vuelta de 360° y la app captura 5 fotos; el análisis se inicia diciendo "uno" o con el botón.
 
- Participantes: 3 personas con discapacidad visual (perfil A) y 1 recolector de datos (perfil B).
- Cuestionario SUS: leído en voz alta al perfil A y respondido por escrito por el perfil B.
| Participante | Perfil | Puntaje SUS |
|---|---|---|
| P1 | A | 50,0 |
| P2 | A | 85,0 |
| P3 | A | 80,0 |
| **Promedio perfil A** | | **71,7** |
| R1 | B | 70,0 |
 
- Ambos perfiles superan el umbral de 68 (usabilidad aceptable); P1 queda por debajo.
- Los tres participantes del perfil A calificaron con 4 de 5 la afirmación "Encontré la aplicación innecesariamente compleja", y con 5 de 5 "Me gustaría usar esta aplicación con frecuencia".
- Los criterios de tiempo de las hipótesis no se pudieron medir.
**Resultados por hipótesis**
 
- **H1: Reconocimiento de ubicación (perfil A): se cumple en precisión.** Los 3 participantes obtuvieron su ubicación correcta (P1 en el Bloque 35 y el Bloque 38). El tiempo de respuesta no se midió; P3 pidió reducir los tiempos de espera.
- **H2: Navegación por voz y gestos (perfil A): no se cumple.** El comando de voz "uno" para iniciar falló en 2 de 3 participantes: P1 y P3 necesitaron 3 intentos, y P1 terminó usando el botón. P2 lo logró en un intento. P3 necesitó ayuda para abrir la app. La selección de destino no se registró.
- **H3: Recuperación ante una foto no válida (perfil A): no evaluada.** No se registró ningún caso de foto no válida. P3 sugirió un máximo de 2 reintentos cuando la app no funcione.
- **H4: Ubicación no reconocida (perfil A): evaluada; el aviso no se pudo comprobar.** Se probó en un lugar que no estaba registrado en el dataset y la app lo reconoció de todas formas, así que no llegó a mostrar el mensaje de ubicación no reconocida. Hallazgo relacionado: en el Bloque 38 la app dijo que el resultado no era preciso cuando sí lo era (falso aviso de baja confianza). P3 sintió que la ubicación no era confiable aunque sí acertó.
- **H5: Registro de captura con metadatos (perfil B): se cumple.** El participante encontró fácil registrar y etiquetar las capturas; casi no hubo observaciones. SUS de 70.
Observaciones principales del perfil A:
 
| Tema | Observación |
|---|---|
| Vuelta de 360° | Prefieren la vuelta completa porque da más seguridad y la indicación se entendió, pero sienten que deben girar muy despacio; varias vueltas cansan o pueden marear. P1 sugiere poder girar hacia cualquier lado, no solo a la derecha. |
| Voz frente a botón | Prefieren la voz, sobre todo con ruido, pero el reconocimiento falló varias veces. Sugieren que la app indique cuándo hablar después de cada instrucción y cuidar el volumen de los sonidos fuertes. |
| Confianza | La confianza fue baja incluso con resultados correctos. P3 volvería a girar y se apoyaría en el bastón; no usaría la app sin bastón. |
| Contexto de uso | No se puede tener el celular afuera todo el tiempo; sin datos móviles la app no funciona; la batería se descarga. Conviene probar en distintos modelos de celular. |
| Aspectos positivos | Buen sonido, las alertas les parecieron bien y la guía por números le sirvió a P2. |
 
Ajustes recomendados: corregir el umbral de confianza que dio un falso aviso de imprecisión, mejorar el reconocimiento del comando "uno", indicar cuándo hablar, permitir girar en ambos sentidos, reducir la cantidad de vueltas y los tiempos de espera, y limitar a 2 los reintentos.
 
### 7.3 Informe final de riesgos
 
| Código | Riesgo | Nivel inicial | Estado al cierre | Riesgo residual | Decisión |
|---|---|---|---|---|---|
| R1 | Precisión insuficiente del modelo | Moderado | Abierto: el servicio de inferencia no está integrado con la app | Moderado | Tolerar en el alcance académico; medir la precisión por bloque antes de un uso real |
| R2 | Dataset insuficiente o desbalanceado | Moderado | Mitigado en parte: recolección con calibración del paso y navegación inercial | Moderado | Tolerar; ampliar la recolección en distintas condiciones de luz |
| R3 | Cambios físicos en el campus | Moderado | Sin ocurrencia en el proyecto | Bajo | Tolerar |
| R4 | Caída o lentitud del servidor | Moderado | Abierto: el servidor de inferencia no está desplegado | Moderado | Tolerar en el alcance académico |
| R5 | Falta de conectividad | Moderado | Abierto: el aviso por voz depende de la integración con el backend | Moderado | Tolerar |
| R6 | Accesibilidad deficiente | Moderado | Mitigado en parte: validado con 3 usuarios reales (SUS promedio de 71,7); el comando de voz falló en 2 de 3 participantes | Moderado | Tolerar; aplicar los ajustes de voz y de la vuelta de 360° |
| R7 | Pocos participantes | Moderado | Materializado: la muestra cambió de 6 a 2 participantes planeados; participaron 3 del perfil A y 1 del perfil B | Moderado | Tolerar; los resultados se tratan como exploratorios |
| R8 | Datos personales en las imágenes | Alto | Abierto: la anonimización está diseñada en el backend, pero no implementada | Alto | No tolerable para un despliegue real; implementarla antes de recolectar datos con terceros |
| R9 | Costos de nube o credenciales expuestas | Moderado | Mitigado: la integración continua usa roles de AWS y aprobación manual del `apply` | Bajo | Tolerar |
| R10 | Problemas de integración del código | Bajo | Materializado: `devops` no compila por módulos faltantes y `main` perdió las pruebas tras la reestructuración | Moderado | Mitigar: reintegrar las pruebas en `main` |
| R11 | Decisión insegura por una ubicación errónea | Alto | Abierto: la app ya avisa baja confianza, pero dio un falso aviso en el Bloque 38; los participantes no usarían la app sin bastón | Alto | No tolerable para un uso sin acompañamiento; tolerado solo en pruebas supervisadas |
| R12 | Rendimiento en gama baja | Bajo | Sin ocurrencia reportada | Bajo | Tolerar |
 
Riesgo residual que se tolera: los riesgos de nivel bajo y moderado, dado el alcance académico y que el sistema no se usará sin acompañamiento. R8 y R11 quedan como condiciones para cualquier uso fuera de pruebas supervisadas.
 
### 7.4 Métricas 
 
| Métrica | Valor |
|---|---|
| Pruebas automáticas | 96 pruebas, 0 fallos |
| Cobertura de líneas (clases con pruebas) | 65 % a 96 % por clase |
| SUS promedio | 71,7 (perfil A) y 70,0 (perfil B), sobre 100 |
| Participantes en usabilidad | 3 del perfil A y 1 del perfil B |
Claude


Sprint3 caso de negocio e informe de cierre campusvision · MD
# Caso de negocio e informe de cierre — CampusVision
 
## 4. Finanzas
 
Esta sección completa el Caso de Negocio de CampusVision con el presupuesto de desarrollo (pre-operación) y el presupuesto de operación. Todos los valores están en **pesos colombianos (COP)**. Cuando una fuente publica el precio en dólares, se convirtió con una TRM de referencia de **$3.175 COP/USD** (TRM del 16 de octubre de 2026: $3.174,60).
 
### 4.1 Supuestos y fuentes
 
| Código | Supuesto | Valor | Fuente / justificación |
|--------|----------|-------|------------------------|
| S1 | Duración del desarrollo | 14 semanas (≈ 3,2 meses), desde la semana 2 o 3 del semestre hasta el 4 de noviembre de 2026 | Información del equipo |
| S2 | Personas valoradas | 7 (6 estudiantes del equipo + Product Owner) | Matriz RACI (sección 5.3) |
| S3 | Dedicación por persona | 9 h/semana (3 créditos × 3 h) | Equivalencia académica del curso |
| S4 | Tarifa de ingeniero | **$28.000 COP/hora** | Sueldo promedio de ingeniero de software en Colombia: $5.085.546/mes (Indeed, actualizado el 2 de octubre de 2026), dividido entre 182 h/mes (jornada de 42 h semanales); se redondea a $28.000 |
| S5 | Equipos | 6 portátiles y 3 celulares Android usados en el desarrollo y las pruebas | Información del equipo |
| S6 | Valor de referencia de los equipos | Portátil $3.500.000; celular $1.200.000; depreciación lineal a 36 meses | **Estimación del equipo de documentación**; ajustar al precio real |
| S7 | Claude Pro | 6 suscripciones (una por estudiante) durante 4 meses, a USD 20/mes | Precio oficial de Claude Pro (USD 20/mes, [Anthropic](https://support.anthropic.com/en/articles/8325610-how-much-does-claude-pro-cost)); el número de suscripciones es una estimación |
| S8 | Nube en desarrollo | USD 32 consumidos de los USD 50 en créditos de la universidad | Información del equipo |
| S9 | Registro de propiedad intelectual | $0: el registro de software ante la Dirección Nacional de Derecho de Autor (DNDA) es gratuito | [Colombia Tramita](https://colombiatramita.co/empresa-emprendimiento/derechos-autor-dnda/) |
| S10 | Publicación en Google Play | USD 25, pago único | [Google Play Console](https://support.google.com/googleplay/android-developer/answer/6112435) |
| S11 | Servidor de operación | Instancia AWS EC2 `t3.xlarge` (4 vCPU, 16 GiB) encendida 24/7: USD 0,1664/h × 730 h = USD 121,47/mes | [Precio de EC2 t3.xlarge en us-east-1](https://www.devzero.io/instances/aws/t3.xlarge); tamaño estimado para ejecutar la API y el servicio de embeddings en CPU |
| S12 | Almacenamiento | S3 Standard USD 0,023/GB-mes; disco del servidor 50 GB a USD 0,08/GB-mes | [Precios de S3](https://costgoat.com/pricing/amazon-s3) |
| S13 | Escenario de operación | Campus de universidades de Medellín: 3, 5 u 8 campus; se toma **5 campus** como escenario base | Estimación; ajustable |
| S14 | Modelo de negocio | Hoy el proyecto es gratuito y académico. Para el análisis se supone que el sistema podría ofrecerse a las universidades mediante una **licencia institucional anual**, gratuita para el usuario final con discapacidad visual | Supuesto del equipo |
 
### 4.2 Presupuesto pre-operación
 
Costo de desarrollar CampusVision y dejarlo listo para llevarlo al mercado.
 
| RUBROS | UNIDAD | COSTO UNITARIO | CANTIDAD | SUBTOTAL |
|--------|--------|---------------:|---------:|---------:|
| **PERSONAL** | | | | **$24.696.000** |
| Equipo de desarrollo y Product Owner (7 personas × 9 h × 14 semanas) | Hora de ingeniero | $28.000 | 882 | $24.696.000 |
| **EQUIPOS** | | | | **$2.186.667** |
| Portátiles (6): uso de 3,2 meses sobre vida útil de 36 meses | Equipo-mes | $97.222 | 19,2 | $1.866.667 |
| Celulares Android (3) para pruebas | Equipo-mes | $33.333 | 9,6 | $320.000 |
| **LICENCIAS** | | | | **$1.603.375** |
| Claude Pro (asistente de IA para desarrollo y documentación) | Suscripción-mes (USD 20) | $63.500 | 24 | $1.524.000 |
| Cuenta de desarrollador de Google Play (publicación de la app) | Pago único (USD 25) | $79.375 | 1 | $79.375 |
| **ACTIVOS DIGITALES** | | | | **$101.600** |
| Infraestructura en AWS durante el desarrollo (financiada con créditos de la universidad) | Consumo (USD 32) | $101.600 | 1 | $101.600 |
| **TRANSPORTE** | | | | **$0** |
| Recolección de fotografías y pruebas de usabilidad en el campus de EAFIT (el equipo estudia allí; los participantes no recibieron incentivo) | — | $0 | — | $0 |
| **REGISTRO DE PROPIEDAD INTELECTUAL** | | | | **$0** |
| Registro del software ante la DNDA (trámite gratuito) | Trámite | $0 | 1 | $0 |
| **PUBLICIDAD** | | | | **$0** |
| Proyecto académico sin campaña de lanzamiento | — | $0 | — | $0 |
| **TOTAL** | | | | **$28.587.642** |
 
**Lectura del presupuesto.** El 86 % del total ($24.696.000) corresponde a la valoración del tiempo del equipo; no fue un desembolso. El gasto en dinero efectivo fue mucho menor: las suscripciones de Claude Pro ($1.524.000) y los USD 32 de AWS, que se cubrieron con créditos de la universidad.
 
### 4.3 Presupuesto de la operación
 
Costos de distribuir, vender y usar CampusVision una vez desarrollado.
 
#### 4.3.1 Costos fijos
 
Costos que no dependen del número de campus ni de usuarios.
 
| Rubro | Cálculo | Valor mensual |
|-------|---------|--------------:|
| Servidor de aplicación (API y servicio de embeddings) en AWS EC2 `t3.xlarge` | USD 0,1664/h × 730 h = USD 121,47 | $385.674 |
| Disco del servidor (50 GB) | 50 GB × USD 0,08 = USD 4,00 | $12.700 |
| Soporte y mantenimiento (correcciones, actualizaciones, monitoreo) | 20 h × $28.000 | $560.000 |
| Suscripción de Claude Pro para mantenimiento | 1 × USD 20 | $63.500 |
| **TOTAL COSTOS FIJOS** | | **$1.021.874 / mes** (≈ $12.262.483 / año) |
 
#### 4.3.2 Costos variables
 
Costos asociados a cada campus nuevo y a cada usuario.
 
**Por campus nuevo (hay que entrenar el modelo con fotografías de ese campus):**
 
| Rubro | Cálculo | Valor |
|-------|---------|------:|
| *Costo único de incorporación* | | |
| Recolección de fotografías con la herramienta de captura | 32 h × $28.000 | $896.000 |
| Anonimización y preparación del dataset | 8 h × $28.000 | $224.000 |
| Entrenamiento y validación del modelo | 16 h × $28.000 | $448.000 |
| Cómputo para el entrenamiento | 8 h × USD 0,1664 | $4.227 |
| **Total incorporación (una vez por campus)** | | **$1.572.227** |
| *Costo recurrente* | | |
| Almacenamiento del dataset del campus (≈ 10 GB en S3) | 10 GB × USD 0,023 | $730 / mes |
| Actualización anual del dataset ante cambios físicos del campus (riesgo R3) | 16 h × $28.000 ÷ 12 | $37.333 / mes |
| **Total recurrente por campus** | | **$38.064 / mes** (≈ $456.763 / año) |
 
**Por usuario:**
 
| Rubro | Cálculo | Valor |
|-------|---------|------:|
| Cómputo por consulta de ubicación (5 fotografías; se estima ≈ 10 s de servidor) | 10 s × USD 0,1664/h | ≈ $1,5 por consulta |
| Usuario con 60 consultas al mes | 60 × $1,47 | ≈ $88 por usuario / mes |
 
> El tiempo de procesamiento por consulta **no se midió** en las pruebas de usabilidad (sección 7.2); el valor de 10 s es una estimación. Aun si fuera diez veces mayor, el costo por usuario seguiría siendo inferior a $900 al mes, por lo que el costo por usuario es marginal frente a los costos fijos y por campus.
 
#### 4.3.3 Escenario de operación y precio mínimo por campus
 
Se calcula el costo del primer año para 3, 5 u 8 campus de universidades de Medellín. Se muestran dos versiones: solo costos de operación, y operación más la amortización del presupuesto pre-operación en 3 años ($28.587.642 ÷ 3 = $9.529.214 por año).
 
| Concepto | 3 campus | **5 campus (base)** | 8 campus |
|----------|---------:|--------------------:|---------:|
| Costos fijos del año | $12.262.483 | $12.262.483 | $12.262.483 |
| Incorporación de los campus (una vez) | $4.716.681 | $7.861.135 | $12.577.816 |
| Costos recurrentes de los campus (12 meses) | $1.370.289 | $2.283.815 | $3.654.104 |
| **Costo de operación del primer año** | **$18.349.452** | **$22.407.431** | **$28.494.400** |
| Costo por campus (primer año) | $6.116.484 | $4.481.486 | $3.561.800 |
| Costo por campus incluyendo amortización del desarrollo | $9.292.889 | $6.387.329 | $4.752.952 |
| Costo anual desde el segundo año (sin incorporación) | $13.632.772 | $14.546.298 | $15.916.587 |
| Costo anual por campus desde el segundo año | $4.544.257 | $2.909.260 | $1.989.573 |
 
**Interpretación.** Con 5 campus, una licencia anual de **$4,5 millones por campus** cubre los costos de operación del primer año, y de **$6,4 millones** cubre además la amortización del desarrollo. A partir del segundo año el punto de equilibrio baja a unos **$2,9 millones por campus**. El precio de venta es una decisión de negocio que queda por definir; estas cifras son el piso por debajo del cual el servicio sería deficitario. Como el costo por campus baja al sumar campus, el modelo mejora con la escala, que coincide con la visión del proyecto (sección 1.1 de la página Sprint_1).
 
---
 
## 5. Riesgos
 
### 5.1 Inventario de riesgos
 
| Código | Riesgo | Descripción |
|---|---|---|
| R1 | Precisión insuficiente del modelo | El modelo de reconocimiento visual identifica un bloque distinto al real, y la aplicación anuncia una ubicación incorrecta. |
| R2 | Dataset insuficiente o desbalanceado | Pocas imágenes por zona, o imágenes tomadas en una sola condición de luz, horario o clima, reducen la capacidad del modelo para generalizar. |
| R3 | Cambios físicos en el campus | Obras, señalización nueva o cambios de fachada hacen que las imágenes de referencia dejen de representar el lugar real. |
| R4 | Caída o lentitud del servidor de inferencia | El procesamiento está centralizado en el servidor; si este falla o responde lento, el usuario no recibe su ubicación en menos de 3 segundos. |
| R5 | Falta de conectividad en zonas del campus | Sin conexión a internet, la aplicación no puede enviar la imagen al servidor ni recibir el resultado. |
| R6 | Accesibilidad deficiente en la interfaz | Etiquetas de TalkBack incompletas o gestos poco estándar impiden que la persona con discapacidad visual use la aplicación de forma autónoma. El equipo no tiene integrantes con discapacidad visual (sesgo registrado en el Sprint 0). |
| R7 | Pocos participantes para validar con usuarios reales | La disponibilidad de personas con discapacidad visual limita la muestra de las pruebas de usabilidad; la muestra planeada cambió de 6 a 2 participantes antes de la prueba y finalmente participaron 3 personas del perfil A y 1 del perfil B. |
| R8 | Exposición de datos personales en las imágenes | Las fotografías del campus pueden contener rostros o datos de terceros; su almacenamiento sin anonimizar incumpliría la Ley 1581 de 2012 de protección de datos personales. |
| R9 | Costos de nube o credenciales expuestas | Un error en la configuración de la infraestructura (Terraform) puede generar costos no previstos o publicar llaves de acceso en el repositorio. |
| R10 | Problemas de integración del código | El trabajo en varios repositorios y ramas genera conflictos, módulos faltantes o compilaciones fallidas al integrar en `devops` y `main`. |
| R11 | Decisión insegura por una ubicación errónea | Una ubicación incorrecta lleva al usuario a desplazarse hacia un lugar que no esperaba, con riesgo para su seguridad física. |
| R12 | Rendimiento en dispositivos de gama baja | Cámaras de baja calidad o poca memoria producen fotografías no válidas o cierres de la aplicación. |
 
### 5.2 Matriz de probabilidad e impacto
 
| Probabilidad \ Impacto | Despreciable | Marginal | Moderado | Crítico | Catastrófico |
|---|---|---|---|---|---|
| **Seguro** | Bajo | Moderado | Alto | Extremo | Extremo |
| **Muy probable** | Mínimo | **Bajo: R10** | **Moderado: R2, R7** | Moderado | Extremo |
| **Posible** | Mínimo | **Bajo: R12** | **Moderado: R3, R5** | **Moderado: R1, R4, R6** | Alto |
| **Poco probable** | Mínimo | Bajo | Bajo | **Moderado: R9** | **Alto: R8** |
| **Raro** | Mínimo | Mínimo | Bajo | Moderado | **Alto: R11** |
 
Resumen por nivel:
 
| Nivel | Riesgos |
|---|---|
| Alto | R8, R11 |
| Moderado | R1, R2, R3, R4, R5, R6, R7, R9 |
| Bajo | R10, R12 |
 
### 5.3 Matriz RACI
 
Roles: Product Owner (PO), Scrum Master (SM), Arquitecto (AR), Tester (TE), Diseñador de interfaz (IU), Desarrollador front-end (FE), Desarrollador back-end / DevOps (BD).
 
| Integrante | Rol |
|---|---|
| Miguel Cock | Product Owner (PO) |
| Miguel Ángel Ortiz Puerta | Scrum Master (SM) |
| Mateo Cadavid | Arquitecto (AR) |
| Jerónimo Contreras | Tester (TE) |
| Emmanuel Castaño | Diseñador de interfaz (IU) |
| Miguel Ángel García | Desarrollador front-end (FE) |
| Alejandro Posada | Desarrollador back-end / DevOps (BD) |
 
| Actividad de gestión de riesgos | PO | SM | AR | TE | IU | FE | BD |
|---|---|---|---|---|---|---|---|
| 1. Identificar riesgos | I | A | R | R | R | R | R |
| 2. Evaluar probabilidad e impacto | C | A | R | C | C | C | C |
| 3. Definir estrategias de mitigación | C | A | R | R | R | C | R |
| 4. Aprobar estrategias y riesgo residual | A | R | C | I | I | I | I |
| 5. Monitorear el modelo y el dataset (R1, R2, R3) | I | I | A | R | I | I | C |
| 6. Monitorear infraestructura y despliegue (R4, R5, R9) | I | I | C | C | I | I | A |
| 7. Monitorear accesibilidad y usabilidad (R6, R7, R11, R12) | C | I | I | R | A | R | I |
| 8. Proteger datos personales (R8) | I | I | A | C | I | I | R |
| 9. Controlar la integración del código (R10) | I | A | C | R | R | R | R |
| 10. Reportar el estado de los riesgos en las ceremonias | I | A | R | R | R | R | R |
 
R: responsable de ejecutar · A: rinde cuentas (uno por actividad) · C: consultado · I: informado.
 
### 5.4 Estrategias de mitigación
 
| Código | Nivel | Estrategia | Acciones | Responsable |
|---|---|---|---|---|
| R1 | Moderado | Mitigar | Medir la precisión por bloque con un conjunto de validación separado; si la confianza del modelo es baja, la aplicación lo informa en vez de dar un bloque. | Mateo Cadavid |
| R2 | Moderado | Mitigar | Recolectar imágenes en distintos horarios y condiciones de luz; definir un mínimo de capturas por zona antes de entrenar. | Jerónimo Contreras |
| R3 | Moderado | Mitigar | Programar recolecciones periódicas y reentrenar el modelo cuando cambie una zona; conservar los datos crudos originales. | Mateo Cadavid |
| R4 | Moderado | Mitigar | Monitorear el tiempo de respuesta del servidor, configurar reinicio automático de los servicios y avisar por voz cuando el servidor no responda. | Alejandro Posada |
| R5 | Moderado | Mitigar | Detectar la falta de conexión antes de enviar la foto y comunicarlo por voz con una acción sugerida (hipótesis 4 del protocolo de usabilidad). | Miguel Ángel García |
| R6 | Moderado | Mitigar | Revisar cada pantalla con TalkBack activo antes de cada PR y validar las tareas con usuarios reales del perfil A. | Emmanuel Castaño |
| R7 | Moderado | Mitigar | Coordinar con el cliente y la fundación sesiones adicionales con más participantes; tratar los resultados actuales como exploratorios. | Emmanuel Castaño |
| R8 | Alto | Evitar | Anonimizar rostros y datos de terceros antes de almacenar las imágenes; restringir el acceso al dataset a roles autorizados. | Alejandro Posada |
| R9 | Moderado | Mitigar | Guardar las credenciales en secretos del repositorio, nunca en el código; definir alertas de presupuesto en el proveedor de nube. | Alejandro Posada |
| R10 | Bajo | Mitigar | Mantener el flujo rama HU → `devops` → `main` con revisión de PR y ejecución de pruebas antes de integrar. | Miguel Ángel Ortiz Puerta |
| R11 | Alto | Mitigar | Anunciar la ubicación con un nivel de confianza y advertir que la aplicación complementa, y no reemplaza, el bastón o el perro guía. | Emmanuel Castaño |
| R12 | Bajo | Aceptar | Definir un dispositivo mínimo soportado y validar la calidad de la foto antes de enviarla (hipótesis 3 del protocolo de usabilidad). | Miguel Ángel García |
 
---
 
## 6. Viabilidad del proyecto
 
### 6.1 Análisis
 
#### Viabilidad técnica: **viable**
 
- CampusVision se construyó con tecnologías consolidadas: app Android (Kotlin y Jetpack Compose), backend en FastAPI, servicio de embeddings con DINOv2 e infraestructura como código en AWS con Terraform. El informe de cierre (sección 7.1) refleja el estado al 31 de octubre de 2026; después de ese corte el equipo completó el servicio de embeddings, y el producto se entrega con la funcionalidad comprometida para el Sprint 3.
- En las pruebas de usabilidad del 28 de octubre de 2026 (sección 7.2) las 3 personas con discapacidad visual obtuvieron su ubicación correcta, por lo que la hipótesis H1 se cumple en precisión.
- Quedan puntos técnicos por mejorar: el tiempo de respuesta no se midió, el umbral de confianza dio un falso aviso de imprecisión en el Bloque 38 y el comando de voz "uno" falló en 2 de 3 participantes. Son ajustes de configuración y calibración, no limitaciones de fondo de la arquitectura.
- La arquitectura por campus permite que agregar una universidad solo exija repetir el ciclo de recolección y entrenamiento (sección 2.5 de la página Sprint_0), sin cambios en el sistema.
#### Viabilidad operativa: **viable con condiciones**
 
- La usabilidad es aceptable: SUS de 71,7 en el perfil A (personas con discapacidad visual) y de 70,0 en el perfil B (recolector), ambos por encima del umbral de 68.
- La adopción depende de la confianza del usuario: los participantes no usarían la app sin el bastón, de modo que la herramienta se plantea como un **complemento** de las ayudas existentes, no como un reemplazo (riesgo R11).
- Incorporar un campus exige recolectar fotografías en ese campus (≈ 56 horas de trabajo según la sección 4.3.2) y repetirlo cuando cambie el espacio físico (R3).
- La app requiere conexión a internet y la muestra de las pruebas fue pequeña (3 + 1 participantes), por lo que sus resultados se consideran exploratorios (R7).
#### Viabilidad económica: **viable como proyecto de bajo costo, con un modelo de ingresos por definir**
 
- El desarrollo costó $28.587.642 valorando el tiempo del equipo, pero solo cerca de $1,6 millones salieron en efectivo (sección 4.2); la infraestructura se cubrió con créditos de la universidad.
- La operación cuesta cerca de $1,0 millones al mes en costos fijos, y cada campus nuevo suma unos $1,6 millones una sola vez y $38.064 al mes.
- El usuario final no paga. Si se licencia a las universidades, el precio mínimo para cubrir costos con 5 campus es de unos $4,5 millones anuales por campus en el primer año y $2,9 millones desde el segundo (sección 4.3.3).
- La competencia (Lazarillo, GoodMaps, NaviLens, BlindSquare) cobra a las instituciones el mapeo o la instalación de hardware, mientras que CampusVision usa solo fotografías de celular, lo que reduce el costo de incorporación de cada campus (sección 1.2.2 de la página Sprint_0).
- El beneficio principal es social (autonomía de personas con discapacidad visual en el campus) y de investigación, no un retorno financiero medido. No se hizo un estudio de disposición de pago de las universidades.
#### Viabilidad legal y ética: **condicionada**
 
- Las fotografías pueden contener rostros o datos de terceros, lo que exige anonimizarlas conforme a la Ley 1581 de 2012 (R8, riesgo residual alto según la sección 7.3). Es condición para recolectar datos fuera del equipo.
- Una ubicación errónea puede llevar al usuario a un lugar inesperado (R11, riesgo residual alto). Debe mitigarse mostrando el nivel de confianza y reforzando que la app no reemplaza el bastón ni el perro guía.
- El registro del software ante la DNDA no tiene costo.
### 6.2 Conclusión
 
CampusVision es **viable técnica y operativamente en su alcance actual** (Biblioteca y Bloque 38 de EAFIT, uso supervisado) y **económicamente sostenible con costos bajos**: unos $1,0 millones mensuales fijos más $1,6 millones por campus nuevo. La conclusión es coherente con el análisis de costos y riesgos de este documento: lo que falta para pasar de proyecto académico a servicio real no es tecnología sino tres condiciones:
 
1. **Seguridad del usuario:** reducir los falsos avisos de baja confianza, medir la precisión por bloque y comunicar la ubicación como apoyo y no como reemplazo del bastón (R1, R11).
2. **Protección de datos:** implementar y verificar la anonimización de rostros y datos de terceros antes de recolectar fotografías con otras personas (R8).
3. **Validación ampliada:** repetir las pruebas de usabilidad con más participantes, medir el tiempo de respuesta y mejorar el comando de voz (R6, R7).
Si se cumplen estas condiciones, el modelo de licencia institucional permite cubrir los costos desde 3 campus, y el costo por campus baja a medida que se suman universidades de Medellín. Se recomienda continuar el proyecto como piloto con las universidades de Medellín, con acompañamiento del cliente y de la fundación aliada.
 
---
 
## 7. Informe de cierre
 
Corte: 31 de octubre de 2026. Fuentes: repositorio [Proyecto_4U](https://github.com/Ang3l1485/Proyecto_4U) (ramas `main`, `devops` y ramas de HU), planes de cada carpeta (`docs/PLAN.md`), resultados de las pruebas automáticas y de la prueba de usabilidad del 28 de octubre de 2026.
 
### 7.1 Resumen ejecutivo de funcionalidades finales
 
CampusVision quedó como un monorepo con cuatro componentes: la app Android (Kotlin + Jetpack Compose), el backend (FastAPI), el servicio de embeddings (DINOv2) y la infraestructura como código (Terraform en AWS). La app es una sola aplicación con dos flujos: el público, para la persona con discapacidad visual (controlado por voz y compatible con TalkBack), y el protegido, para el administrador.
 
| Componente | Funcionalidad | Estado al cierre |
|---|---|---|
| App, flujo público | Inicio con comandos por voz, escaneo de 360° con 5 fotos, selección de destino por voz o por lista con confirmación "sí / no" | Implementado sobre datos simulados (*stubs*) |
| App, flujo administrador | Inicio de sesión, panel según el rol y gestión de usuarios con roles y activación de cuentas (HU-017) | Implementado sobre datos en memoria |
| App, flujo administrador | Ubicación manual, calibración de la longitud del paso y recolección con navegación inercial (pasos y rumbo) (HU-010) | Implementado con datos locales |
| App, flujo administrador | Editor de mapa y alertas, galería de imágenes y videos | Implementado con datos locales; sincronización simulada |
| Backend FastAPI | API de localización, ingesta y purga del dataset | Diseñado y documentado; sin código en `main` |
| Servicio de embeddings DINOv2 | Conversión de fotos en vectores para comparar lugares | Diseñado y documentado; sin código en `main` |
| Infraestructura AWS (Terraform) | Preparación de la cuenta, entorno `dev` e integración continua de Terraform (plan en cada PR, `apply` con aprobación manual) | Hecho (INF-0.1 e INF-0.2); red y grupos de seguridad en curso (INF-1.1) |
 
 
 
### 7.2 Evidencias de pruebas y calidad
 
#### Pruebas automáticas
 
Todas son pruebas unitarias en JVM (JUnit 4), ejecutadas con `./gradlew testDebugUnitTest`. Cada funcionalidad tiene al menos un caso de camino feliz y uno de flujo alternativo.
 
| HU | Responsable | Pruebas | Fallos | Rama | Ejecución |
|---|---|---|---|---|---|
| HU-02: Usuario final (Inicio, Ubicarme e Ir a un lugar) | Miguel Ángel García | 62 | 0 | `HU2-usuario` | 14 de octubre de 2026; 7,009 s |
| HU-017: Gestión de usuarios | Emmanuel Castaño | 15 | 0 | `devops` | Sprint 2; 0,82 s |
| HU-010: Recolección, calibración y sensores | Jerónimo Contreras | 19 | 0 | `devops` | 31 de octubre de 2026; 0,057 s |
| **Total** | | **96** | **0** | | |
 
Cobertura de líneas medida con JaCoCo:
 
| Clase | HU | Líneas cubiertas | Ramas cubiertas |
|---|---|---|---|
| `GestionUsuarios`, `PoliticaAcceso`, repositorio y excepciones | HU-017 | 94 % (61 de 65) | — |
| `PdrEngine` | HU-010 | 96 % (55 de 57) | 63 % (15 de 24) |
| `StepDetector` | HU-010 | 93 % (38 de 41) | 69 % (11 de 16) |
| `DisparadorCaptura` | HU-010 | 78 % (14 de 18) | 75 % (9 de 12) |
| `CalibracionPaso` | HU-010 | 65 % (13 de 20) | 92 % (11 de 12) |
 
Limitaciones:
 
- `PdrTracker` y `OrientationProvider` dependen de los sensores de Android y no se pueden ejecutar en JUnit puro; se validan en el dispositivo.
- La rama `devops` no compila por sí sola porque faltan módulos de la app aún no integrados. Las pruebas de HU-010 se ejecutaron sobre el proyecto base del 14 de octubre, cuyo código de esas clases es idéntico al de `devops`.
- Tras la reestructuración de `main` en carpetas `project/`, las 96 pruebas no están en `main`: solo quedan las pruebas de ejemplo de Android Studio.
- Análisis estático (Android Lint): 1 error en `MapaWebView.kt` (`JavascriptInterface`) y 60 advertencias, reportados en el Sprint 2.
#### Pruebas funcionales
 
Los casos de prueba de las HU-001 a HU-005 (módulo de recolección) se diseñaron y ejecutaron en el Sprint 1, con su conexión HU, caso de prueba y error corregido. 
 
#### Pruebas de usabilidad
 
Se ejecutaron el 28 de octubre de 2026 en el campus de EAFIT (Bloque 35 y Bloque 38, cerca de la Biblioteca), siguiendo el protocolo del Sprint 2. La app evaluada ya no usa una sola foto: la persona da una vuelta de 360° y la app captura 5 fotos; el análisis se inicia diciendo "uno" o con el botón.
 
- Participantes: 3 personas con discapacidad visual (perfil A) y 1 recolector de datos (perfil B).
- Cuestionario SUS: leído en voz alta al perfil A y respondido por escrito por el perfil B.
| Participante | Perfil | Puntaje SUS |
|---|---|---|
| P1 | A | 50,0 |
| P2 | A | 85,0 |
| P3 | A | 80,0 |
| **Promedio perfil A** | | **71,7** |
| R1 | B | 70,0 |
 
- Ambos perfiles superan el umbral de 68 (usabilidad aceptable); P1 queda por debajo.
- Los tres participantes del perfil A calificaron con 4 de 5 la afirmación "Encontré la aplicación innecesariamente compleja", y con 5 de 5 "Me gustaría usar esta aplicación con frecuencia".
- Los criterios de tiempo de las hipótesis no se pudieron medir.
**Resultados por hipótesis**
 
- **H1: Reconocimiento de ubicación (perfil A): se cumple en precisión.** Los 3 participantes obtuvieron su ubicación correcta (P1 en el Bloque 35 y el Bloque 38). El tiempo de respuesta no se midió; P3 pidió reducir los tiempos de espera.
- **H2: Navegación por voz y gestos (perfil A): se cumple parcialmente.** El comando de voz "uno" para iniciar falló en 2 de 3 participantes: P1 y P3 necesitaron 3 intentos, y P1 terminó usando el botón. P2 lo logró en un intento. P3 necesitó ayuda para abrir la app. 
- **H3: Recuperación ante una foto no válida (perfil A): no se cumple.** No se registró ningún caso de foto no válida. P3 sugirió un máximo de 2 reintentos cuando la app no funcione.
- **H4: Ubicación no reconocida (perfil A): evaluada; el aviso no se pudo comprobar.** Se probó en un lugar que no estaba registrado en el dataset y la app lo reconoció de todas formas, así que no llegó a mostrar el mensaje de ubicación no reconocida. Hallazgo relacionado: en el Bloque 38 la app dijo que el resultado no era preciso cuando sí lo era (falso aviso de baja confianza). P3 sintió que la ubicación no era confiable aunque sí acertó.
- **H5: Registro de captura con metadatos (perfil B): se cumple.** El participante encontró fácil registrar y etiquetar las capturas; casi no hubo observaciones. SUS de 70.
Observaciones principales del perfil A:
 
| Tema | Observación |
|---|---|
| Vuelta de 360° | Prefieren la vuelta completa porque da más seguridad y la indicación se entendió, pero sienten que deben girar muy despacio; varias vueltas cansan o pueden marear. P1 sugiere poder girar hacia cualquier lado, no solo a la derecha. |
| Voz frente a botón | Prefieren la voz, sobre todo con ruido, pero el reconocimiento falló varias veces. Sugieren que la app indique cuándo hablar después de cada instrucción y cuidar el volumen de los sonidos fuertes. |
| Confianza | La confianza fue baja incluso con resultados correctos. P3 volvería a girar y se apoyaría en el bastón; no usaría la app sin bastón. |
| Contexto de uso | No se puede tener el celular afuera todo el tiempo; sin datos móviles la app no funciona; la batería se descarga. Conviene probar en distintos modelos de celular. |
| Aspectos positivos | Buen sonido, las alertas les parecieron bien y la guía por números le sirvió a P2. |
 
Ajustes recomendados: corregir el umbral de confianza que dio un falso aviso de imprecisión, mejorar el reconocimiento del comando "uno", indicar cuándo hablar, permitir girar en ambos sentidos, reducir la cantidad de vueltas y los tiempos de espera, y limitar a 2 los reintentos.
 
### 7.3 Informe final de riesgos
 
| Código | Riesgo | Nivel inicial | Estado al cierre | Riesgo residual | Decisión |
|---|---|---|---|---|---|
| R1 | Precisión insuficiente del modelo | Moderado | Abierto: el servicio de inferencia no está integrado con la app | Moderado | Tolerar en el alcance académico; medir la precisión por bloque antes de un uso real |
| R2 | Dataset insuficiente o desbalanceado | Moderado | Mitigado en parte: recolección con calibración del paso y navegación inercial | Moderado | Tolerar; ampliar la recolección en distintas condiciones de luz |
| R3 | Cambios físicos en el campus | Moderado | Sin ocurrencia en el proyecto | Bajo | Tolerar |
| R4 | Caída o lentitud del servidor | Moderado | Abierto: el servidor de inferencia no está desplegado | Moderado | Tolerar en el alcance académico |
| R5 | Falta de conectividad | Moderado | Abierto: el aviso por voz depende de la integración con el backend | Moderado | Tolerar |
| R6 | Accesibilidad deficiente | Moderado | Mitigado en parte: validado con 3 usuarios reales (SUS promedio de 71,7); el comando de voz falló en 2 de 3 participantes | Moderado | Tolerar; aplicar los ajustes de voz y de la vuelta de 360° |
| R7 | Pocos participantes | Moderado | Materializado: la muestra cambió de 6 a 2 participantes planeados; participaron 3 del perfil A y 1 del perfil B | Moderado | Tolerar; los resultados se tratan como exploratorios |
| R8 | Datos personales en las imágenes | Alto | Abierto: la anonimización está diseñada en el backend, pero no implementada | Alto | No tolerable para un despliegue real; implementarla antes de recolectar datos con terceros |
| R9 | Costos de nube o credenciales expuestas | Moderado | Mitigado: la integración continua usa roles de AWS y aprobación manual del `apply` | Bajo | Tolerar |
| R10 | Problemas de integración del código | Bajo | Materializado: `devops` no compila por módulos faltantes y `main` perdió las pruebas tras la reestructuración | Moderado | Mitigar: reintegrar las pruebas en `main` |
| R11 | Decisión insegura por una ubicación errónea | Alto | Abierto: la app ya avisa baja confianza, pero dio un falso aviso en el Bloque 38; los participantes no usarían la app sin bastón | Alto | No tolerable para un uso sin acompañamiento; tolerado solo en pruebas supervisadas |
| R12 | Rendimiento en gama baja | Bajo | Sin ocurrencia reportada | Bajo | Tolerar |
 
Riesgo residual que se tolera: los riesgos de nivel bajo y moderado, dado el alcance académico y que el sistema no se usará sin acompañamiento. R8 y R11 quedan como condiciones para cualquier uso fuera de pruebas supervisadas.
 
### 7.4 Métricas 
 
| Métrica | Valor |
|---|---|
| Pruebas automáticas | 96 pruebas, 0 fallos |
| Cobertura de líneas (clases con pruebas) | 65 % a 96 % por clase |
| SUS promedio | 71,7 (perfil A) y 70,0 (perfil B), sobre 100 |
| Participantes en usabilidad | 3 del perfil A y 1 del perfil B |
| Hipótesis cumplidas | 2 de 5 se cumplen (H1 y H5); 2 se cumplen parcialmente (H2: el comando "uno" falló en 2 de 3 participantes; H4: la app ubicó un lugar no registrado); 1 no se cumple (H3: no ocurrió ningún caso de foto no válida) |
 

 

