# Sprint 0 

### *Sección 1. Generalidades del Proyecto*
 
*Personas y roles del proyecto*
 
| Nombre | Correo institucional | Rol |
|---|---|---|
| Miguel Ángel Ortiz Puerta | maortizp@eafit.edu.co |  Scrum Master |
| Jerónimo Contreras | jcontreras@eafit.edu.co |  Tester |
| Mateo Cadavid | mcadavidr2@eafit.edu.co |  Arquitecto |
| Emmanuel Castaño | ecastanos@eafit.edu.co |  IU |
| Miguel Angel Garcia | magarciao@eafit.edu.co | Desarrollador front-end|
| Alejandro Sepulveda Posada | asepulvedp@eafit.edu.co | Desarrollador back-end |
 
---

### *Definición del Producto*
 
| Campo | Descripción |
|---|---|
| **Descripción del problema y su solución software** | **Problema:**<br>Las personas con discapacidad visual tienen dificultad para orientarse dentro de espacios universitarios de forma autónoma. El proyecto surge de una investigación conjunta entre varias universidades para resolver esto mediante visión por computador: que una fotografía tomada con el celular sea suficiente para saber en qué lugar del campus se encuentra la persona (por ejemplo, tomar una foto frente a la biblioteca y que la app confirme por audio "estás en la biblioteca").<br><br>**Solución propuesta:**<br>Un sistema que combina modelado del campus con inteligencia artificial. Primero se construye un mapa de la universidad donde cada edificio o bloque tiene asignado un vector de coordenadas. Luego se entrena un modelo de IA con un volumen amplio de fotografías del campus, asociadas a esos vectores, para que el sistema aprenda a reconocer visualmente cada zona y estime la ubicación a partir de una nueva foto.<br><br>**Opciones evaluadas (aún en discusión):**<br>• Uso del GPS del celular como apoyo — pendiente de decidir.<br>• Sensores físicos distribuidos por el campus, conectados al celular, para mayor precisión — pendiente de decidir; implica costo de infraestructura.<br>• ML Kit de Google (API de detección y seguimiento de objetos): se investigó como alternativa y se descartó como solución central, porque resuelve un problema distinto. ML Kit detecta y clasifica objetos individuales dentro de una imagen (p. ej. una silla o una puerta), mientras que el proyecto necesita reconocimiento de lugar: asociar una imagen completa a una ubicación específica del campus. Queda abierta la posibilidad de usarlo como componente auxiliar a futuro (filtro previo de calidad de imagen en el dispositivo, o apoyo en la detección de señalización del campus). La estimación de ubicación en sí se resolverá con un modelo de clasificación/reconocimiento de imágenes entrenado específicamente para el campus.<br><br>**Retos y supuestos identificados:**<br>• Escalabilidad: el requisito de que otras universidades puedan reutilizar el sistema implica que cada campus nuevo requiere repetir el modelado y la recolección masiva de fotografías. Es el principal reto del proyecto — más que la dificultad técnica del machine learning en sí, que el equipo ya conoce.<br>• Sesgo del equipo: ninguno de los integrantes tiene discapacidad visual, por lo que las decisiones de interacción y accesibilidad se basan en supuestos y en herramientas de accesibilidad ya existentes (lectores de pantalla, gestos), no en experiencia directa. Se deja registrado como riesgo a validar con usuarios reales más adelante. |
| **Público objetivo y contexto** | **Tipos de usuario:**<br>• Usuario con Discapacidad Visual (Actor Principal): Es el consumidor final de la aplicación funcional. Interactúa con el sistema abriendo la app y solicitando conocer su ubicación (resolviendo el problema de "¿dónde estoy?").<br>• Recolector de Datos / Estudiante (Actor Secundario): Grupo de usuarios encargados de construir y mantener el dataset de entrenamiento. Utilizan el sistema para capturar imágenes y asignar metadatos manuales o automáticos (bloque, piso, latitud, longitud).<br>• Investigador / Administrador (Actor Secundario): Usuario encargado del módulo de validación y entrenamiento. Interactúa con el frontend web (dashboard) para monitorear métricas en tiempo real, comparar versiones del modelo y analizar casos fallidos.<br><br>**Sistemas de software y hardware que interactúan con el sistema:**<br>• Lector de Pantalla Nativo (Sistema Externo de Software): Dado que toda interacción debe ser compatible con accesibilidad nativa, el sistema depende de software del sistema operativo (TalkBack en Android). El sistema le envía el texto descriptivo para que este lo comunique por audio al usuario final.<br>• Cámara del Dispositivo (Sistema Externo de Hardware): Componente de hardware crítico que interactúa con la aplicación para interceptar el flujo de video en tiempo real, del cual se extraen los frames (imágenes) necesarios tanto para la inferencia como para la recolección de datos.<br><br>**Diagrama de contexto:** ver figura |
 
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
 
| Campo | Descripción |
|---|---|
| **Descripción del proceso de interacción** | *Todo lo siguiente corresponde a supuestos de Sprint 0, sujetos a validación con el equipo:*<br><br>1. El usuario abre la aplicación, que se apoya en el sistema de accesibilidad ya presente en su celular (lector de pantalla y gestos táctiles, tipo TalkBack/VoiceOver) para navegar los controles por voz.<br>2. El usuario activa la cámara y toma una foto de su entorno. El mecanismo exacto de activación (gesto, botón físico, comando de voz) queda pendiente de definir.<br>3. La aplicación envía la imagen al servidor.<br>4. El servidor procesa la imagen con el modelo de IA y estima la ubicación (coordenadas e interpretación del lugar).<br>5. El resultado regresa a la aplicación, que lo convierte en audio (texto a voz) y se lo comunica al usuario de forma inmediata. |
| **Glosario de términos** | • **Geolocalización visual:** técnica para estimar la ubicación de una persona a partir de una imagen, en vez de usar GPS.<br>• **Dataset:** conjunto de imágenes con sus metadatos (bloque, piso, coordenadas) usado para entrenar el modelo.<br>• **Modelo de IA:** sistema entrenado capaz de reconocer patrones visuales y asociarlos a una ubicación.<br>• **Entrenamiento:** proceso de ajustar el modelo usando el dataset para que aprenda a reconocer lugares.<br>• **Validación:** proceso de medir qué tan preciso es el modelo comparando su predicción contra la ubicación real.<br>• **Coordenadas (latitud/longitud):** valores numéricos que representan una posición geográfica específica.<br>• **Inferencia:** momento en que el modelo ya entrenado recibe una foto nueva y devuelve una predicción de ubicación.<br>• **API / servidor de inferencia:** componente que recibe la imagen desde la app y devuelve la respuesta procesada.<br>• **Texto a voz (TTS):** tecnología que convierte texto en audio, usada para comunicarle la ubicación al usuario.<br>• **Accesibilidad:** prácticas de diseño que permiten que la app sea usable por personas con discapacidad visual (lectores de pantalla, gestos, audio).<br>• **ML Kit:** kit de herramientas de Google para tareas de visión en el dispositivo, entre ellas detección y seguimiento de objetos; evaluado y descartado como solución central del proyecto. |
 