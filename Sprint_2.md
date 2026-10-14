# Protocolo de Pruebas de Usabilidad 

## 1. Proyecto y objetivo principal

**Nombre del proyecto:** CampusVision, sistema de geolocalización visual para personas con discapacidad visual en el campus de EAFIT (iniciativa interuniversitaria).

**Objetivo principal:** evaluar la usabilidad del MVP de CampusVision, tanto la consulta "¿dónde estoy?" como la herramienta de recolección de datos, para garantizar una experiencia eficaz, eficiente y satisfactoria para sus dos tipos de usuario final.

La prueba solo se planea en el Sprint 2; su ejecución corresponde al Sprint 3.

## 2. Alcance de la prueba

Se evalúan los dos módulos del MVP definido en el Sprint 0, limitado a dos lugares del campus: Biblioteca y Bloque 38.

| Módulo | Usuario | Qué se evalúa | Base documental |
| --- | --- | --- | --- |
| Consulta "¿dónde estoy?" | Persona con discapacidad visual | Activar la cámara, capturar una foto, recibir la ubicación por audio, repetir la captura si la imagen no es válida, navegar con lector de pantalla | Sprint 0: RF01, RF03, RF04, RF06, RF07 |
| Recolección del dataset (APK) | Recolector de datos | Capturar imágenes, registrar y corregir metadatos, eliminar capturas, visualizar y filtrar el dataset | Sprint 1: HU-001 a HU-005 |

**Fuera de alcance:** panel institucional y rol de investigador/administrador.

**Condición:** las tareas se ajustarán a las funcionalidades efectivamente entregadas en el MVP al inicio del Sprint 3.

## 3. Muestra

Se proponen 6 participantes en dos perfiles, con mayor peso en el usuario principal.

| Perfil | Cantidad | Criterios de inclusión | Justificación |
| --- | --- | --- | --- |
| A. Persona con discapacidad visual | 4 | Al menos 2 con ceguera total y 2 con baja visión; usuario habitual de Android con TalkBack; sin uso previo de CampusVision; mayor de edad | Actor principal; según el modelo de Nielsen (2000), 4 usuarios detectan cerca del 75 % de los problemas de usabilidad |
| B. Recolector de datos | 2 | Estudiante de EAFIT ajeno al equipo; sin uso previo de la APK; usuario habitual de Android | Actor secundario; flujo más acotado y de menor criticidad |

**Reclutamiento:** perfil A a través del cliente o de una entidad de EAFIT; perfil B entre estudiantes del campus.

## 4. Logística de la prueba

Prueba presencial y moderada: cada participante ejecuta las tareas en los lugares reales del campus, con la aplicación en un celular Android.

- **Lugar:** campus EAFIT — Biblioteca y Bloque 38.
- **Fecha:** por definir (Sprint 3).
- **Duración:** por definir.

### Personas y roles

| Rol | Responsable | Cantidad | Responsabilidad |
| --- | --- | --- | --- |
| Moderador principal | Integrante del equipo | 1 | Contextualiza al participante, lee las tareas y aplica las preguntas; no da pistas sobre la interfaz |
| Acompañante de seguridad | Integrante del equipo | 1 | Guía al participante del perfil A entre puntos del campus; no interviene en la tarea |
| Observadores | Integrantes del equipo | 2 | Registran errores, dudas y comentarios en voz alta del participante |
| Responsable de registro | Integrante del equipo | 1 | Inicia y detiene la grabación de pantalla; marca inicio y fin de cada tarea para medir tiempos |
| Técnico | Integrante del equipo | 1 | Prepara el dispositivo, instala la APK, verifica TalkBack y respalda las grabaciones |
| Product Owner | PO | 1 | Observa y valida que las tareas reflejen objetivos reales del usuario |
| Profesores | Profesores del curso | 2 | Observadores evaluadores |
| Participantes | Perfiles A y B | 6 | Ejecutan las tareas y responden las preguntas |

### Equipos

- Celular Android (cualquier modelo) con la APK de CampusVision instalada.
- Grabación de pantalla activa durante toda la sesión; los tiempos por tarea se miden sobre la grabación.
- TalkBack habilitado para el perfil A (requisito no funcional de accesibilidad del Sprint 0).
- Consentimiento informado en documento accesible.
- Cuestionario SUS en formato escrito.

## 5. Consideraciones de accesibilidad y seguridad

- **Consentimiento informado:** documento digital accesible, compatible con lector de pantalla; incluye la autorización de la grabación de pantalla.
- **Cuestionario SUS escrito:** para el perfil A debe entregarse como formulario digital accesible con TalkBack.
- **Moderación:** el moderador solo repite instrucciones; no explica la interfaz ni sugiere gestos.
- **Desplazamiento:** el acompañante garantiza un recorrido seguro entre puntos; la prueba no evalúa evasión de obstáculos.
- **Retribución:** no se entrega incentivo.
- **Pausas:** el participante puede pausar o abandonar la sesión en cualquier momento.

## 6. Flujo de actividades de una sesión

1. **Adecuación del equipo:** cargar el celular, verificar la APK, activar TalkBack (perfil A) y probar la grabación de pantalla.
2. **Contextualización del usuario:**
   - Propósito del estudio: se evalúa la aplicación, no a la persona.
   - Instrucciones generales y solicitud de pensar en voz alta.
3. **Firma del consentimiento informado** en documento accesible.
4. **Preguntas previas** de cada hipótesis.
5. **Ejecución de tareas:**
   - Perfil A: consultas "¿dónde estoy?" en la Biblioteca y el Bloque 38.
   - Perfil B: tareas de recolección y gestión del dataset.
6. **Preguntas posteriores** a cada tarea.
7. **Cuestionario SUS** escrito.
8. **Agradecimiento y cierre;** detener la grabación y respaldar los archivos.

## 7. Hipótesis, tareas y preguntas

**Estado:** 5 de 5 hipótesis definidas. Cada hipótesis tiene una tarea y al menos una pregunta antes o después.

### Hipótesis #1: Reconocimiento de ubicación en el campus mediante captura fotográfica

- **Perfil:** A (discapacidad visual).
- **Hipótesis:** si el usuario toma una fotografía hacia el frente utilizando la cámara de la aplicación y el sistema procesa la imagen contra la base de datos de referencia (usando el servicio de embeddings y el filtro de Kalman), entonces la aplicación identificará y anunciará mediante retroalimentación de voz (TalkBack) en qué bloque específico de la universidad se encuentra el usuario, con un tiempo de procesamiento menor a 3 segundos.
- **Preguntas previas:** ¿Con qué frecuencia utiliza la cámara de su dispositivo para reconocer objetos o lugares en su entorno?
- **Tarea:**
  - Escenario: usted se encuentra en el campus de la Universidad EAFIT, se detiene en un punto específico, pero no está seguro de qué bloque tiene al frente y necesita saberlo para ubicarse.
  - Instrucción: abra la aplicación, apunte la cámara hacia el frente, capture la fotografía mediante un gesto y escuche el resultado de voz que le indicará en qué bloque se encuentra.
- **Preguntas posteriores:** ¿La confirmación de voz sobre el bloque en el que se encuentra fue clara y precisa? ¿Sintió que el tiempo que tardó la aplicación en darle la respuesta fue adecuado para su ritmo de caminata?
- **Criterios de evaluación:** 3 de 4 usuarios completan la tarea exitosamente; tiempo de respuesta del motor de estimación híbrida < 3 segundos; margen de error en la identificación del bloque < 10 %; nivel de satisfacción de 4 sobre 5.

### Hipótesis #2: Navegación e ingreso de destino mediante gestos accesibles y entrada de voz

- **Perfil:** A (discapacidad visual).
- **Hipótesis:** si implementamos una interfaz de usuario simplificada con etiquetas semánticas para lectores de pantalla (TalkBack) que responda a gestos estándar de "deslizamiento" y "doble toque", e integramos soporte para el teclado nativo de dictado por voz, entonces el usuario podrá ingresar, navegar por el menú e iniciar una ruta hacia un bloque o lugar común de la universidad de manera totalmente autónoma en menos de 45 segundos.
- **Preguntas previas:** ¿Con qué frecuencia utiliza la exploración táctil (deslizar para escuchar opciones) frente a los comandos de voz nativos para ingresar texto en su dispositivo móvil?
- **Tarea:**
  - Escenario: usted acaba de abrir la aplicación y necesita dirigirse al Bloque 38 de la Universidad EAFIT.
  - Instrucción: utilizando los gestos de su lector de pantalla, navegue por el menú principal, busque el campo de destino y confirme su selección para iniciar el recorrido.
- **Preguntas posteriores:** ¿La lectura en voz alta de los botones del menú fue lo suficientemente descriptiva para orientarlo? ¿Encontró alguna interrupción o retraso al usar los gestos de TalkBack?
- **Criterios de evaluación:** 3 de 4 completan la tarea sin ninguna intervención de un guía vidente; tiempo promedio de selección del destino < 45 segundos; 0 bloqueos por fallos de accesibilidad en los botones; satisfacción subjetiva de usabilidad de 4 sobre 5.

### Hipótesis #3: Registro de una captura con metadatos mediante catálogo controlado

- **Perfil:** B (recolector de datos).
- **Hipótesis:** si la zona se selecciona desde un catálogo controlado (Biblioteca, Bloque 38) y, cuando falta un dato obligatorio o es inválido, la aplicación impide guardar y muestra el error debajo del campo afectado, entonces el recolector registrará sin ayuda una captura con metadatos completos y correctos en menos de 60 segundos, y la encontrará en el dataset mediante el filtro de zona.
- **Preguntas previas:** ¿Ha etiquetado antes fotografías o datos para un proyecto? ¿Cómo registraría usted el lugar donde tomó una foto dentro del campus?
- **Tarea:**
  - Escenario: usted apoya la construcción del dataset de CampusVision y se encuentra frente a la entrada de la Biblioteca.
  - Instrucción: tome una fotografía de la entrada, registre la zona y el piso donde se encuentra, guarde la captura y verifique que aparezca en el dataset filtrando por Biblioteca.
- **Preguntas posteriores:** ¿Fue claro qué datos debía completar antes de guardar? En una escala de 1 a 5, ¿qué tan fácil le resultó registrar y encontrar la captura?
- **Criterios de evaluación:** 2 de 2 usuarios completan la tarea sin intervención del moderador; 0 capturas guardadas con zona o piso incorrectos; tiempo desde abrir la cámara hasta guardar < 60 segundos; facilidad percibida ≥ 4 sobre 5.

### Hipótesis #4: Recuperación ante una fotografía no válida

- **Perfil:** A (discapacidad visual).
- **Hipótesis:** si la aplicación detecta una fotografía borrosa, oscura o mal encuadrada y lo informa por voz con una instrucción concreta para repetirla, entonces el usuario capturará una nueva fotografía válida sin ayuda en menos de 20 segundos.
- **Preguntas previas:** ¿Cómo sabe hoy, al usar la cámara de su celular, si una fotografía salió bien?
- **Tarea:**
  - Escenario: usted toma una fotografía para saber dónde está, pero la cámara quedó parcialmente tapada.
  - Instrucción: cubra parcialmente la cámara con la mano y capture una fotografía; luego siga las indicaciones de voz de la aplicación hasta obtener su ubicación.
- **Preguntas posteriores:** ¿Entendió por qué la aplicación le pidió repetir la fotografía? En una escala de 1 a 5, ¿qué tan clara fue la instrucción para corregirla?
- **Criterios de evaluación:** 3 de 4 usuarios obtienen una captura válida sin intervención del moderador; tiempo desde el aviso de voz hasta la nueva captura válida < 20 segundos; máximo 2 reintentos por usuario; claridad percibida ≥ 4 sobre 5.

### Hipótesis #5: Comunicación de una ubicación no reconocida

- **Perfil:** A (discapacidad visual).
- **Hipótesis:** si la aplicación no logra reconocer la ubicación (fuera de las zonas entrenadas o sin conexión) y lo comunica por voz con un mensaje explícito y una acción sugerida, entonces el usuario entenderá que no obtuvo una ubicación y no actuará con base en un resultado erróneo.
- **Preguntas previas:** Cuando una aplicación no puede darle una respuesta, ¿qué espera que le diga?
- **Tarea:**
  - Escenario: usted se encuentra en un punto del campus que no corresponde a la Biblioteca ni al Bloque 38 y quiere saber dónde está.
  - Instrucción: abra la aplicación, capture una fotografía hacia el frente y, al escuchar el resultado, diga en voz alta dónde cree que se encuentra.
- **Preguntas posteriores:** ¿Qué le comunicó la aplicación? En una escala de 1 a 5, ¿qué tanta confianza le genera la aplicación cuando no puede ubicarlo?
- **Criterios de evaluación:** 4 de 4 usuarios reconocen que la aplicación no determinó su ubicación; 0 usuarios afirman una ubicación incorrecta a partir del mensaje; confianza percibida ≥ 4 sobre 5.

## 8. Cuestionario SUS (System Usability Scale)

Se aplica por escrito a ambos perfiles al final de la sesión. Cada afirmación se califica de 1 (totalmente en desacuerdo) a 5 (totalmente de acuerdo).

1. Me gustaría usar esta aplicación con frecuencia.
2. Encontré la aplicación innecesariamente compleja. (Inversa)
3. Consideré que la aplicación era fácil de usar.
4. Necesité ayuda de alguien para usar la aplicación. (Inversa)
5. Las funciones de la aplicación estaban bien integradas.
6. Me pareció que la aplicación tenía demasiada inconsistencia. (Inversa)
7. Aprendí a usar la aplicación rápidamente.
8. Encontré la aplicación engorrosa de usar. (Inversa)
9. Me sentí seguro usando la aplicación.
10. Necesité aprender muchas cosas nuevas antes de poder usar la aplicación. (Inversa)

**Cálculo:** a los ítems impares se les resta 1; los pares se restan de 5; la suma se multiplica por 2,5.

```latex
SUS = 2.5 \times \left[ \sum_{i \in impares} (x_i - 1) + \sum_{i \in pares} (5 - x_i) \right]
```

**Criterio:** puntaje promedio ≥ 68 sobre 100, valor de referencia de una usabilidad aceptable. El SUS no es un porcentaje.

# Pruebas Automáticas de Software:

## HU-02 (Usuario final: Inicio, Ubicarme e Ir a un lugar)

**Responsable:** Miguel Ángel García
**Herramientas:** Kotlin 2.0.21 · JUnit 4.13.2 · Gradle 8.7 (tarea `testDebugUnitTest`) · AGP 8.5.2 · JDK 17

### 1. Estrategia

Las pruebas de HU-02 son **unitarias en JVM**: corren en el computador, sin emulador ni celular. Se escogió esa forma porque la lógica de HU-02 que ya está separada de Android (búsqueda de lugares por voz, interpretación de comandos y del "sí/no", parámetros del escaneo) es código puro. Así cada regla se comprueba rápido y de forma repetible.

Cada funcionalidad tiene al menos un caso de camino feliz y uno de flujo alternativo (entrada inválida, vacía, ambigua o con error). Las pruebas **complementan** las manuales: lo que depende de personas, de TalkBack o del dispositivo se valida con el protocolo de usabilidad.

#### Tabla de estrategia

| Funcionalidad | Tipo de prueba | Justificación |
|---|---|---|
| **Búsqueda del destino por voz** (`BuscarLugares.mejores`): encuentra el lugar aunque la persona use muletillas, tildes o un error del reconocimiento de voz | Unitarias, con casos de escenario (frases completas como "quiero ir a la biblioteca") | Es un algoritmo puro con reglas numéricas (umbral 0,70, empate a 0,04, máximo 3 opciones). Una prueba unitaria fija cada regla y sus límites. Las frases reales verifican lo que la persona usuaria dice de verdad. Es la pieza que decide a dónde se guía a una persona ciega, así que un error aquí tiene consecuencias directas |
| **Buscador de la lista de lugares** (`BuscarLugares.filtrar`) | Unitarias | Es la alternativa táctil a la voz. Se comprueba que cada palabra escrita debe aparecer, que se normalizan tildes y la "ñ", que se conserva el orden y que no hay resultados cuando no corresponde |
| **Confirmación por voz "sí / no"** (`InterpretarRespuesta`) | Unitarias | Decide si se confirma o se rechaza un destino. Son casos cerrados: sí, no, contradictorio, vacío. Un falso "sí" llevaría a la persona a un lugar equivocado |
| **Comandos de Inicio "uno" y "dos"** (`ComandoParser`) | Unitarias | Es la entrada principal por voz de la app. Se prueban los sinónimos, los comandos ambiguos y que "uno" y "dos" sean palabras completas |
| **Parámetros y estado del escaneo 360°** (`EscaneoConfig`, `EscaneoUiState`) | Unitarias (de configuración y criterios de aceptación) | Fijan el criterio de ARCHITECTURE_front.md §2.1: 5 fotos, una cada 72°, y los mensajes de error que se leen en voz alta. Si alguien cambia un valor, el test obliga a actualizar también la documentación |
| **Estado y textos hablados de Inicio y Destino** | Unitarias | Comprueban el estado inicial de la pantalla y que la frase de bienvenida enseñe los mismos comandos que el parser entiende ("uno", "dos"). Evitan que la instrucción hablada y la lógica se desincronicen |
| **Lugares simulados** (`LugaresRepositoryStub`) | Unitarias de contrato | Alimentan la lista y la búsqueda por voz. Se exige que tengan alias, coordenadas válidas, ids únicos y al menos un lugar por categoría con chip. Cuando exista el backend real (`GET /places`), la misma batería sirve para validarlo |
| **Servicios simulados** (`BackendHealthStub`, `EscaneoBackendStub`) | Unitarias | Documentan cómo se comportan los stubs de los que depende HU-02, para que un cambio de contrato se note. **No validan el backend real** |

### 2. Cobertura: camino feliz y flujo alternativo

| Funcionalidad | Camino feliz | Flujo alternativo |
|---|---|---|
| Búsqueda por voz | `frase_natural_con_muletillas_encuentra_la_biblioteca` | `tolera_un_error_de_reconocimiento_de_voz`, `un_lugar_inexistente_no_devuelve_coincidencias`, `el_empate_se_limita_a_tres_opciones_aunque_haya_mas`, `una_consulta_vacia_o_con_solo_espacios_no_devuelve_nada` |
| Buscador de la lista | `filtrar_acepta_una_parte_del_nombre` | `filtrar_sin_resultados_devuelve_lista_vacia`, `filtrar_con_texto_vacio_devuelve_toda_la_lista` |
| Sí / No | `reconoce_las_palabras_de_afirmacion`, `reconoce_las_palabras_de_negacion` | `una_respuesta_contradictoria_no_es_ni_si_ni_no`, `las_hipotesis_unidas_del_reconocedor_con_si_y_no_no_se_asumen` |
| Comandos de Inicio | `uno_y_1_significan_ubicarme`, `dos_y_2_significan_ir_a_un_lugar` | `un_comando_ambiguo_no_se_interpreta`, `una_frase_sin_relacion_o_vacia_no_se_interpreta` |
| Parámetros del escaneo | `la_vuelta_se_reparte_en_cinco_fotos_de_72_grados` | `cada_error_tiene_su_mensaje_para_leer_en_voz_alta`, `los_mensajes_de_error_no_se_repiten` |
| Estado y textos | `la_bienvenida_de_inicio_ensena_los_dos_comandos` | `los_comandos_que_la_bienvenida_pide_decir_son_los_que_el_parser_entiende` |
| Lugares simulados | `devuelve_la_lista_de_lugares_de_prueba` | `cada_lugar_tiene_nombre_alias_y_coordenadas_validas`, `las_categorias_destacadas_y_las_otras_cubren_todo_sin_repetirse` |

### 3. Resultados de la ejecución

Ejecución del 14 de octubre de 2026, con el comando:

```bash
./gradlew :app:testDebugUnitTest --tests "com.example.myapplication.hu02.*"
```

Resultado: **BUILD SUCCESSFUL**. Se ejecutaron **62 pruebas, 0 fallos, 0 omitidas, con una tasa de éxito del 100 %**.

### Resumen del informe (`index.html`)

| Tests | Failures | Ignored | Duration | Success rate |
|---|---|---|---|---|
| 62 | 0 | 0 | 7.009s | 100% |

### Paquete

| Package | Tests | Failures | Ignored | Duration | Success rate |
|---|---|---|---|---|---|
| com.example.myapplication.hu02 | 62 | 0 | 0 | 7.009s | 100% |

### Clases

| Class | Tests | Failures | Ignored | Duration | Success rate |
|---|---|---|---|---|---|
| com.example.myapplication.hu02.BuscarLugaresTest | 22 | 0 | 0 | 0.159s | 100% |
| com.example.myapplication.hu02.ComandoParserTest | 7 | 0 | 0 | 0.006s | 100% |
| com.example.myapplication.hu02.DestinoEstadoYTextosTest | 7 | 0 | 0 | 0.013s | 100% |
| com.example.myapplication.hu02.EscaneoConfigYEstadoTest | 9 | 0 | 0 | 0.011s | 100% |
| com.example.myapplication.hu02.InterpretarRespuestaTest | 7 | 0 | 0 | 0.005s | 100% |
| com.example.myapplication.hu02.LugaresRepositoryStubTest | 7 | 0 | 0 | 1.727s | 100% |
| com.example.myapplication.hu02.ServiciosSimuladosTest | 3 | 0 | 0 | 5.088s | 100% |
| **Total** | **62** | **0** | **0** | **7.009s** | **100%** |

## Referencias

- Brooke, J. (1996). SUS: A "quick and dirty" usability scale. En *Usability Evaluation in Industry* (pp. 189–194). Taylor & Francis.
- Nielsen, J. (2000). *Why you only need to test with 5 users*. Nielsen Norman Group.
