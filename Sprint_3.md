
# Riesgos e informe de cierre campusvision 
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
- **H4: Ubicación no reconocida (perfil A): no ejecutada como se planteó.** Se observó un hallazgo relacionado: en el Bloque 38 la app dijo que el resultado no era preciso cuando sí lo era (falso aviso de baja confianza). P3 sintió que la ubicación no era confiable aunque sí acertó.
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
 
### 7.4 Métricas y recomendaciones
 
| Métrica | Valor |
|---|---|
| Pruebas automáticas | 96 pruebas, 0 fallos |
| Cobertura de líneas (clases con pruebas) | 65 % a 96 % por clase |
| SUS promedio | 71,7 (perfil A) y 70,0 (perfil B), sobre 100 |
| Participantes en usabilidad | 3 del perfil A y 1 del perfil B |
| Hipótesis cumplidas | 2 de 5 (H1 y H5); H2 no se cumple; H3 y H4 no se evaluaron como se plantearon |
| Lotes de la app hechos (fase 0) | 12 de 12 |
| Lotes del backend hechos | 0 de 14 (10 pendientes, 4 diferidos) |
| Lotes de infraestructura hechos | 2 de 9 (1 en curso) |
 
