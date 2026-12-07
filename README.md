# ai-agents-n8n

Agentes de IA conversacionales para pequeños negocios, construidos con **n8n**, **Claude** y **Telegram**. Dos casos de uso completos, con sus workflows exportados y listos para importar.

> Los negocios de los ejemplos (Consultorio Dental Ixchel y Restaurante Ka'naab') son **ficticios**, creados como demostración. Los workflows están limpios de credenciales, IDs y datos reales.

## Los agentes

| Agente | Qué resuelve | Integraciones |
|---|---|---|
| [**Consultorio dental**](consultorio-dental/) | Responde dudas de servicios y precios, agenda citas, registra pacientes interesados y archiva documentos clínicos que envía el paciente. | Telegram · Claude · Google Calendar · Sheets · Gmail · Drive · Google Docs · Groq (voz) · Postgres |
| [**Restaurante**](restaurante-reservas/) | Gestiona el ciclo completo de una reserva: crear, consultar, modificar y cancelar, con control de aforo por zona y correos de confirmación. | Telegram · Claude · NocoDB · Gmail · Google Docs · Groq (voz) · Postgres |

## Qué tienen en común

- **Texto y notas de voz.** El audio de Telegram se transcribe con Whisper (Groq) y entra al agente como si fuera texto.
- **Memoria de conversación** en Postgres, por chat, para que el agente no repita preguntas.
- **Base de conocimiento editable** en un Google Doc: el negocio cambia precios u horarios sin tocar el workflow. Hay un ejemplo de cada una en la carpeta `conocimiento/` de cada agente.
- **Herramientas con reglas claras en el prompt**: el agente pide los datos uno a uno, no repite acciones con efectos (agendar, crear reserva) y confirma antes de cerrar.
- **Salida limpia para Telegram**: un nodo de código elimina el Markdown que Telegram no renderiza.

## Estructura

```
ai-agents-n8n/
├── consultorio-dental/
│   ├── AgenteConsultorio.json
│   ├── conocimiento/base-conocimiento-consultorio.md
│   └── README.md
└── restaurante-reservas/
    ├── AgenteRestaurante.json
    ├── subworkflows/
    │   ├── Sub_CrearReserva.json
    │   ├── Sub_ObtenerReserva.json
    │   ├── Sub_ModificarReserva.json
    │   └── Sub_CancelarReserva.json
    ├── conocimiento/base-conocimiento-restaurante.md
    └── README.md
```

## Cómo usarlos

1. En n8n: **Workflows → Import from file** y carga el JSON del agente (en el restaurante, importa primero los 4 subworkflows).
2. Crea tus credenciales (Telegram, Anthropic, Google, Gmail, Postgres, Groq y, en el restaurante, NocoDB) y asígnalas a los nodos. Los JSON no incluyen ninguna.
3. Sustituye los marcadores `ID_DE_TU_…` por tus propios IDs (documento de conocimiento, hoja de cálculo, calendario, carpeta de Drive, tabla de NocoDB, subworkflows).
4. Crea la tabla de memoria en Postgres (n8n la crea sola en la primera ejecución) y publica el workflow.

Cada carpeta tiene su propio README con el diagrama del flujo y los detalles.

## Stack

n8n · Claude Sonnet (Anthropic) · Telegram Bot API · Groq Whisper · Postgres · NocoDB · Google Workspace

## Autor

**Elias Ruiz** — fundador de [ERVIA](https://www.ervia.tech), agencia de IA y automatización para PyMEs.
[LinkedIn](https://www.linkedin.com/in/eliasruizvela)
