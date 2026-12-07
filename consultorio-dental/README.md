# Agente de consultorio dental

Asistente virtual por Telegram para un consultorio dental. Atiende al paciente a cualquier hora: informa, agenda citas, capta contactos interesados y archiva los documentos clínicos que el paciente le manda.

> Consultorio Dental Ixchel es un negocio **ficticio** creado para esta demostración.

## Qué hace

- **Informa** sobre servicios, precios, horarios, ubicación, formas de pago y políticas, consultando una base de conocimiento en Google Docs.
- **Agenda citas**: pide los datos uno a uno (nombre, teléfono, correo, motivo, fecha y hora), comprueba hueco en Google Calendar y solo entonces confirma la cita, una única vez.
- **Capta leads**: si el paciente no agenda, ofrece dejar sus datos para promociones. Los registra en Google Sheets y le envía un correo de bienvenida por Gmail.
- **Archiva documentos**: si el paciente envía una foto, imagen o PDF (receta, radiografía, diagnóstico), lo guarda en Google Drive con un nombre normalizado `Paciente_Fecha_Tipo.ext`.
- **Entiende notas de voz**: las transcribe con Whisper (Groq) antes de pasarlas al agente.
- **Se mantiene en su papel**: no da opiniones médicas, deriva las dudas clínicas a una valoración presencial y responde solo sobre el consultorio.

## Arquitectura

```mermaid
flowchart LR
    TG([Telegram Trigger]) --> SW{Switch<br/>tipo de mensaje}

    SW -->|texto| T[Texto]
    SW -->|voz| A[Descargar audio] --> OGG[Ajustar .ogg] --> GQ[Groq Whisper] --> TT[Texto transcrito]
    SW -->|foto / imagen / PDF| PD[PrepararDocumento] --> UP[Subir a Drive<br/>temporal]

    T --> IN[Entrada]
    TT --> IN
    UP --> IN

    IN --> AG[[AI Agent<br/>Claude Sonnet]]
    AG --> CL[Limpiar texto] --> OUT([Respuesta por Telegram])

    MEM[(Postgres<br/>memoria)] -.-> AG
    LLM[Anthropic<br/>Chat Model] -.-> AG

    subgraph Herramientas
        K[Conocimiento<br/>Google Docs]
        CAL1[ComprobarDisponibilidad<br/>Calendar]
        CAL2[AgendarReunion<br/>Calendar]
        LEAD[CrearLead<br/>Sheets]
        MAIL[EnviarEmail<br/>Gmail]
        DOC[GuardarDocumentoPaciente<br/>Drive]
        UTIL[Calculator · Think]
    end
    K -.-> AG
    CAL1 -.-> AG
    CAL2 -.-> AG
    LEAD -.-> AG
    MAIL -.-> AG
    DOC -.-> AG
    UTIL -.-> AG
```

### Cómo se guarda un documento

El archivo que llega por Telegram se sube primero a Drive con un nombre temporal. El agente le pregunta al paciente su nombre completo (si no lo tiene en memoria) y entonces la herramienta `GuardarDocumentoPaciente` **renombra** ese archivo con el nombre del paciente, la fecha y el tipo de documento. Así el agente decide cómo clasificarlo sin manejar el binario.

## Nodos principales

| Nodo | Función |
|---|---|
| `Telegram Trigger` + `Switch` | Recibe el mensaje y lo enruta según sea texto, audio, foto, imagen o PDF. |
| `AI Agent` | Agente con Claude Sonnet. El system prompt define identidad, objetivo, herramientas, tono y límites. |
| `Postgres Chat Memory` | Memoria por conversación (tabla `n8n_chat_consultorio_histories`). |
| `Conocimiento` | Lee el Google Doc con servicios, precios y políticas. |
| `ComprobarDisponibilidad` / `AgendarReunion` | Consultan y crean eventos en Google Calendar. |
| `CrearLead` | Añade o actualiza una fila en Google Sheets, usando el teléfono como clave. |
| `EnviarEmail` | Correo de bienvenida; el prompt obliga a usarlo solo después de `CrearLead`. |
| `GuardarDocumentoPaciente` | Renombra y archiva el documento en Drive. |
| `Limpiar Texto` | Quita Markdown y caracteres problemáticos antes de enviar a Telegram. |

## Para ponerlo en marcha

1. Importa [`AgenteConsultorio.json`](AgenteConsultorio.json) en n8n.
2. Crea las credenciales: Telegram (bot de @BotFather), Anthropic, Google (Docs, Sheets, Calendar, Drive), Gmail, Postgres y un Header Auth con tu API key de Groq.
3. Reemplaza los marcadores por tus datos:
   - `ID_DE_TU_HOJA_DE_CALCULO`: hoja con las columnas `telefono` (clave), `fecha_hora`, `nombre`, `email`, `interes`, `calificacion`, `seguimiento_enviado`, `canal`, `notas` y `reunion`.
   - `TU_CALENDARIO@group.calendar.google.com`: calendario de la agenda.
   - `ID_DE_TU_CARPETA_DE_DRIVE`: carpeta donde se archivan los documentos.
   - `notificaciones@tu-negocio.com`: correo que recibe copia de las citas.
   - URL del Google Doc de conocimiento en el nodo `Conocimiento`.
4. Sube tu propia base de conocimiento a un Google Doc; en [`conocimiento/`](conocimiento/base-conocimiento-consultorio.md) tienes un ejemplo.
5. Publica el workflow.

## Detalles de diseño

- El prompt pide **un dato por mensaje** y prohíbe repetir `AgendarReunion`, para evitar citas duplicadas.
- El agente no revela el título ni la descripción internos del evento ni rutas de archivos.
- La zona horaria del calendario está fijada en `America/Mexico_City`.
