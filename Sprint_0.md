# Sprint 0

## Índice

1. [Definición del Producto](#1-definición-del-producto)
   1. [Sección 1. Generalidades del Proyecto](#11-sección-1-generalidades-del-proyecto)
      1. [Descripción del problema y su solución software](#111-descripción-del-problema-y-su-solución-software)
      2. [Personas y roles del proyecto](#112-personas-y-roles-del-proyecto)
      3. [Público objetivo y contexto](#113-público-objetivo-y-contexto)
      4. [Descripción del proceso de interacción](#114-descripción-del-proceso-de-interacción)
      5. [Glosario de términos](#115-glosario-de-términos)
      6. [Mapa de sentimientos](#116-Mapa-de-sentimientos)
   2. [Sección 2. Determinación de necesidades](#12-sección-2-determinación-de-necesidades)
      1. [Requisitos funcionales](#121-requisitos-funcionales)
      2. [Análisis de la competencia](#122-análisis-de-la-competencia)
   3. [Sección 3. User Story Mapping y Backlog del Producto](#13-sección-3-user-story-mapping-y-backlog-del-producto)
      1. [Story Mapping](#131-story-mapping)
      2. [Backlog](#132-backlog)
      3. [Sprint 1 Planning](#133-sprint-1-planning)
2. [Diseño de la Arquitectura](#2-diseño-de-la-arquitectura)
   1. [Alcance](#21-alcance)
   2. [Dimensiones del sistema y requisitos no funcionales](#22-dimensiones-del-sistema-y-requisitos-no-funcionales)
   3. [Modelado del dominio](#23-modelado-del-dominio)
   4. [Descripción de los componentes](#24-descripción-de-los-componentes)
   5. [Diagrama de componentes del sistema](#25-diagrama-de-componentes-del-sistema)
   6. [Diagrama de procesos](#26-diagrama-de-procesos)
   7. [Tecnologias a utilizar](#27-Tecnologías-a-utilizar)
3. [Diseño de Interfaces](#3-diseño-de-interfaces)
   1. [Prototipo](#31-prototipo)
   2. [Prueba de prototipo](#32-prueba-de-prototipo)

---

## 1. Definición del Producto

### 1.1 Sección 1. Generalidades del Proyecto

#### 1.1.1 Descripción del problema y su solución software

**Problema:**

Las personas con discapacidad visual tienen dificultad para orientarse dentro de espacios universitarios de forma autónoma. El proyecto surge de una investigación conjunta entre varias universidades para resolver esto mediante visión por computador: que una fotografía tomada con el celular sea suficiente para saber en qué lugar del campus se encuentra la persona (por ejemplo, tomar una foto frente a la biblioteca y que la app confirme por audio "estás en la biblioteca").

**Solución propuesta:**

Un sistema que combina modelado del campus con inteligencia artificial. Primero se construye un mapa de la universidad donde cada edificio o bloque tiene asignado un vector de coordenadas. Luego se entrena un modelo de IA con un volumen amplio de fotografías del campus, asociadas a esos vectores, para que el sistema aprenda a reconocer visualmente cada zona y estime la ubicación a partir de una nueva foto.

**Opciones evaluadas**

- Uso del GPS del celular como apoyo
- ML Kit de Google (API de detección y seguimiento de objetos): se investigó como alternativa y se descartó como solución central, porque resuelve un problema distinto. ML Kit detecta y clasifica objetos individuales dentro de una imagen (p. ej. una silla o una puerta), mientras que el proyecto necesita reconocimiento de lugar: asociar una imagen completa a una ubicación específica del campus. Queda abierta la posibilidad de usarlo como componente auxiliar a futuro (filtro previo de calidad de imagen en el dispositivo, o apoyo en la detección de señalización del campus). La estimación de ubicación en sí se resolverá con un modelo de clasificación/reconocimiento de imágenes entrenado específicamente para el campus.

**Retos y supuestos identificados:**

- Escalabilidad: el requisito de que otras universidades puedan reutilizar el sistema implica que cada campus nuevo requiere repetir el modelado y la recolección masiva de fotografías. Es el principal reto del proyecto — más que la dificultad técnica del machine learning en sí, que el equipo ya conoce.
- Sesgo del equipo: ninguno de los integrantes tiene discapacidad visual, por lo que las decisiones de interacción y accesibilidad se basan en supuestos y en herramientas de accesibilidad ya existentes (lectores de pantalla, gestos), no en experiencia directa. Se deja registrado como riesgo a validar con usuarios reales más adelante.

#### 1.1.2 Personas y roles del proyecto

| Nombre | Correo institucional | Rol |
|---|---|---|
| Miguel Ángel Ortiz Puerta | maortizp@eafit.edu.co | Scrum Master |
| Jerónimo Contreras | jcontreras@eafit.edu.co | Tester |
| Mateo Cadavid | mcadavidr2@eafit.edu.co | Arquitecto |
| Emmanuel Castaño | ecastanos@eafit.edu.co | IU |
| Miguel Angel Garcia | magarciao@eafit.edu.co | Desarrollador front-end |

#### 1.1.3 Público objetivo y contexto

**Tipos de usuario:**<br>• Usuario con Discapacidad Visual (Actor Principal): Es el consumidor final de la aplicación funcional. Interactúa con el sistema abriendo la app y solicitando conocer su ubicación (resolviendo el problema de "¿dónde estoy?").<br>• Recolector de Datos / Estudiante (Actor Secundario): Grupo de usuarios encargados de construir y mantener el dataset de entrenamiento. Utilizan el sistema para capturar imágenes y asignar metadatos manuales o automáticos (bloque, piso, latitud, longitud).<br>• Investigador / Administrador (Actor Secundario): Usuario encargado del módulo de validación y entrenamiento. Interactúa con el frontend web (dashboard) para monitorear métricas en tiempo real, comparar versiones del modelo y analizar casos fallidos.<br><br>**Sistemas de software y hardware que interactúan con el sistema:**<br>• Lector de Pantalla Nativo (Sistema Externo de Software): Dado que toda interacción debe ser compatible con accesibilidad nativa, el sistema depende de software del sistema operativo (TalkBack en Android). El sistema le envía el texto descriptivo para que este lo comunique por audio al usuario final.<br>• Cámara del Dispositivo (Sistema Externo de Hardware): Componente de hardware crítico que interactúa con la aplicación para interceptar el flujo de video en tiempo real, del cual se extraen los frames (imágenes) necesarios tanto para la inferencia como para la recolección de datos.<br><br>

**Diagrama de contexto:**

```mermaid
graph TD
    %% Definición de Actores Humanos
    UsuarioFinal[Usuario con Discapacidad Visual]
    Recolector[Recolector de Datos / Estudiante]
    Administrador[Investigador / Administrador]

    %% Definición de Sistemas Externos
    LectorPantalla[Lector de Pantalla Nativo\nTalkBack]
    CamaraMovil[Hardware: Cámara del Dispositivo]

    %% Sistema Principal Central
    SistemaGeolocalizacion((Sistema de \nGeolocalización Visual))

    %% Relaciones y Flujos de Datos
    UsuarioFinal -- Inicia solicitud de ubicación --> SistemaGeolocalizacion
    SistemaGeolocalizacion -- Devuelve coordenadas e interpretación textual --> UsuarioFinal
    
    SistemaGeolocalizacion -- Transmite respuesta de texto --> LectorPantalla
    LectorPantalla -- Comunica resultado mediante audio --> UsuarioFinal
    
    CamaraMovil -- Provee Image Stream de video --> SistemaGeolocalizacion
    
    Recolector -- Captura frames y asigna metadatos --> SistemaGeolocalizacion
    
    Administrador -- Monitorea métricas y valida versiones de modelos --> SistemaGeolocalizacion
```

#### 1.1.4 Descripción del proceso de interacción


1. El usuario abre la aplicación, que se apoya en el sistema de accesibilidad ya presente en su celular (lector de pantalla y gestos táctiles, tipo TalkBack/VoiceOver) para navegar los controles por voz.
2. El usuario activa la cámara y toma una foto de su entorno. El mecanismo exacto de activación (gesto, botón físico, comando de voz) queda pendiente de definir.
3. La aplicación envía la imagen al servidor.
4. El servidor procesa la imagen con el modelo de IA y estima la ubicación (coordenadas e interpretación del lugar).
5. El resultado regresa a la aplicación, que lo convierte en audio (texto a voz) y se lo comunica al usuario de forma inmediata.

```mermaid
flowchart TD
    Inicio["Usuario abre la aplicación"]
    Camara["Activa la cámara"]
    Foto["Toma una fotografía"]
    Validar{"¿La imagen es válida?"}
    Reintentar["Solicitar una nueva fotografía por audio"]
    Enviar["Enviar imagen al servidor"]
    Inferencia["Estimar ubicación"]
    Confianza{"¿Confianza suficiente?"}
    Resultado["Comunicar ubicación por audio"]
    Advertencia["Informar que no fue posible determinar la ubicación"]

    Inicio --> Camara
    Camara --> Foto
    Foto --> Validar
    Validar -->|No| Reintentar
    Reintentar --> Foto
    Validar -->|Sí| Enviar
    Enviar --> Inferencia
    Inferencia --> Confianza
    Confianza -->|Sí| Resultado
    Confianza -->|No| Advertencia
```

#### 1.1.5 Glosario de términos

- **Geolocalización visual:** técnica para estimar la ubicación de una persona a partir de una imagen, en vez de usar GPS.
- **Dataset:** conjunto de imágenes con sus metadatos (bloque, piso, coordenadas) usado para entrenar el modelo.
- **Modelo de IA:** sistema entrenado capaz de reconocer patrones visuales y asociarlos a una ubicación.
- **Entrenamiento:** proceso de ajustar el modelo usando el dataset para que aprenda a reconocer lugares.
- **Validación:** proceso de medir qué tan preciso es el modelo comparando su predicción contra la ubicación real.
- **Coordenadas (latitud/longitud):** valores numéricos que representan una posición geográfica específica.
- **Inferencia:** momento en que el modelo ya entrenado recibe una foto nueva y devuelve una predicción de ubicación.
- **API / servidor de inferencia:** componente que recibe la imagen desde la app y devuelve la respuesta procesada.
- **Texto a voz (TTS):** tecnología que convierte texto en audio, usada para comunicarle la ubicación al usuario.
- **Accesibilidad:** prácticas de diseño que permiten que la app sea usable por personas con discapacidad visual (lectores de pantalla, gestos, audio).
- **ML Kit:** kit de herramientas de Google para tareas de visión en el dispositivo, entre ellas detección y seguimiento de objetos; evaluado y descartado como solución central del proyecto.

#### 1.1.6 Mapa de empatía
<img width="1258" alt="image" src="https://github.com/user-attachments/assets/e4ede7fe-aba5-4eb1-af0a-6e19b4e360c7" />

### 1.2 Sección 2. Determinación de necesidades

#### 1.2.1 Requisitos funcionales

##### Proceso de elicitación de requerimientos

Para identificar los requisitos funcionales del sistema se utilizaron las
siguientes técnicas de elicitación durante las reuniones:

| Técnica | Objetivo | Participantes |
|---|---|---|
| Análisis de documentos | Comprender el problema, alcance y restricciones iniciales | Equipo del proyecto |
| Entrevista semiestructurada | Aclarar necesidades y decisiones pendientes | Product Owner y Scrum Master |
| Taller de requisitos | Identificar y priorizar funcionalidades del MVP | Product Owner y equipo |
| Story Mapping | Organizar actividades, tareas e historias de usuario | Equipo del proyecto |
| Prototipado | Validar el flujo de interacción y accesibilidad | Equipo, Product Owner y usuarios |
| Lluvia de ideas | Identificar posibles usos del aplicativo mediante la propuesta de ideas | Equipo del proyecto |


##### Requisitos funcionales identificados

#### Aplicación móvil

| ID | Requisito funcional |
|---|---|
| RF01 | El sistema debe permitir activar la cámara del celular para capturar una foto del entorno. |
| RF02 | El sistema debe enviar la imagen capturada al backend para su procesamiento. |
| RF03 | El sistema debe convertir la respuesta del servidor en audio (texto a voz) y comunicarla al usuario. |
| RF04 | El sistema debe permitir la navegación completa de la interfaz mediante gestos táctiles y lector de pantalla nativo (TalkBack/VoiceOver). |
| RF06 | El sistema debe permitir repetir la captura si la imagen no es válida (borrosa, mal encuadrada, etc.). |
| RF07 | El sistema debe ofrecer un mecanismo de activación de cámara accesible |

#### Backend / API Gateway

| ID | Requisito funcional |
|---|---|
| RF08 | El sistema debe recibir y validar la imagen enviada por la aplicación (formato, tamaño e integridad). |
| RF10 | El sistema debe devolver la respuesta de ubicación en un formato estructurado que la aplicación pueda convertir a audio. |
| RF11 | El sistema debe registrar cada solicitud de inferencia con su resultado, para trazabilidad y depuración. |

#### Servicio de inferencia

| ID | Requisito funcional |
|---|---|
| RF12 | El sistema debe procesar la imagen recibida y generar una predicción de ubicación (coordenadas y nombre del lugar interpretado). |
| RF13 | El sistema debe devolver un nivel de confianza asociado a cada predicción. |
| RF14 | El sistema debe cargar automáticamente el modelo correspondiente al campus solicitado. |
| RF15 | El sistema debe combinar la predicción visual con datos de GPS como apoyo|


#### Pipeline de entrenamiento offline

| ID | Requisito funcional |
|---|---|
| RF17 | El sistema debe permitir ingerir un dataset de imágenes junto con sus metadatos (bloque, piso y coordenadas). |
| RF18 | El sistema debe permitir entrenar o reentrenar el modelo de clasificación |
| RF19 | El sistema debe validar el modelo entrenado midiendo su precisión contra un conjunto de prueba antes de aprobarlo para despliegue. |
| RF20 | El sistema debe permitir desplegar un modelo entrenado al servicio de inferencia en producción. |
| RF21 | El sistema debe mantener versionado de los modelos desplegados por campus. |

#### Panel institucional de la universidad cliente

| ID | Requisito funcional |
|---|---|
| RF22 | El sistema debe permitir a la universidad cargar y gestionar el dataset de fotografías de su campus. |
| RF23 | El sistema debe permitir activar o desactivar un campus dentro de la plataforma. |
| RF24 | El sistema debe mostrar métricas de uso y precisión del modelo de un campus. |
| RF25 | El sistema debe permitir gestionar usuarios administradores de la universidad (crear, editar y revocar acceso). |
| RF26 | El sistema debe permitir registrar una nueva universidad como cliente institucional. |

#### Autenticación y cuentas

| ID | Requisito funcional |
|---|---|
| RF27 | El sistema debe autenticar a los usuarios administradores de la universidad antes de dar acceso al panel institucional. |

### 1.2.2 Análisis de la competencia

> **Nota:** Las tecnologías indicadas corresponden a información publicada por los desarrolladores o investigadores. Los fundamentos teóricos explican los principios normalmente asociados a esas tecnologías; no representan necesariamente los algoritmos propietarios exactos utilizados por cada solución.

| Aplicación | Empresa | Costo | Descripción | Tecnologías y fundamentos técnicos | Factor diferenciador de la solución propuesta |
|---|---|---|---|---|---|
| **Lazarillo** | Lazarillo SpA | Aplicación gratuita para el usuario final. Los servicios de mapeo e implementación para instituciones requieren cotización según el tamaño del espacio y las integraciones necesarias. | Aplicación de orientación accesible para personas ciegas o con baja visión. Proporciona mapas digitales, indicaciones paso a paso y mensajes de audio en tiempo real para navegación en espacios exteriores e interiores. | **Tecnologías:** GPS, mapas digitales, sistemas de información geográfica (GIS), Bluetooth beacons, Wi-Fi, posicionamiento visual, escaneo LiDAR 3D, integración 5G, API y síntesis de voz.<br><br>**Fundamentos:** el GPS estima la posición exterior mediante señales satelitales. En interiores pueden utilizarse beacons o redes Wi-Fi para estimar proximidad a puntos conocidos. Los espacios se representan mediante mapas y grafos, sobre los que se calculan rutas entre un origen y un destino. | La solución propuesta utiliza fotografías o fotogramas de video para reconocer visualmente un lugar específico del campus mediante un modelo de inteligencia artificial entrenado con imágenes propias de cada universidad. Esto permite identificar bloques, entradas o zonas utilizando su apariencia visual y no solamente señales GPS, beacons o mapas previamente instrumentados. |
| **GoodMaps Explore** | GoodMaps Inc. | Aplicación gratuita para usuarios en Android e iOS. El escaneo, modelado y habilitación de edificios requiere contratación institucional. | Plataforma de navegación interior que crea representaciones digitales de edificios mediante escaneo espacial. Permite calcular rutas y orientar a los usuarios dentro de espacios complejos con precisión aproximada de hasta un metro. | **Tecnologías:** escaneo LiDAR, cámaras panorámicas, nubes de puntos 3D, mapas 2D, gemelos digitales, GrandSLAM, visión por computador, realidad aumentada, ARKit y ARCore.<br><br>**Fundamentos:** LiDAR calcula distancias midiendo el tiempo que tarda un pulso de luz en regresar al sensor. SLAM permite construir un mapa y localizar simultáneamente el dispositivo dentro de él. Las nubes de puntos representan la geometría tridimensional del edificio y la localización visual compara lo observado por la cámara con características registradas en el mapa. | GoodMaps requiere realizar un escaneo especializado del edificio para producir una nube de puntos y un gemelo digital. La solución propuesta busca construir el sistema principalmente con fotografías o videos capturados mediante celulares convencionales y entrenar un modelo propio de reconocimiento de lugares para cada campus. |
| **NaviLens** | Nuevos Sistemas Tecnológicos S.L. — NEOSISTEC | Las aplicaciones NaviLens y NaviLens GO son gratuitas. Existen kits gratuitos de códigos predeterminados; las implementaciones institucionales personalizadas requieren licencia o cotización. | Sistema de señalización accesible basado en códigos visuales de colores que pueden detectarse desde larga distancia, en movimiento y sin necesidad de que el usuario enfoque con precisión. La aplicación comunica por audio la información vinculada a cada marcador. | **Tecnologías:** códigos visuales propietarios de alto contraste, visión por computador, cámara móvil, realidad aumentada, orientación mediante audio, sonificación espacial, vibración y contenido multilingüe.<br><br>**Fundamentos:** funciona de manera similar a un sistema de marcadores visuales o fiduciales. La visión por computador detecta patrones conocidos dentro de la imagen. La geometría proyectiva permite analizar su orientación, perspectiva y posición aproximada respecto de la cámara. La realidad aumentada superpone indicaciones digitales sobre el espacio capturado. | NaviLens necesita instalar códigos físicos en puertas, pasillos y puntos de interés. La solución propuesta busca reconocer directamente los edificios, entradas y zonas existentes a partir de su apariencia, sin depender obligatoriamente de marcadores especiales instalados en el campus. |
| **BlindSquare** | MIPsoft Oy | Aplicación de pago. El precio de referencia consultado es de aproximadamente **USD 39,99**, aunque puede variar según el país. Algunas funciones adicionales pueden requerir compras dentro de la aplicación. | Aplicación accesible de navegación para dispositivos Apple. Determina la posición del usuario y consulta información sobre lugares, comercios, edificios e intersecciones cercanas, comunicándola mediante voz sintetizada. | **Tecnologías:** GPS, brújula o magnetómetro, Foursquare, OpenStreetMap, servicios cartográficos externos, síntesis de voz, VoiceOver, comandos de voz, geolocalización y BlindSquare Beacon Positioning System para interiores.<br><br>**Fundamentos:** el GPS proporciona coordenadas y la brújula estima la orientación del usuario. Las consultas espaciales permiten buscar puntos de interés cercanos. El seguimiento por distancia utiliza principios de proximidad y geofencing, mientras que los beacons pueden utilizarse para identificar zonas interiores conocidas. | BlindSquare depende principalmente de las coordenadas GPS, la orientación del teléfono y bases de datos externas de puntos de interés. La solución propuesta emplea reconocimiento visual entrenado específicamente para cada campus, permitiendo identificar espacios institucionales que podrían no estar registrados detalladamente en OpenStreetMap, Foursquare u otros servicios públicos. |
| **NaviGPT — prototipo de investigación** | Equipo de investigación de Zhang et al. | No es un producto comercial. No se publica un precio de uso. | Prototipo académico de navegación para personas con discapacidad visual. Combina detección de obstáculos, información contextual de imágenes, vibración y respuestas generadas mediante inteligencia artificial. | **Tecnologías:** sensor LiDAR, cámara móvil, retroalimentación háptica, vibración, API de GPT-4, modelos de lenguaje, reconocimiento de imágenes, ubicación del dispositivo, síntesis de voz y prompt engineering.<br><br>**Fundamentos:** LiDAR detecta la distancia a los obstáculos mediante mediciones de tiempo de vuelo. La frecuencia de vibración aumenta cuando el usuario se acerca al obstáculo. La fusión multimodal combina información de sensores, imágenes y ubicación. El modelo de lenguaje interpreta estos datos y produce instrucciones contextuales breves mediante razonamiento basado en lenguaje natural. | NaviGPT se orienta principalmente a detectar obstáculos y generar recomendaciones contextuales durante el desplazamiento. La solución propuesta tiene como objetivo central estimar la ubicación del usuario dentro de un campus mediante reconocimiento visual, administrar datasets por universidad y entrenar modelos especializados para cada campus. |

#### Conclusión del análisis

Las soluciones analizadas utilizan diferentes estrategias para facilitar la orientación de personas con discapacidad visual:

- **Lazarillo y BlindSquare** se apoyan principalmente en GPS, mapas digitales, puntos de interés y sistemas de posicionamiento interior.
- **GoodMaps** utiliza LiDAR, nubes de puntos, SLAM y mapas tridimensionales del edificio.
- **NaviLens** utiliza códigos visuales instalados físicamente en el entorno.
- **NaviGPT** combina sensores LiDAR, retroalimentación háptica, reconocimiento de imágenes y modelos de lenguaje.

La principal diferencia de la solución propuesta es el uso de un modelo de reconocimiento visual entrenado específicamente con fotografías y metadatos de cada campus. El sistema buscará asociar una imagen o una secuencia de fotogramas con una ubicación institucional concreta, como un bloque, una entrada, un piso o una zona universitaria.

Además, la plataforma permitirá que cada universidad gestione su propio dataset, entrene o actualice su modelo y despliegue nuevas versiones sin afectar los modelos correspondientes a otros campus.

### 1.3 Sección 3. User Story Mapping y Backlog del Producto

#### 1.3.1 Story Mapping

<!-- Agregar aquí el enlace o la imagen del Story Mapping realizado en Miro, Canva u otra herramienta. -->

[Enlace al Story Mapping](https://miro.com/welcomeonboard/S0E1OHVMaUxFTjhkTjZGcitXT0tZWHVTQ20rMEZzWWdWazdQWC94K09PV1lzNmR2YXo3cE9KRFlHaUVZRVRzcmgybTlEd2FPL0dmTkprckJQdWhUZ2c2ZjlPUWVYZzBBU201enRmekJCRDNvZzJFRVB3SXVDazJGeUd2a3pieURNakdSWkpBejJWRjJhRnhhb1UwcS9BPT0hdjE=?share_link_id=427476602684)

#### 1.3.2 Backlog


[Enlace al Backlog del producto](https://github.com/users/Ang3l1485/projects/10)


## 2. Diseño de la Arquitectura

### 2.1 Alcance

Para el alcance de este primer mvp el sistema debe poder identificar mediante una fotografía el lugar estimado donde se encuentra la persona con datos de geolocalización en la zona de biblioteca y bloque 38 de la universidad EAFIT, el sistema no busca dar una respuesta con una tasa de respuesta menor a una metrica en especifica pero procura darla con una presición adecuada, además de lograr tener dentro de todo el sistema un aplicativo que permita automatizar la captura de las imagenes para el dataset y el entrenamiento, lo que le permita a las otras universidades avanzar rapidamente en la toma de los datos en un futuro mvp 

### 2.2 Dimensiones del sistema y requisitos no funcionales

#### Dimensiones del sistema

| Dimensión | Descripción | Estado |
|---|---|---|
| Número de universidades soportadas | Cuántos clientes institucionales puede atender la plataforma en paralelo | únicamente EAFIT |
| Número de lugares por campus | Bloques, pisos o zonas que el modelo debe distinguir | dos lugares, la biblioteca y el bloque 38 |
| Tamaño del dataset por lugar | Cantidad de fotos necesarias por bloque. El uso de **Transfer Learning** (modelos preentrenados) reducirá drásticamente la cantidad de imágenes requeridas por campus | No puede ser determinado hasta ver los resultados del modelo |

#### Requisitos no funcionales

| Categoría | Requisito | Justificación / métrica sugerida |
|---|---|---|
| Accesibilidad y usabilidad | Compatibilidad total con lectores de pantalla nativos (TalkBack/VoiceOver) | Es el público objetivo principal del sistema |
| Accesibilidad y usabilidad | Toda salida del sistema debe tener equivalente en audio | Ningún flujo puede depender solo de texto visual |
| Eficiencia | **Validación local de calidad de imagen** | La App debe descartar fotos oscuras/borrosas localmente (posible uso auxiliar de ML Kit) y pedir nuevo intento por audio, ahorrando latencia |
| Rendimiento | **Optimización de consumo de red y batería** | Compresión de imagen antes del envío; el sistema debe minimizar el procesamiento pesado en el cliente |
| Confiabilidad | **Manejo de timeouts y red inestable** | Si el servidor no responde en *X* segundos, la app cancela la petición y alerta al usuario por audio |
| Escalabilidad | Agregar un campus nuevo no debe requerir cambios de arquitectura | Solo un nuevo ciclo de recolección de dataset + entrenamiento |
| Disponibilidad | Definir un SLA de disponibilidad del servicio (ej. 99.5%) | Uso cotidiano para orientación: las caídas afectan la autonomía |
| Mantenibilidad | Posibilidad de actualizar el modelo de un campus sin afectar a los demás | Consecuencia directa de usar modelos por campus |
| Mantenibilidad | Trazabilidad de versión de modelo por predicción | Facilita depurar errores reportados por usuarios |
| Portabilidad | Independencia razonable de fabricante de celular (Android/iOS) | La app depende de las herramientas de accesibilidad nativas |

### 2.3 Modelado del dominio

## Entidades principales

| Entidad | Descripción |
|---|---|
| **Universidad** | Institución cliente de la plataforma (ej. EAFIT). Puede activarse/desactivarse y tiene su propio dataset y modelo. |
| **Lugar** | Bloque, piso o zona dentro del campus de una universidad (ej. Biblioteca, Bloque 38), identificado por coordenadas/polígono. |
| **Usuario** | Persona que interactúa con el sistema. Se especializa en tres roles: Usuario Final, Recolector de Datos y Administrador Institucional. |
| **Imagen** | Fotografía capturada, asociada a un Lugar mediante metadatos (bloque, piso, coordenadas) y con estado de anonimización. |
| **Dataset** | Conjunto versionado de Imágenes de una Universidad, usado como insumo para el entrenamiento. |
| **Modelo** | Versión entrenada del clasificador de ubicación para una Universidad específica; tiene métricas de precisión y estado (entrenando, validado, desplegado). |
| **Solicitud de Inferencia** | Registro de una consulta en tiempo real: imagen enviada por un Usuario Final, modelo utilizado y resultado devuelto. |
| **Predicción** | Resultado generado por el Modelo para una Solicitud de Inferencia: lugar estimado, coordenadas y nivel de confianza. |

## Diagrama del dominio

```mermaid
flowchart TD
    Universidad["Universidad<br/>id, nombre, estado_activo"]
    Lugar["Lugar<br/>id, nombre, tipo (bloque/zona), coordenadas"]
    Usuario["Usuario<br/>id, nombre, rol"]
    UsuarioFinal["Usuario Final"]
    Recolector["Recolector de Datos"]
    Administrador["Administrador Institucional"]
    Imagen["Imagen<br/>id, url, metadatos, anonimizada"]
    Dataset["Dataset<br/>id, versión, universidad_id"]
    Modelo["Modelo<br/>id, versión, estado, métricas"]
    Solicitud["Solicitud de Inferencia<br/>id, imagen, timestamp"]
    Prediccion["Predicción<br/>lugar_estimado, coordenadas, confianza"]

    Usuario --> UsuarioFinal
    Usuario --> Recolector
    Usuario --> Administrador

    Universidad -->|"tiene N"| Lugar
    Universidad -->|"tiene N"| Dataset
    Universidad -->|"tiene N versiones de"| Modelo
    Administrador -->|"gestiona"| Universidad

    Recolector -->|"captura"| Imagen
    Imagen -->|"pertenece a"| Lugar
    Imagen -->|"se agrupa en"| Dataset
    Dataset -->|"entrena"| Modelo

    UsuarioFinal -->|"genera"| Solicitud
    Solicitud -->|"usa"| Modelo
    Solicitud -->|"produce"| Prediccion
    Prediccion -->|"referencia"| Lugar
```
## Diagrama entidad - relación
```mermaid
erDiagram

    CAMPUS ||--|{ LUGAR : contiene
    CAMPUS ||--|{ DATASET : posee
    CAMPUS ||--|{ MODELO : utiliza

    DATASET ||--|{ IMAGEN : incluye
    LUGAR ||--|{ IMAGEN : corresponde

    USUARIO ||--|{ SOLICITUD_INFERENCIA : realiza
    MODELO ||--|{ SOLICITUD_INFERENCIA : ejecuta
    IMAGEN ||--|{ SOLICITUD_INFERENCIA : procesa

    SOLICITUD_INFERENCIA ||--|| PREDICCION : genera
    LUGAR ||--|{ PREDICCION : identifica

    PREDICCION ||--|| ERROR_PREDICCION : origina
    USUARIO ||--|{ ERROR_PREDICCION : registra
    LUGAR ||--|{ ERROR_PREDICCION : corresponde

    MODELO ||--|{ METRICA_MODELO : posee
    IMAGEN_SOLICITUD ||--|{ SOLICITUD_INFERENCIA: identifica

    USUARIO {
        int id PK
        string nombre
        string correo
        string password_hash
        string rol
        boolean estado
    }

    CAMPUS {
        int id PK
        string nombre
        string descripcion
        boolean estado
    }

    LUGAR {
        int id PK
        int campus_id FK
        string nombre
        string tipo
        string descripcion
        decimal latitud
        decimal longitud
        boolean estado
    }

    DATASET {
        int id PK
        int campus_id FK
        string version
        date fecha_creacion
        string descripcion
        boolean estado
    }

    IMAGEN {
        int id PK
        int dataset_id FK
        int lugar_id FK
        string url
        datetime fecha_captura
        decimal latitud
        decimal longitud
        boolean anonimizada
    }

    MODELO {
        int id PK
        int campus_id FK
        string version
        datetime fecha_entrenamiento
        string estado
    }

    METRICA_MODELO {
        int id PK
        int modelo_id FK
        float accuracy
        float precision
        float recall
        float f1_score
        datetime fecha
    }

    SOLICITUD_INFERENCIA {
        int id PK
        int usuario_id FK
        int modelo_id FK
        int imagen_id FK
        datetime fecha
        float tiempo_respuesta
    }

    IMAGEN_SOLICITUD {
        int id_imagen PK
        string url
        decimal gps_lat
        decimal gps_lng
        datetime fecha_captura
    }

    PREDICCION {
        int id PK
        int solicitud_id FK
        int lugar_estimado_id FK
        decimal latitud
        decimal longitud
        string resultado
    }

    ERROR_PREDICCION {
        int id PK
        int prediccion_id FK
        int lugar_real_id FK
        int investigador_id FK
        string causa
        string observaciones
        datetime fecha
    }
```
**Justificación: El modelo organiza la información en entidades independientes según su función dentro del sistema (usuarios, campus, lugares, datasets, modelos e inferencias), reduciendo el acoplamiento y facilitando la escalabilidad. Asimismo, distingue las imágenes utilizadas para entrenar el modelo de las capturadas durante las solicitudes de inferencia, garantizando una mejor organización y trazabilidad de los datos.

### 2.4 Descripción de los componentes

El sistema se organiza en **tres planos independientes**, cada uno con requisitos y patrones de uso distintos:

- **Plano de tiempo real**: la ruta que recorre cada consulta del usuario (foto → servidor → respuesta en audio). Es la ruta crítica: debe priorizar latencia baja.
- **Plano offline**: pipeline de recolección de dataset, anonimización y entrenamiento del modelo por campus. No bloquea al usuario final; corre de forma asíncrona.
- **Plano institucional**: panel de gestión que usa la universidad (cliente) para administrar su campus dentro de la plataforma.

| Componente | Responsabilidad | Plano | Tecnología |
|---|---|---|---|
| App móvil (cliente) | Captura de imagen, validación de exposición inicial, envío de GPS aproximado, integración con TalkBack/VoiceOver, conversión de texto a voz (TTS) | Tiempo real | <!-- Por definir --> |
| API Gateway / Backend | Recibe la imagen, usa el GPS para el enrutamiento inicial (ej. dirige la petición automáticamente al modelo de EAFIT o de la universidad en la que se encuentre), valida la solicitud | Tiempo real | <!-- Por definir --> |
| Servicio de inferencia | Modelo de IA entrenado; recibe una imagen y devuelve una predicción de ubicación (coordenadas + interpretación del lugar) | Tiempo real | <!-- Por definir --> |
| Almacenamiento | Repositorio de fotografías del campus con sus metadatos (bloque, piso, coordenadas) | Offline | <!-- Por definir --> |
| Pipeline de Anonimización | Procesamiento automático para difuminar rostros y placas vehiculares antes del entrenamiento, cumpliendo normativas de privacidad | Offline | <!-- Por definir --> |
| Pipeline de entrenamiento | Proceso batch que ajusta el modelo con el dataset y lo publica para despliegue | Offline | <!-- Por definir --> |
| Panel institucional | Interfaz de administración para la universidad cliente: gestión de dataset, activación de campus, métricas | Institucional | <!-- Por definir --> |
| Sensores del campus *(futuro)* | Apoyo a la precisión de ubicación; pendiente de decisión, implica costo de infraestructura | Tiempo real (futuro) | <!-- Por definir --> |

### 2.5 Diagrama de componentes del sistema

```mermaid
flowchart TD
    Usuario["Usuario final<br/>Discapacidad visual"] -->|"1. Foto"| App["App móvil (cliente)<br/>Cámara, accesibilidad, TTS, GPS"]
    App --> Gateway["API Gateway / Backend<br/>Recibe imagen, GPS, enruta"]
    Gateway --> Universidad["Universidad<br/>Panel institucional"]
    Gateway --> Inferencia["Servicio de inferencia<br/>Modelo IA - estima ubicación"]
    Almacenamiento["Almacenamiento<br/>Dataset + imágenes"] --> Anonimizacion["Pipeline de Anonimización<br/>Difuminado de rostros/placas"]
    Anonimizacion --> Entrenamiento["Pipeline de entrenamiento<br/>Offline, por lotes"]
    Entrenamiento -.->|"Despliega modelo"| Inferencia
    Inferencia -->|"Respuesta (JSON)"| Gateway
    Gateway -->|"Respuesta (JSON)"| App
    App -->|"2. Audio: ubicación"| Usuario
```

#### Justificación del diseño

Separar estos planos permite que el reto de escalabilidad (agregar un campus nuevo) se resuelva repitiendo el plano offline sin tocar el plano de tiempo real que ya está en producción para otras universidades.

**Decisión de diseño clave:** el modelo de IA no es un único modelo global para todas las universidades, sino un modelo (o cabeza de clasificación) por campus. Esto evita que agregar un campus nuevo degrade la precisión de reconocimiento en los campus ya existentes.

---
### 2.6 diagrama de procesos

```mermaid
flowchart TB
    subgraph USUARIO["USUARIO"]
        direction LR
        U1(("Necesidad de<br/>saber su ubicación"))
        U2["Abre la app<br/>(lector de pantalla activo)"]
        U3(("Escucha resultado<br/>por audio"))
        U4(("Escucha audio:<br/>sin conexión"))
    end

    subgraph APP["APLICACIÓN"]
        direction LR
        A1["Activa la cámara"]
        A2["Captura foto"]
        A3{"¿Foto válida?<br/>nitidez, encuadre"}
        A4["Audio: repetir foto"]
        A5{"¿Hay conexión<br/>a internet?"}
        A6["Audio: sin conexión,<br/>reintentar más tarde"]
        A7["Envía foto al servidor"]
        DF1>"Foto"]
        A8["Recibe respuesta<br/>del servidor"]
        A9["Convierte respuesta<br/>a audio - TTS"]
        DA1>"Audio"]
    end

    subgraph SERVIDOR["SERVIDOR"]
        direction LR
        S1["Recibe foto"]
        S2["Procesa con<br/>modelo de IA"]
        S3{"¿Ubicación<br/>reconocida?"}
        S4["Genera coordenadas<br/>e interpretación"]
        DC1>"Coordenadas"]
        S5["Genera mensaje:<br/>ubicación no reconocida"]
        S6["Envía respuesta a la app"]
    end

    U1 --> U2 --> A1
    A1 --> A2 --> A3
    A3 -- No --> A4 --> A2
    A3 -- Sí --> A5
    A5 -- No --> A6 --> U4
    A5 -- Sí --> A7 --> DF1
    DF1 -.-> S1
    S1 --> S2 --> S3
    S3 -- No --> S5 --> S6
    S3 -- Sí --> S4 --> DC1
    DC1 -.-> S6
    S6 --> A8 --> A9 --> DA1
    DA1 -.-> U3
```
## 2.7 Tecnologías a utilizar
### Tecnologías del proyecto

| Componente | Tecnología | Estado | Función dentro del proyecto |
|---|---|---|---|
| Aplicación móvil | Flutter | Decidida | Desarrollo multiplataforma de la aplicación móvil para Android e iOS. |
| Lenguaje de la aplicación móvil | Dart | Decidida por el uso de Flutter | Implementación de la interfaz, navegación, captura de video, accesibilidad y comunicación con el backend. |
| Cámara y captura de video | Plugin `camera` de Flutter | Sugerida | Permitir la visualización de la cámara, captura de fotografías y grabación de videos desde el celular. |
| Accesibilidad móvil | Semantics de Flutter, TalkBack y VoiceOver | Sugerida | Permitir que los elementos de la interfaz sean interpretados correctamente por lectores de pantalla. |
| Texto a voz | TTS nativo de Android/iOS mediante Flutter | Sugerida | Convertir en audio la ubicación estimada y los mensajes de error o baja confianza. |
| Ubicación del dispositivo | GPS del celular | Pendiente de decisión | Obtener una ubicación aproximada para identificar el campus y reducir la cantidad de modelos que deben consultarse. |
| Comunicación móvil-backend | HTTPS y API REST con JSON | Sugerida | Enviar videos, imágenes, coordenadas y metadatos al backend, y recibir la predicción de ubicación. |
| Backend / API Gateway | FastAPI | Decidida | Recibir solicitudes de la aplicación, validar archivos, autenticar administradores, identificar el campus y devolver resultados. |
| Lenguaje del backend | Python | Decidida | Implementar los servicios de API, procesamiento multimedia, integración con el modelo y lógica de negocio. |
| Procesamiento asíncrono | Celery o RQ con Redis | Sugerida | Ejecutar en segundo plano procesos pesados como extracción de fotogramas, anonimización, preparación del dataset y entrenamiento. |
| Extracción de fotogramas | OpenCV | Decidida | Leer los videos enviados y extraer fotogramas en intervalos definidos. |
| Procesamiento multimedia auxiliar | FFmpeg | Sugerida | Convertir videos, reducir resolución, normalizar formatos y extraer fotogramas de forma eficiente. |
| Procesamiento de imágenes | OpenCV y Pillow | Sugerida | Redimensionar imágenes, corregir orientación, convertir espacios de color, validar formatos y guardar imágenes procesadas. |
| Transformaciones para IA | Torchvision `transforms.v2` | Sugerida | Normalizar, redimensionar y aumentar las imágenes utilizadas durante el entrenamiento y la inferencia. |
| Entrenamiento del modelo | PyTorch | Decidida | Construir, entrenar, validar y ejecutar el modelo de reconocimiento visual de ubicaciones. |
| Modelos preentrenados | Torchvision | Sugerida | Aplicar transferencia de aprendizaje utilizando arquitecturas previamente entrenadas. |
| Base de datos principal | PostgreSQL | Sugerida | Almacenar universidades, campus, lugares, usuarios, solicitudes, predicciones y versiones de modelos. |
| Información geográfica | PostGIS | Sugerida | Almacenar coordenadas, puntos, zonas y polígonos de edificios, y realizar consultas espaciales. |
| Almacenamiento de videos e imágenes | MinIO o almacenamiento compatible con S3 | Sugerida | Guardar videos originales, fotogramas, datasets y archivos de modelos sin almacenarlos directamente en la base de datos. |
| Versionado del dataset | DVC | Sugerida | Registrar qué versión del dataset se utilizó para entrenar cada modelo. |
| Seguimiento de experimentos | MLflow | Sugerida | Registrar parámetros, métricas, resultados, artefactos y versiones de los modelos entrenados. |
| Contenedores | Docker y Docker Compose | Sugerida | Ejecutar de forma reproducible el backend, la base de datos, Redis, almacenamiento y servicios de IA. |
| Control de versiones | Git y GitHub | Sugerida | Administrar el código fuente, ramas, cambios y colaboración del equipo. |
| Documentación de la API | OpenAPI / Swagger de FastAPI | Incluida con FastAPI | Documentar y probar los endpoints del backend. |
| Pruebas del backend | Pytest | Sugerida | Realizar pruebas unitarias y de integración de la API, procesamiento y servicios de inferencia. |
| Pruebas de Flutter | Flutter Test | Sugerida | Validar widgets, navegación, accesibilidad y comunicación con el backend. |

## 3. Diseño de Interfaces

### 3.1 Prototipo

<!-- Agregar aquí el enlace al prototipo dinámico o mockup interactivo. -->

[Enlace al prototipo](AGREGAR_ENLACE)

### 3.2 Prueba de prototipo

**Fecha de la sesión:** <!-- Agregar fecha -->

**Participantes:** <!-- Agregar participantes -->

**Enlace a la evidencia:** <!-- Agregar enlace -->

