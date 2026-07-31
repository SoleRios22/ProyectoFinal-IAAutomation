# Ecosistema de Automatización IA — Triage de Consultas de Compradores de Hacienda

Proyecto final del curso de Automatización IA. Sistema que recibe consultas de compradores interesados en lotes de hacienda por Gmail, las clasifica automáticamente con un modelo de lenguaje, verifica que los datos estén completos, espera aprobación humana antes de responder, y entrega la respuesta al comprador dentro del mismo hilo de mail — todo sin intervención manual salvo el punto de control humano.

## Índice

- [Caso de uso](#caso-de-uso)
- [Arquitectura](#arquitectura)
- [Stack tecnológico](#stack-tecnológico)
- [Estructura del repositorio](#estructura-del-repositorio)
- [Base de datos (Airtable)](#base-de-datos-airtable)
- [Lógica del flujo (n8n)](#lógica-del-flujo-n8n)
- [Manejo de errores](#manejo-de-errores)
- [Validación humana (HITL)](#validación-humana-hitl)
- [Plan de pruebas](#plan-de-pruebas)
- [Cómo replicar el flujo](#cómo-replicar-el-flujo)
- [Checklist de seguridad](#checklist-de-seguridad)

## Caso de uso

Un productor o consignatario de hacienda recibe consultas por Gmail de compradores interesados en distintos lotes. El sistema:

1. Detecta la consulta entrante y descarta duplicados por `Gmail_ID` antes de procesar.
2. La clasifica por categoría de hacienda, cantidad, zona y prioridad (VIP / Standard) con IA.
3. Verifica que los datos estén completos.
4. Pide aprobación humana por Slack antes de contactar al comprador — sin excepción, tanto para VIP como Standard.
5. Responde por Gmail dentro del mismo hilo de la consulta original (Reply, no un mail nuevo).
6. Registra todo el ciclo de vida de la consulta en Airtable.

## Arquitectura

Ver diagrama completo y detalle técnico en [`docs/Documentacion_Tecnica_Triage_Hacienda.pdf`](./docs/Documentacion_Tecnica_Triage_Hacienda.pdf).

```
WORKFLOW 1 — triage-hacienda (principal)

Gmail Trigger
   -> Filtro anti-duplicados (Airtable Search por Gmail_ID + Code)
   -> Airtable Create (Estado: Pendiente)
   -> Gemini 2.5 Flash (clasifica el mensaje, devuelve JSON)
   -> Code JS (parsea y tipa el JSON)
   -> Switch (VIP / Standard / Error de parseo)
   -> IF (datos_completos)
        -> HTTP Request a Slack (chat.postMessage, botones Aprobar/Rechazar)
        -> Merge + Edit Fields (guarda resume_url)
        -> Airtable Update (guarda Resume_URL)
        -> Wait (On Webhook Call)
        -> IF (aprobación)
             -> Aprobado: Gmail Reply (mismo hilo) + Airtable Update (Estado: Enviado)
             -> Rechazado: Airtable Update (Estado: Rechazado)
   -> Rama de datos incompletos: Airtable Update (Estado: Error)

WORKFLOW 2 — Recibir Aprobación Slack (siempre activo)

Webhook (slack-interactivity)
   -> Code JS (parsea el payload de Slack)
   -> Airtable Get a record (trae Resume_URL por recordId)
   -> HTTP Request (POST al Resume_URL, despierta el Wait del Workflow 1)

WORKFLOW 3 — Error Handler (siempre activo)

Error Trigger -> Airtable Create (tabla Errores)
Configurado como "Error Workflow" del Workflow 1: se dispara automáticamente ante cualquier fallo.
```

**APIs integradas:** Gmail (entrada y salida), Slack (notificación y aprobación vía Web API `chat.postMessage`), Airtable (memoria del sistema), Google Gemini (procesamiento de lenguaje natural).

## Stack tecnológico

| Componente | Herramienta |
|---|---|
| Orquestador | n8n Cloud (`solerios2026.app.n8n.cloud`) |
| Base de datos / memoria | Airtable |
| Procesamiento IA | Google Gemini 2.5 Flash (API gratuita) |
| Canal de entrada y salida | Gmail (Trigger + Reply en el mismo hilo) |
| Validación humana | Slack (Block Kit + interactividad, vía HTTP Request con Header Auth) |

> Se usó Gemini 2.5 Flash en lugar de Claude u OpenAI por no contar con créditos gratuitos reales disponibles en esas plataformas al momento del desarrollo. El nodo nativo de Slack no se usó por bugs con el campo `Blocks`; la notificación se implementó con un HTTP Request directo a la API de Slack.

## Estructura del repositorio

```
.
├── README.md
├── docs/
│   ├── Arquitectura_Ecosistema_IA_Triage_Hacienda.pdf
│   └── Documentacion_Tecnica_Triage_Hacienda.pdf
├── workflows/
│   ├── triage-hacienda.json
│   ├── recibir-aprobacion-slack.json
│   └── error-handler-triage-hacienda.json
├── screenshots/
│   └── (capturas de las 5 pruebas end-to-end)
└── video/
    └── demo-3min.mp4                 # o link a YouTube/Drive no listado
```

## Base de datos (Airtable)

**Link:** https://airtable.com/app8GYDdoOPtwtTfA/shra0mfzcEcotq4iN

El esquema relacional fue diseñado y luego validado dentro de Airtable con Omni, el asistente de IA nativo de la plataforma: se le describió el proceso de negocio en lenguaje natural y confirmó la estructura de tablas, campos y relaciones antes de cargar datos de prueba. Captura de esa conversación incluida en `screenshots/`.

Además, se armó un **Dashboard Ejecutivo de Consultas** (Airtable Interface) con KPIs — total de consultas, VIP vs Standard, tasa de error, consultas pendientes de aprobación — publicado con link público.

### Tabla `Consultas`

| Campo | Tipo |
|---|---|
| Nombre_Comprador | Texto |
| Email / Telefono | Email / Teléfono |
| Categoria_Hacienda | Select |
| Cantidad | Número |
| Zona_Origen | Texto |
| Mensaje_Orignal | Texto largo |
| Resumen_IA | Texto largo |
| Prioridad | Select (VIP / Standard) |
| Estado | Select (Pendiente → Procesado por IA → Esperando Aprobación → Aprobado por Humano → Enviado → Error → Rechazado) |
| Fecha | Fecha |
| Link_Cliente | Link → tabla `Clientes` |
| Resume_URL | Texto largo (usado por Workflow 2 para reanudar el Wait) |
| Gmail_ID | Texto (usado por el filtro anti-duplicados y por el Reply) |

### Tabla `Clientes`
Nombre, Email, Telefono, Historial_Notas — historial del comprador, relación inversa con `Consultas`. Forma parte del esquema validado con Omni, pero **ningún nodo del flujo la puebla o la vincula automáticamente todavía**: queda documentada como diseño para una futura iteración, no como funcionalidad implementada hoy.

### Tabla `Errores`
Fecha, Modulo_Fallido, Mensaje_Error, Resuelto.

## Lógica del flujo (n8n)

| # | Nodo | Función |
|---|---|---|
| 1 | Gmail Trigger | Dispara el flujo ante una nueva consulta (label "Triage-Hacienda") |
| 2 | Airtable Search + Code | Filtra duplicados por `Gmail_ID` antes de crear un registro nuevo |
| 3 | Airtable Create | Registra la consulta con Estado = Pendiente |
| 4 | Google Gemini Chat Model (Basic LLM Chain) | Clasifica el mensaje y devuelve JSON estructurado |
| 5 | Code (JS) | Parsea y valida el JSON, tipa los campos |
| 6 | Switch | Rutea por VIP / Standard / Error de parseo |
| 7 | IF | Verifica `datos_completos` |
| 8 | HTTP Request a Slack + Wait (On Webhook) | Notifica y pausa el flujo hasta la aprobación humana |
| 9 | IF | Rutea a Enviar o Descartar según Aprobar/Rechazar |
| 10 | Gmail Reply | Responde dentro del mismo hilo, mapeando `Gmail_ID` desde Airtable como Message ID |
| 11 | Airtable Update | Actualiza Estado = Enviado / Rechazado / Error |

### Prompt del motor de IA

```
System: Sos un asistente de triage para consultas de compradores de hacienda en una
empresa agropecuaria de Río Cuarto, Córdoba. Tu única tarea es clasificar el mensaje
y devolver JSON válido, sin texto adicional, sin explicaciones, sin markdown.

User: Analizá este mensaje de un comprador y devolvé SOLO este JSON:
{
  "categoria_hacienda": "",
  "cantidad_estimada": 0,
  "zona": "",
  "prioridad": "VIP" | "Standard",
  "datos_completos": true | false,
  "resumen": ""
}

Criterio VIP: cantidad_estimada > 50 o el mensaje menciona urgencia, exportación
o pago de contado. Si falta categoria_hacienda o cantidad_estimada, datos_completos = false.

Mensaje del comprador: {{ $json.mensaje_original }}
```

## Manejo de errores

Workflow separado, disparado por **Error Trigger** y configurado como *Error Workflow* del flujo principal en sus Settings: registra fecha, módulo y mensaje de error en la tabla `Errores` de Airtable ante cualquier fallo del Workflow 1, sin interrumpir la trazabilidad del sistema.

## Validación humana (HITL)

Se insertó un punto de control humano obligatorio antes de cualquier comunicación saliente hacia el comprador — tanto para consultas VIP como Standard con datos completos. El flujo se pausa (nodo Wait, modo *On Webhook Call*) hasta recibir una aprobación o rechazo explícito por Slack, sin consumir recursos mientras espera, y solo entonces continúa hacia el envío o el descarte.

Para que múltiples consultas puedan estar esperando aprobación en simultáneo sin interferir entre sí, el `resume_url` de cada ejecución se guarda en Airtable al momento de notificar, y el Workflow 2 lo recupera por el ID de la consulta antes de reanudar — desacoplando la recepción del click de Slack de la ejecución puntual que debe continuar.

## Plan de pruebas

Ejecutado cubriendo distintos escenarios:

1. Consulta completa → clasificación correcta (VIP o Standard según criterio).
2. Consulta con datos faltantes → rutea a rama de Estado = Error.
3. Aprobación desde Slack → reanuda la ejecución en pausa y responde por Gmail Reply en el hilo correcto.
4. Rechazo desde Slack → actualiza Estado = Rechazado sin enviar mail.
5. Mensaje duplicado (mismo `Gmail_ID`) → el filtro anti-duplicados corta la ejecución antes de crear un registro nuevo.

Capturas de cada corrida en [`screenshots/`](./screenshots).

## Cómo replicar el flujo

1. Importar los 3 JSON de `workflows/` en tu instancia de n8n.
2. Crear la base en Airtable con las tres tablas descriptas arriba y actualizar los IDs en las credenciales del nodo Airtable.
3. Configurar credenciales de Google Gemini, Gmail y Slack (Header Auth con Bearer token).
4. Configurar el Workflow 3 (Error Handler) como Error Workflow del Workflow 1, en sus Settings.
5. Publicar el Workflow 2 (Recibir Aprobación Slack) y activarlo — debe quedar siempre corriendo.
6. Activar el Workflow 1 y probar con un mensaje de ejemplo.

## Checklist de seguridad

- [x] Filtro anti-duplicados por `Gmail_ID` antes de crear un registro nuevo.
- [x] Manejo explícito de errores de parseo del JSON de la IA (no rompe la ejecución completa).
- [x] Prompt de IA dinámico, sin datos hardcodeados.
- [x] Workflow de auditoría de errores separado de la tabla principal de Consultas.
- [x] Aprobación humana obligatoria antes de cualquier envío al comprador.
- [x] API keys y credenciales ocultas en el video demo.
- [ ] Revisar que ningún token quede hardcodeado en los JSON exportados antes de subirlos (pendiente de tu verificación manual).
