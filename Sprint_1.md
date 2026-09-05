<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Proyecto Integrador 2 — CampusVision</h1>
<h2>Documento maestro — Sprint 1 (contenido del equipo)</h2>
<blockquote>
<p>Este documento recoge el contenido específico del proyecto para cada entregable solicitado en el documento maestro del Sprint 1.</p>
</blockquote>
<hr>
<h2>1. Primera versión del Caso de Negocio</h2>
<h3>1.1 Descripción del Negocio</h3>
<p><strong>Descripción del negocio</strong>
CampusVision es una iniciativa de investigación interuniversitaria que busca darle a las personas con discapacidad visual una forma confiable de orientarse dentro de espacios cerrados de un campus universitario. En lugar de depender del GPS tradicional, que pierde precisión dentro de edificios por la interferencia de paredes y techos, el proyecto usa el reconocimiento visual del entorno: a partir de una fotografía tomada con el celular, el sistema estima en qué parte del campus se encuentra la persona y traduce esa ubicación en una descripción sencilla y comprensible por audio (por ejemplo, el bloque o la zona en la que está).</p>
<p><strong>Misión y Visión</strong></p>

Elemento | Contenido
-- | --
Misión | Proveer a las personas con discapacidad visual un sistema de geolocalización confiable que estime su ubicación exacta dentro del campus a partir de una simple imagen, devolviendo esa información en un formato auditivo, legible y comprensible.
Visión | Consolidarse como una plataforma base que trascienda un único campus, de forma que otras instituciones puedan reutilizar la arquitectura del proyecto para construir sus propios modelos de geolocalización, sirviendo como cimiento para futura investigación en accesibilidad y navegación inclusiva.


<hr>
<h3>1.2 Análisis del Mercado</h3>
<p><strong>Investigación de mercado</strong>
El mercado global de tecnologías de asistencia para personas con discapacidad visual crece de forma acelerada, impulsado por la integración de inteligencia artificial e Internet de las Cosas. Este sector fue valorado en aproximadamente 6.11 mil millones de dólares a nivel global, con proyecciones de duplicar su tamaño en la próxima década debido al crecimiento demográfico de personas con afecciones visuales y al respaldo institucional del sector (Coherent Market Insights, 2024; Medi-Tech Insights, 2024). Dentro de este mercado, las soluciones de movilidad y orientación independiente en espacios cerrados representan un nicho de alta necesidad técnica y comercial, poco resuelto por las soluciones actuales.</p>
<p><strong>Segmentación del Mercado</strong>
La segmentación combina varias dimensiones:</p>
<ul>
<li><strong>Demográfica y geográfica:</strong> personas con discapacidad visual que necesitan orientarse de forma autónoma dentro de espacios universitarios o complejos educativos cerrados, donde el GPS convencional pierde precisión.</li>
<li><strong>Institucional:</strong> universidades y centros de investigación interesados en adoptar o reutilizar la arquitectura y las herramientas de recolección de datos del proyecto para construir sus propios modelos de geolocalización, sin tener que construir el pipeline completo desde cero.</li>
<li><strong>Psicográfica y conductual:</strong> usuarios con una necesidad marcada de independencia espacial, que buscan resolver la pregunta inmediata de "¿dónde estoy?" mediante soluciones móviles compatibles de forma nativa con lectores de pantalla y de baja carga cognitiva.</li>
</ul>
<p><strong>Clientes Objetivo</strong>
El cliente final es la persona con discapacidad visual que busca moverse de forma autónoma dentro del campus universitario. Su necesidad principal no es evitar obstáculos inmediatos (para eso ya existen otras herramientas), sino resolver la pérdida de contexto espacial: saber en qué parte del edificio o del campus se encuentra en un momento dado.</p>
<hr>
<h3>1.3 Producto o Servicio</h3>
<p><strong>Descripción del Producto / Servicio</strong>
CampusVision es una aplicación móvil que, a partir de una fotografía del entorno, estima la ubicación del usuario dentro del campus y la comunica de forma auditiva. Detrás de la app hay un sistema de reconocimiento visual de lugares que compara la imagen capturada contra un mapa visual del campus construido previamente, devolviendo una interpretación semántica de la ubicación (por ejemplo, el bloque o la zona) en lugar de coordenadas GPS que en interiores suelen ser imprecisas.</p>
<p><strong>Propuesta de Valor</strong>
Frente a soluciones existentes como Lazarillo o BlindSquare —que dependen del GPS tradicional y de la instalación física de beacons Bluetooth para funcionar en interiores— o Seeing AI, que describe el entorno pero no ofrece una noción estructurada de ubicación dentro de un mapa, CampusVision propone un mapa visual híbrido: combina el reconocimiento de características visuales estables del campus con coordenadas locales y metadatos semánticos, logrando una geolocalización de alta precisión en interiores sin necesidad de instalar hardware adicional en la infraestructura universitaria.</p>
<hr>
<h2>2. Diseño de Casos de Pruebas Funcionales</h2>
<p><strong>Casos de Prueba</strong>
Actualmente contamos con criterios de aceptación redactados para HU-002 (Registro de metadatos), con alcance reducido para este sprint (se excluyó el escenario de rechazo de zona/coordenadas inválidas por el tiempo disponible):</p>
<blockquote>
<p>Dado que el investigador tiene una fotografía cargada y el catálogo de zonas/lugares del campus está disponible, cuando selecciona la zona, el lugar y las coordenadas correspondientes y guarda, entonces el sistema asocia esos metadatos a la fotografía y la marca como lista para el pipeline de entrenamiento.</p>
</blockquote>
<p><code>[contenido acá]</code> — Casos de prueba (CP) funcionales formalmente redactados y cargados en la herramienta de gestión de proyectos para HU-002, HU-003, HU-004 y HU-005.</p>
<p><strong>Ejecución de Pruebas y Reporte de Errores</strong>
Se cuenta con pruebas automatizadas (unitarias) para el módulo de captura: 14 pruebas ejecutadas con <code>flutter test</code>, todas exitosas, sin regresiones tras el cambio de HU-002. Esto corresponde a evidencia de calidad técnica del código, no a la ejecución formal de los casos de prueba funcionales manuales que pide este entregable.</p>
<p><code>[contenido acá]</code> — Evidencia de ejecución de pruebas funcionales manuales (no automatizadas) y reporte de errores encontrados, registrados como bugs en la herramienta de gestión de proyectos.</p>
<p><strong>Conexión HU-CP-Errores</strong>
<code>[contenido acá]</code> — Evidencia de la trazabilidad entre cada historia de usuario, sus casos de prueba asociados y los errores reportados.</p>
<hr>
<h2>3. Calidad del Software</h2>
<h3>Estándares de nombramiento</h3>
<p>El proyecto sigue las convenciones oficiales de nombramiento del lenguaje Dart (Effective Dart), reforzadas mediante el paquete <code>flutter_lints</code>, incluido como dependencia de desarrollo del proyecto.</p>
<p><code>[contenido acá]</code> — Redacción formal de la justificación del estándar elegido para la Wiki (más allá de la configuración técnica ya aplicada).</p>
<h3>Análisis estático de código</h3>
<p>El proyecto usa <code>flutter_lints</code> (basado en las reglas oficiales de Flutter) como herramienta de análisis estático, ejecutada mediante <code>dart analyze</code> y <code>flutter analyze</code>. La configuración (<code>analysis_options.yaml</code>) activa modo estricto:</p>
<ul>
<li><code>strict-casts</code>, <code>strict-inference</code> y <code>strict-raw-types</code> habilitados.</li>
<li>Reglas adicionales como <code>always_declare_return_types</code>, <code>avoid_dynamic_calls</code>, <code>prefer_final_locals</code> y <code>unawaited_futures</code>.</li>
</ul>
<p>A la fecha, tanto <code>dart analyze</code> como <code>flutter analyze</code> no reportan ningún problema sobre el código actual.</p>
<p><code>[contenido acá]</code> — Justificación redactada en la Wiki sobre por qué se eligió esta configuración específica.</p>
<h3>Extras</h3>
<p><strong>Estrategia de branching:</strong> actualmente el equipo trabaja con una rama estable (<code>devops</code>, que concentra el código integrado) y ramas de trabajo por historia de usuario (por ejemplo, <code>HU-002</code>), que se fusionan de vuelta a <code>devops</code> una vez validadas. No corresponde de forma estricta a GitFlow ni a GitHub Flow formal; es un esquema simplificado basado en ramas por historia de usuario.</p>
<p><code>[contenido acá]</code> — Documentación formal de la estrategia de branching en la Wiki, con su justificación.</p>
<p><code>[contenido acá]</code> — Pipeline de integración continua (CI/CD). A la fecha no se ha configurado ninguno en el repositorio.</p>
<p><code>[contenido acá]</code> — Herramientas de análisis de seguridad y vulnerabilidades.</p>
<hr>
<h2>4. Desarrollo de código (MVP Sprint 1)</h2>
<p><strong>Cumplimiento Funcional</strong>
HU-002 (Registro de metadatos) se implementó con alcance reducido: se reemplazó el campo libre de bloque/zona por un catálogo controlado (<code>CampusZone</code>, con una única entrada para la Biblioteca — Bloque 32), aplicado tanto en el formulario de captura como en el editor de metadatos. Se excluyó del alcance de este sprint la validación de coordenadas contra los límites geográficos del campus.</p>
<p><code>[contenido acá]</code> — Estado de implementación de HU-003, HU-004 y HU-005 dentro de este sprint.</p>
<p><strong>Gestión Técnica del Desarrollo</strong>
El repositorio usa Git como herramienta de control de versiones, con ramas separadas por historia de usuario y fusión mediante pull request hacia la rama estable del proyecto. El código fuente de la aplicación (Flutter/Dart) se encuentra completo en el repositorio, con pruebas automatizadas asociadas al módulo de captura.</p>
</body>
</html>