# Proyecto Integrador 2 — CampusVision
## Documento maestro — Sprint 1 
> Este documento recoge el contenido específico del proyecto para cada entregable solicitado en el documento maestro del Sprint 1.

---

## 1. Primera versión del Caso de Negocio

### 1.1 Descripción del Negocio

**Descripción del negocio:**
CampusVision es una iniciativa de investigación interuniversitaria que busca darle a las personas con discapacidad visual una forma confiable de orientarse dentro de espacios cerrados de un campus universitario. En lugar de depender del GPS tradicional, que pierde precisión dentro de edificios por la interferencia de paredes y techos, el proyecto usa el reconocimiento visual del entorno: a partir de una fotografía tomada con el celular, el sistema estima en qué parte del campus se encuentra la persona y traduce esa ubicación en una descripción sencilla y comprensible por audio (por ejemplo, el bloque o la zona en la que está).

**Misión y Visión**

| Elemento | Contenido |
| --- | --- |
| Misión | Proveer a las personas con discapacidad visual un sistema de geolocalización confiable que estime su ubicación exacta dentro del campus a partir de una simple imagen, devolviendo esa información en un formato auditivo, legible y comprensible. |
| Visión | Consolidarse como una plataforma base que trascienda un único campus, de forma que otras instituciones puedan reutilizar la arquitectura del proyecto para construir sus propios modelos de geolocalización, sirviendo como cimiento para futura investigación en accesibilidad y navegación inclusiva. |

---

### 1.2 Análisis del Mercado

**Investigación de mercado:**
El mercado global de tecnologías de asistencia para personas con discapacidad visual crece de forma acelerada, impulsado por la integración de inteligencia artificial e Internet de las Cosas. Este sector fue valorado en aproximadamente 6.11 mil millones de dólares a nivel global, con proyecciones de duplicar su tamaño en la próxima década debido al crecimiento demográfico de personas con afecciones visuales y al respaldo institucional del sector (Coherent Market Insights, 2024; Medi-Tech Insights, 2024). Dentro de este mercado, las soluciones de movilidad y orientación independiente en espacios cerrados representan un nicho de alta necesidad técnica y comercial, poco resuelto por las soluciones actuales.

**Segmentación del Mercado:**
La segmentación combina varias dimensiones:

- **Demográfica y geográfica:** personas con discapacidad visual que necesitan orientarse de forma autónoma dentro de espacios universitarios o complejos educativos cerrados, donde el GPS convencional pierde precisión.
- **Institucional:** universidades y centros de investigación interesados en adoptar o reutilizar la arquitectura y las herramientas de recolección de datos del proyecto para construir sus propios modelos de geolocalización, sin tener que construir el pipeline completo desde cero.
- **Psicográfica y conductual:** usuarios con una necesidad marcada de independencia espacial, que buscan resolver la pregunta inmediata de "¿dónde estoy?" mediante soluciones móviles compatibles de forma nativa con lectores de pantalla y de baja carga cognitiva.

**Clientes Objetivo**
El cliente final es la persona con discapacidad visual que busca moverse de forma autónoma dentro del campus universitario. Su necesidad principal no es evitar obstáculos inmediatos (para eso ya existen otras herramientas), sino resolver la pérdida de contexto espacial: saber en qué parte del edificio o del campus se encuentra en un momento dado.

---

### 1.3 Producto o Servicio

**Descripción del Producto / Servicio**
CampusVision es una aplicación móvil que, a partir de una fotografía del entorno, estima la ubicación del usuario dentro del campus y la comunica de forma auditiva. Detrás de la app hay un sistema de reconocimiento visual de lugares que compara la imagen capturada contra un mapa visual del campus construido previamente, devolviendo una interpretación semántica de la ubicación (por ejemplo, el bloque o la zona) en lugar de coordenadas GPS que en interiores suelen ser imprecisas.

**Propuesta de Valor**
Frente a soluciones existentes como Lazarillo o BlindSquare —que dependen del GPS tradicional y de la instalación física de beacons Bluetooth para funcionar en interiores— o Seeing AI, que describe el entorno pero no ofrece una noción estructurada de ubicación dentro de un mapa, CampusVision propone un mapa visual híbrido: combina el reconocimiento de características visuales estables del campus con coordenadas locales y metadatos semánticos, logrando una geolocalización de alta precisión en interiores sin necesidad de instalar hardware adicional en la infraestructura universitaria.

---

## 2. Diseño de Casos de Pruebas Funcionales

### Casos de Prueba
- **HU-002 (Registro de metadatos):**
> Dado que el investigador tiene una fotografía cargada y el catálogo de zonas/lugares del campus está disponible, cuando selecciona la zona, el lugar y   las coordenadas correspondientes y guarda, entonces el sistema asocia esos metadatos a la fotografía y la marca como lista para el pipeline de entrenamiento.
> Caso adicional: dado que el investigador registra o edita metadatos y
selecciona la zona "Biblioteca" (bloque32) o "Bloque 38" (bloque38),
cuando guarda, entonces el sistema persiste el valor textual correcto
("Biblioteca" o "bloque38") en el metadata, y una captura previa
guardada con el valor legado "bloque32" sigue abriéndose correctamente
en el editor sin perder su zona asignada.

- **HU-003 (Corrección de etiquetado):**

 >  Dado que el investigador visualiza el detalle de una captura y presiona
  "Editar", cuando modifica un campo (zona, piso, latitud, longitud o
  autor) con datos válidos y guarda, entonces el sistema actualiza
  únicamente el JSON de metadatos y el manifest, sin alterar el archivo
  JPEG físico, y muestra un mensaje de confirmación en pantalla.

 >  Caso adicional (validación): dado que el investigador ingresa un
  formato inválido de coordenadas o deja un campo obligatorio vacío,
  el sistema bloquea el guardado y resalta el campo específico con un
  mensaje de error inline, sin lanzar una excepción genérica.

- **HU-004 (Eliminación de imágenes incorrectas):**

> Dado que el investigador visualiza el detalle de una captura incorrecta,
cuando presiona eliminar y confirma, entonces el sistema borra el archivo
físico y el metadata, y actualiza el manifest únicamente tras el borrado
exitoso.

> Caso adicional (manejo de errores): 
> Dado que falla el borrado físico de una
captura entre varias seleccionadas, el manifest conserva ese ID y el sistema
lanza una excepción identificando la captura afectada, sin bloquear el
borrado de las demás.

- **HU-005 (Visualización de imágenes registradas):**

 > Dado que el investigador accede a la vista del dataset (`DatasetPage`),
  cuando filtra por zona (`CampusZone`), piso o rango de fechas de
  captura, entonces el sistema muestra en una cuadrícula (`CaptureGrid`)
  las fotografías que cumplen ese filtro, junto con sus metadatos
  asociados.

> Caso adicional (sin resultados): dado que el investigador aplica un
  filtro para el cual no existen fotografías registradas localmente,
  el sistema muestra el mensaje "No hay capturas para este filtro." en
  vez de una cuadrícula vacía sin explicación.

### Ejecución de Pruebas y Reporte de Errores
- Se cuenta con pruebas automatizadas (unitarias) para el módulo de captura:19 pruebas ejecutadas con `flutter test`, todas exitosas, sin regresiones, tras el fix de HU-002.

- Se cuenta con pruebas automatizadas (unitarias) para el módulo de captura:
  23 pruebas ejecutadas con `flutter test`, todas exitosas, sin regresiones
  tras el fix de HU-003 (edición de metadatos sin alterar el archivo físico).

- Se cuenta con pruebas automatizadas (unitarias) para el módulo de captura: 15 pruebas ejecutadas con `flutter test`, todas exitosas, sin regresiones
 tras el fix de HU-004 (incluye caso de fallo parcial en `deleteCaptures`).

- Se cuenta con pruebas automatizadas (unitarias) para el módulo de captura:
  23 pruebas ejecutadas con `flutter test`, todas exitosas, sin regresiones
  tras HU-003, HU-004 y HU-005.

### Conexión HU-CP-Errores

| Historia de Usuario | Caso de Prueba | Error/Hallazgo Detectado | Resolución |
|---|---|---|---|
| HU-002 (Registro de metadatos) | Selección de zona en formulario | El valor persistido de la zona no coincidía con su etiqueta visible ("bloque32" vs "Biblioteca"); catálogo con una sola opción sin alternativa real | Se corrigió la persistencia (ahora guarda "Biblioteca") y se amplió el catálogo con `bloque38`, manteniendo compatibilidad con el valor legado |
| HU-003 (Corrección de etiquetado) | Actualización exitosa de metadatos | La edición de metadatos reescribía el archivo JPEG físico (reencoding EXIF), contradiciendo el criterio de aceptación de no alterar la imagen | Se corrigió `updateCaptureMetadata` para que solo modifique el JSON y el manifest, sin tocar la imagen física |
| HU-004 (Eliminación de imágenes) | Eliminación exitosa de una imagen y sus metadatos | `deleteCaptures` actualizaba el manifest antes de borrar los archivos físicos, sin manejo de errores ni rollback — riesgo de archivos huérfanos ante fallo parcial | Se invirtió el orden (borrado físico primero, manifest después) y se agregó manejo de errores aislado por captura |
| HU-005 (Visualización de imágenes) | Consulta y filtrado de imágenes | `DatasetController` cargaba los bytes completos de todas las imágenes antes de renderizar la cuadrícula, generando un cuello de botella de rendimiento confirmado por auditoría | Se eliminó la carga eager; `CaptureGrid` ahora carga cada imagen bajo demanda con `Future` cacheado por captura |

Cada corrección fue validada mediante `dart analyze` (sin issues) y `flutter test` (sin regresiones), con pruebas unitarias añadidas específicamente para cubrir el escenario de error detectado.

---

## 3. Calidad del Software

### Estándares de nombramiento
El proyecto sigue las convenciones oficiales de nombramiento del lenguaje Dart (Effective Dart), reforzadas mediante el paquete `flutter_lints`, incluido como dependencia de desarrollo del proyecto.

`[contenido acá]` — Redacción formal de la justificación del estándar elegido para la Wiki (más allá de la configuración técnica ya aplicada).

### Análisis estático de código
El proyecto usa `flutter_lints` (basado en las reglas oficiales de Flutter) como herramienta de análisis estático, ejecutada mediante `dart analyze` y `flutter analyze`. La configuración (`analysis_options.yaml`) activa modo estricto:

- `strict-casts`, `strict-inference` y `strict-raw-types` habilitados.
- Reglas adicionales como `always_declare_return_types`, `avoid_dynamic_calls`, `prefer_final_locals` y `unawaited_futures`.

A la fecha, tanto `dart analyze` como `flutter analyze` no reportan ningún problema sobre el código actual.

`[contenido acá]` — Justificación redactada en la Wiki sobre por qué se eligió esta configuración específica.

### Extras
**Estrategia de branching:** actualmente el equipo trabaja con una rama estable (`devops`, que concentra el código integrado) y ramas de trabajo por historia de usuario (por ejemplo, `HU-002`), que se fusionan de vuelta a `devops` una vez validadas. No corresponde de forma estricta a GitFlow ni a GitHub Flow formal; es un esquema simplificado basado en ramas por historia de usuario.

`[contenido acá]` — Documentación formal de la estrategia de branching en la Wiki, con su justificación.

`[contenido acá]` — Pipeline de integración continua (CI/CD). A la fecha no se ha configurado ninguno en el repositorio.

`[contenido acá]` — Herramientas de análisis de seguridad y vulnerabilidades.

---

## 4. Desarrollo de código (MVP Sprint 1)

### Cumplimiento Funcional
- **HU-002 (Registro de metadatos) se implementó con alcance reducido:** se
  reemplazó el campo libre de bloque/zona por un catálogo controlado
  (`CampusZone`), inicialmente con una única entrada (Biblioteca —
  Bloque 32). Se excluyó del alcance de este sprint la validación de
  coordenadas contra los límites geográficos del campus.

  Corrección posterior: se detectó que el valor persistido de la zona
  no coincidía con su etiqueta visible ("bloque32" vs "Biblioteca"),
  y que el catálogo tenía una sola opción sin posibilidad real de
  selección alternativa. Se corrigió la persistencia (ahora guarda
  "Biblioteca") y se amplió el catálogo con una segunda zona,
  `bloque38`, manteniendo compatibilidad con capturas ya existentes
  bajo el valor legado "bloque32".

- **HU-003 (Corrección de etiquetado):** se implementó con adaptación al stack
  real: la edición de metadatos ocurre en la app Flutter sobre el JSON
  local (zona, piso, latitud, longitud, autor, estado), sin backend ni
  concepto de autenticación/roles (herramienta local de un solo usuario).

  Corrección durante la auditoría: la implementación inicial reescribía
  el archivo JPEG físico para actualizar EXIF en cada edición de
  metadatos, contradiciendo el criterio de aceptación original. Se
  corrigió `updateCaptureMetadata` para que solo modifique el JSON y el
  manifest, dejando la imagen física completamente intacta.

- **HU-004 (Eliminación de imágenes incorrectas):** la funcionalidad de borrado ya existía end-to-end (repositorio, dominio, caso de uso, controlador, UI).
El alcance real de este sprint fue un fix de manejo de errores en `deleteCaptures`: antes se actualizaba el manifest antes de borrar los archivos físicos, sin rollback, arriesgando archivos huérfanos en disco. Se invirtió el orden (borrado físico primero, manifest después) y se agregó manejo de fallos aislado por captura. 

- **HU-005 (Visualización de imágenes registradas):** se implementó con
  adaptación al stack real: consulta y filtrado ocurren completamente en
  el dispositivo sobre el manifest local, sin backend ni endpoint
  paginado. Se agregó el campo `floor` (piso) al modelo de metadatos,
  formularios de captura/edición, filtro y vista de detalle.

  Fix de rendimiento priorizado en este sprint: `DatasetController`
  cargaba los bytes completos de todas las imágenes antes de renderizar
  la cuadrícula, generando un cuello de botella confirmado por auditoría.
  Se eliminó la carga eager y `CaptureGrid` ahora carga cada imagen bajo
  demanda, con un `Future` cacheado por captura.

### Gestión Técnica del Desarrollo
- El repositorio usa Git como herramienta de control de versiones, con ramas separadas por historia de usuario y fusión mediante pull request hacia la rama estable del proyecto. El código fuente de la aplicación (Flutter/Dart) se encuentra completo en el repositorio, con pruebas automatizadas asociadas al módulo de captura.

## 5. Referencias

Coherent Market Insights. (2024). Assistive technologies for visually impaired market forecast.

Lazarillo. (s.f.). Lazarillo: Navegación inclusiva y mapas digitales. Recuperado de la plataforma oficial.

Medi-Tech Insights. (2024). Vision impairment devices market size, share, trends and forecast.

Microsoft. (2026). Seeing AI [Aplicación móvil]. Google Play Store.