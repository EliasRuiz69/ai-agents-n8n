# Agente de reservas para restaurante

Asistente virtual por Telegram que gestiona el ciclo completo de una reserva de mesa: **crear, consultar, modificar y cancelar**, con control de aforo por zona y correos de confirmación al cliente y al restaurante.

> Ka'naab' es un restaurante **ficticio** creado para esta demostración.

## Qué hace

- **Crea reservas** pidiendo los datos uno a uno (fecha y hora, personas y nombre, teléfono y correo, zona, observaciones o alergias) y devuelve un **código de reserva** (`RES-NN-AA-AAAA-MM-DD`).
- **Controla el aforo** por zona: Sala (30) y Terraza (15). Suma las personas ya reservadas en una ventana de 2 horas alrededor de la hora pedida y rechaza la reserva si no hay lugar, proponiendo otra zona, hora o fecha.
- **Consulta, modifica y cancela** a partir del código de reserva. Modificar solo permite cambiar fecha, hora y número de personas.
- **Protege contra errores**: no permite modificar reservas pasadas ni mover una reserva a una fecha pasada, y solo cancela si el código coincide con la reserva.
- **Envía correos** de confirmación, modificación y cancelación, tanto al cliente como al restaurante.
- **Responde dudas** del restaurante (menú, horarios, alérgenos, políticas) desde un Google Doc.
- **Entiende notas de voz** (Whisper en Groq).
- **Se recupera de fallos**: si el modelo devuelve un error "Bad request", limpia la memoria del chat y reintenta una vez; si vuelve a fallar, responde con un mensaje amable.

## Arquitectura

```mermaid
flowchart LR
    TG([Telegram Trigger]) --> SW{Switch}
    SW -->|texto| T[Texto]
    SW -->|voz| A[Descargar audio] --> OGG[Ajustar .ogg] --> GQ[Groq Whisper] --> TT[Texto transcrito]
    SW -->|otro| NS[Mensaje no soportado]

    T --> IN[Entrada] --> INI[InicializarIntento]
    TT --> IN
    INI --> AG[[AI Agent<br/>Claude Sonnet]]

    AG -->|ok| CL[Limpiar texto]
    AG -->|error| RE{¿Reintentar?}
    RE -->|sí| LM[LimpiarMemoria] --> INC[IncrementarIntento] --> AG
    RE -->|no| FB[Respuesta fallback] --> CL
    NS --> CL
    CL --> OUT([Respuesta por Telegram])

    MEM[(Postgres<br/>memoria)] -.-> AG

    subgraph Herramientas
        K[Conocimiento<br/>Google Docs]
        OB[ObtenerReserva]
        CR[CrearReserva]
        MO[ModificarReserva]
        CA[CancelarReserva]
    end
    K -.-> AG
    OB -.-> AG
    CR -.-> AG
    MO -.-> AG
    CA -.-> AG
```

Cada herramienta de reserva es un **subworkflow** independiente, lo que permite probarlo y modificarlo por separado.

### Crear reserva

```mermaid
flowchart LR
    S([Entrada]) --> V[VerificarAforo<br/>NocoDB]
    V --> C[CalcularAforo]
    C --> H{¿Hay lugar?}
    H -->|sí| N[CrearReserva<br/>NocoDB] --> E1[Email cliente] --> E2[Email restaurante] --> OK([Código de reserva])
    H -->|no| SD([Sin disponibilidad])
    V -.->|error| ER([Error técnico])
    N -.->|error| ER
```

### Modificar reserva

```mermaid
flowchart LR
    S([Entrada]) --> G[ObtenerReservaActual] --> F[VerificarFechaPasada] --> P{¿Fecha pasada?}
    P -->|sí| R([Rechazo])
    P -->|no| V[VerificarAforo] --> C[CalcularAforo<br/>excluye la propia reserva] --> H{¿Hay lugar?}
    H -->|sí| U[Actualizar fila] --> E1[Email cliente] --> E2[Email restaurante] --> OK([Confirmación])
    H -->|no| SD([Sin disponibilidad])
```

### Obtener y cancelar

- **Obtener**: busca por código de reserva y devuelve el Id interno con todos los datos. El prompt obliga a ejecutarlo antes de modificar o cancelar.
- **Cancelar**: lee la reserva por Id, comprueba que el código coincide, la elimina y envía los correos. Si no coincide, no se cancela nada.

## Nodos principales

| Nodo | Función |
|---|---|
| `AI Agent` | Agente con Claude Sonnet; el prompt define el flujo de preguntas y las reglas de cada operación. |
| `Postgres Chat Memory` | Memoria por chat (tabla `n8n_chat_restaurante_histories`). |
| `¿Reintentar?` + `LimpiarMemoria` | Bucle de recuperación ante errores del modelo. |
| `CrearReserva`, `ModificarReserva`, `CancelarReserva`, `ObtenerReserva` | Herramientas que ejecutan los subworkflows. |
| `Limpiar Texto` | Quita Markdown antes de enviar a Telegram. |

## Datos en NocoDB

Tabla `Reservas` con los campos: `Cliente`, `Fecha`, `Hora`, `Pax`, `Telefono`, `Email`, `Notas`, `Zona` (opciones `Sala` / `Terraza`), `Codigo Reserva` y `Fecha Creacion`.

## Para ponerlo en marcha

1. En NocoDB, crea la tabla `Reservas` con los campos anteriores.
2. En n8n, importa primero los 4 subworkflows de [`subworkflows/`](subworkflows/) y anota el ID de cada uno.
3. Importa [`AgenteRestaurante.json`](AgenteRestaurante.json) y en cada nodo de herramienta (`CrearReserva`, `ModificarReserva`, `CancelarReserva`, `ObtenerReserva`) selecciona su subworkflow; los marcadores `ID_DE_Sub_…` hay que sustituirlos.
4. Crea las credenciales: Telegram, Anthropic, Google Docs, Gmail, NocoDB, Postgres y un Header Auth con tu API key de Groq.
5. Sustituye `ID_DE_TU_WORKSPACE`, `ID_DE_TU_BASE` e `ID_DE_TU_TABLA` por los de tu NocoDB en los nodos de los subworkflows, y `notificaciones@tu-negocio.com` por el correo que recibe los avisos.
6. Sube tu base de conocimiento a un Google Doc (hay un ejemplo en [`conocimiento/`](conocimiento/base-conocimiento-restaurante.md)) y pon su URL en el nodo `Conocimiento`.
7. Ajusta las capacidades en el código de `CalcularAforo` (Sala 30, Terraza 15 y ventana de 120 minutos) a tu local y publica.

## Detalles de diseño

- El código de reserva es la única llave para consultar, modificar o cancelar, así el cliente solo accede a su propia reserva.
- `CrearReserva` se llama una sola vez por reserva para evitar duplicados.
- Al modificar, el cálculo de aforo excluye la propia reserva para que moverla no compita consigo misma.
- Las respuestas de cada subworkflow están redactadas como instrucciones para el agente (por ejemplo, "pregunta al cliente si desea otra zona"), de modo que el modelo sabe cómo continuar la conversación.
