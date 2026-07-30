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
