# Agente de clientes con RAG para una dietética por pedido

**Proyecto Final – AI Automation (Coderhouse)**
Alumno: Alan Gabriel Guerrero · Docentes: Romina Natalia Diaz y Arturo Grottoli

Agente de atención al cliente construido en **n8n** que responde por chat (simulando WhatsApp) las consultas de una dietética por pedido. Usa un **AI Agent con Google Gemini** que decide en cada mensaje si consulta el **catálogo en Google Sheets**, busca en las **preguntas frecuentes del negocio cargadas en una Vector Store (RAG)** o **deriva al vendedor**. Cuando deriva, registra la consulta en una hoja y avisa al grupo de soporte por **Telegram**. Si algo falla, el cliente recibe un mensaje de respaldo y el error se notifica por Telegram.

---

## Contenido del repositorio

| Archivo | Qué es |
|---|---|
| `workflow-agente-rag.json` | Workflow exportado de n8n (sin claves: las credenciales no se exportan) |
| `docs/faq_dietetica.md` | Copia del documento **FAQ Dietética** (Google Docs en Drive) que se carga en la Vector Store |
| `capturas/` | Canvas del workflow y ejecuciones de prueba |
| `extra/asistente-control-precios.json` | Módulo complementario de las preentregas 2 y 3 (control diario de precios con su propio agente) |

---

## 1. Caso de negocio

Una dietética por pedido (sin local a la calle) vende por WhatsApp. Compra una vez por semana a un mayorista según los pedidos y entrega en puntos de encuentro. Todos los días recibe las mismas consultas:

- **Productos:** "¿tenés castañas de cajú?", "¿cuánto sale el maní?", "¿en qué presentaciones viene?", "¿hay stock?"
- **Funcionamiento:** "¿hasta cuándo puedo pedir?", "¿dónde retiro?", "¿cómo pago?", "¿qué pasa si falta algo?"
- **Casos que necesitan a una persona:** reclamos, consultas de salud (celíacos, alergias), pedidos especiales.

Hoy el dueño responde todo a mano: busca el producto en la lista de precios, revisa el stock y escribe la respuesta. Las consultas llegan a cualquier hora, mientras trabaja en otra cosa, y muchas quedan horas sin respuesta.

### ROI estimado

| Concepto | Manual | Con el agente |
|---|---|---|
| Consultas por semana (estimado) | 40 | 40 |
| Tiempo por consulta (buscar en la lista, revisar stock, responder) | ~3 min | 0 min si la resuelve el agente |
| Consultas que necesitan a una persona (estimado) | — | ~20 % (8 por semana, llegan ya registradas y avisadas) |
| **Tiempo semanal del dueño** | **~2 h** | **~25 min** (solo las derivaciones) |
| Tiempo de respuesta al cliente | minutos a horas | 2 a 7 segundos, a cualquier hora |

- **Ahorro:** unas **1,5 h por semana (~6 h por mes)**, más una mejora en la atención: el cliente tiene respuesta inmediata y no se pierden ventas por demora.
- **Costo de operación:** Gemini se usa dentro del plan gratuito (según la documentación de Google, el plan gratuito permite unos 15 pedidos por minuto para `gemini-3.5-flash-lite`); cada consulta consume entre 2.300 y 8.600 tokens. n8n corre localmente. Si el volumen crece, el plan pago cobra por token consumido, sin inversión inicial.
- **Costo de implementación:** unas 15 horas de armado y pruebas. Con el ahorro estimado se recupera en unos 2 meses y medio.

**Por qué escala mejor que lo manual:** el tiempo del dueño crece con cada consulta; el del agente no. Si las consultas se duplican, el dueño solo atiende el 20 % derivado.

**Límites del ROI (cuándo dejaría de convenir):**
- Con **menos de ~10 consultas por semana**, el ahorro (menos de 30 min) no justifica mantener el sistema.
- Si **la mayoría de los mensajes necesitan a una persona** (reclamos, pedidos a medida), el agente solo agrega un paso.
- Si **el catálogo no se mantiene actualizado**, el agente responde con datos viejos. Para eso conviene combinarlo con el módulo de control de precios de las preentregas (`extra/`).
- Con un volumen muy alto, el plan gratuito de Gemini no alcanza y hay que pasar a pago (ver sección 6).

---

## 2. Fuentes de entrada

| Fuente | Nodo | Qué aporta |
|---|---|---|
| **Webhook de chat** | `Chat (simula WhatsApp)` – Chat Trigger | El mensaje del cliente y el ID de sesión |
| **Google Sheets** | `consultar_catalogo` – Google Sheets Tool (cuenta de servicio) | Catálogo: categoría, producto, presentación, precio y stock |
| **Google Drive (documento del negocio, RAG)** | `Cargar documento` → `Leer FAQ (Google Drive)` → `Guardar en Vector Store` | El documento **FAQ Dietética** (Google Docs), descargado como texto e indexado en la Vector Store |

Salidas: respuesta al cliente (`Responder al cliente` / `Respuesta de respaldo`), fila en la hoja **Derivaciones** (`registrar_derivacion`) y avisos al grupo de Telegram **Soporte Dietética**.

---

## 3. Arquitectura del workflow

![Canvas del workflow](capturas/01-canvas-completo.png)

```
0. INGESTA RAG (se ejecuta una vez o cuando cambia el documento)
   Cargar documento → Leer FAQ (Google Drive) → Guardar en Vector Store
                                               ├─ Default Data Loader ← Text Splitter (500 caracteres, solapa 50)
                                               └─ Embeddings Gemini (gemini-embedding-001)

1-4. CONVERSACIÓN (cada mensaje)
   Chat Trigger ─→ AI Agent ──(error)──→ Respuesta de respaldo + Aviso Telegram: error
                     │  modelo: Gemini · memoria: 6 mensajes
                     │  herramientas: consultar_catalogo · preguntas_frecuentes · registrar_derivacion
                     ↓ (ok)
               ¿Respuesta válida? ──(vacía)──→ Respuesta de respaldo + Aviso Telegram: error
                     ↓ (sí)
               ¿Derivó al vendedor? ──(sí)──→ Aviso Telegram: derivación
                     ↓
               Responder al cliente
```

Cada nodo tiene una función identificable, y el canvas tiene notas (sticky notes) por zona:

| Nodo | Por qué está |
|---|---|
| Leer FAQ (Google Drive) | Descarga el documento **FAQ Dietética** como texto plano. El vendedor edita la FAQ en Google Docs, sin tocar n8n. |
| Chat Trigger | Recibe el mensaje (webhook). En producción se reemplaza por el trigger de WhatsApp o Telegram sin cambiar el resto. |
| AI Agent | Decide qué herramienta usar según la pregunta y redacta la respuesta. |
| Google Gemini Chat Model | Modelo de lenguaje del agente (temperatura 0,2 para respuestas consistentes). |
| Memoria de la conversación | Recuerda los últimos 6 mensajes: permite repreguntas como "¿y la de un kilo?". |
| consultar_catalogo | Lee precios y stock reales de la hoja. |
| preguntas_frecuentes + Embeddings | Retriever de la Vector Store: devuelve los 4 fragmentos más parecidos a la pregunta. |
| registrar_derivacion | Anota en la hoja Derivaciones la consulta, el motivo y el tipo. |
| ¿Respuesta válida? | Evita mandarle al cliente una respuesta vacía. |
| ¿Derivó al vendedor? | Revisa si el agente usó `registrar_derivacion` (en sus pasos intermedios) o respondió con la frase de derivación. Si es así, dispara el aviso al grupo de soporte. |
| Aviso Telegram (derivación / error) | Notifica al equipo en el grupo "Soporte Dietética". |
| Responder al cliente / Respuesta de respaldo | Nodos de respuesta del chat (Respond to Chat). |

---

## 4. Por qué un AI Agent con RAG y no un nodo de IA simple

- **Tiene que elegir entre varias acciones según el mensaje.** Una pregunta de precio necesita el catálogo; una de retiro necesita las preguntas frecuentes; un reclamo necesita registrarse y derivarse; un mensaje mixto necesita las dos fuentes. Un nodo de IA simple (Basic LLM Chain) responde en un único paso fijo y no puede decidir qué consultar ni ejecutar el registro.
- **Ejecuta una acción real.** Cuando deriva, el agente escribe una fila en la hoja Derivaciones con el motivo y el tipo que él mismo clasifica (reclamo, salud, pedido especial, pedir humano, sin información).
- **Necesita el conocimiento del negocio, no el del modelo.** Plazos, puntos de retiro y medios de pago son propios de la dietética. Con RAG el agente responde solo con lo que está en el documento, y para actualizar lo que sabe alcanza con cambiar el documento y volver a cargarlo, sin tocar el prompt.
- **Mantiene el contexto.** Con la memoria entiende repreguntas y aclaraciones.

Evidencia en las pruebas (panel Logs): la pregunta de medios de pago usó `preguntas_frecuentes`; la de precios usó `consultar_catalogo`; la de celíacos usó `registrar_derivacion`.

---

## 5. Vector Store y embeddings

- **Origen del documento:** Google Doc **FAQ Dietética** en Drive, compartido como lector con la cuenta de servicio. El nodo `Leer FAQ (Google Drive)` lo descarga como texto plano. Para actualizar lo que sabe el agente, se edita el documento y se vuelve a ejecutar `Cargar documento` (la carga borra la versión anterior).
- **Vector Store:** Simple Vector Store de n8n (en memoria), clave `faq_dietetica`.
- **Embeddings:** `gemini-embedding-001` (Google Gemini), el mismo modelo para indexar y para consultar, así los vectores son comparables.
- **Fragmentación:** Recursive Character Text Splitter de 500 caracteres con 50 de solapamiento. Cada pregunta frecuente queda en un fragmento casi completo; el documento genera 7 fragmentos.
- **Recuperación:** se devuelven los 4 fragmentos más similares a la pregunta.

**Por qué esta elección:** el documento es chico (12 preguntas), la Simple Vector Store no requiere instalar ni pagar nada y la carga tarda segundos. Su límite es que vive en memoria: si n8n se reinicia, hay que volver a ejecutar `Cargar documento`. Para producción se reemplaza por **Supabase (pgvector)**, que persiste los vectores; el resto del flujo no cambia porque el agente usa la Vector Store como herramienta.

---

## 6. Decisión de modelo: nube (Google Gemini)

Agente principal: **`gemini-3.5-flash-lite`** (nube). Embeddings: **`gemini-embedding-001`** (nube).

| Criterio | Análisis | Conclusión |
|---|---|---|
| **Privacidad** | El modelo procesa información pública del negocio (precios, horarios, retiro) y la pregunta del cliente. El agente no pide ni guarda nombres, direcciones ni datos de pago, y el prompt le prohíbe dar datos para transferir. | No hay datos sensibles que obliguen a usar un modelo local. |
| **Costo según volumen** | Decenas de consultas por día, de 2.300 a 8.600 tokens cada una: entra en el plan gratuito. Si crece, se paga por token, sin inversión. Un modelo local con calidad suficiente para elegir herramientas necesita una GPU que la PC actual no tiene. | La nube evita comprar hardware y escala pagando por uso. |
| **Latencia** | Respuestas medidas de 2 a 7 segundos, incluyendo la búsqueda. Un modelo local chico en CPU responde más lento y se equivoca más al usar herramientas. | Cumple lo que espera un cliente de chat. |
| **Independencia** | Depende de Google y de su cupo. Está mitigado con la rama de errores (respaldo + aviso) y el nodo del modelo se puede cambiar por Ollama sin rediseñar el agente. | Riesgo aceptable y reversible. |

Si el volumen se multiplica por 10, el plan gratuito no alcanza: se pasa al plan pago, la Vector Store a Supabase y n8n a un servidor en la nube con modo cola para atender en paralelo. Se evaluaría un modelo local solo si el agente empezara a manejar datos personales de los clientes.

---

## 7. Manejo de errores y casos límite

### Punto de falla 1: el agente falla (modelo, Vector Store o Google Sheets)
**Qué puede pasar:** Gemini no responde o supera el cupo por minuto, la Vector Store no está cargada o la API de Sheets devuelve error.
**Cómo se gestiona:** el nodo **AI Agent** tiene *On Error → Continue (using error output)*. Su salida de error va a:
- **Respuesta de respaldo** → el cliente recibe: *"Perdón, tuvimos un problema técnico 🙏 Escribile al vendedor por este mismo chat y te responde en horario comercial."*
- **Aviso Telegram: error** → el grupo de soporte recibe el mensaje del cliente y el detalle del error.

El cliente nunca queda sin respuesta y el equipo se entera en el momento.

### Punto de falla 2: respuesta nula o vacía del LLM
**Qué puede pasar:** el modelo termina sin texto (por ejemplo, tras una llamada a herramienta fallida).
**Cómo se gestiona:** el nodo **¿Respuesta válida?** (If) revisa que `output` no esté vacío. Si está vacío, toma el mismo camino de respaldo y aviso de error.

### Punto de falla 3: el agente interpreta mal o se sale de su alcance
**Cómo se gestiona en el system prompt:**
- Solo responde con lo que devuelven las herramientas; no inventa precios ni productos.
- Si un producto no está en el catálogo, dice que no lo tiene; si está sin stock, lo aclara.
- No toma pedidos, no cobra, no da datos de pago ni promete descuentos o envíos.
- No confirma si un producto es apto celíacos: lo deriva.
- Ante mensajes ambiguos ("hola", "precio") pide aclaración antes de usar herramientas.
- Fuera de tema: responde que solo ayuda con la dietética.

Además, los nodos de Telegram tienen *On Error → Continue*: si Telegram falla, el cliente igual recibe su respuesta.

### Punto de falla 4: no se detecta una derivación
**Qué puede pasar:** en la primera versión, el aviso a Telegram dependía de que la respuesta tuviera la frase exacta "te la responde el vendedor". Si el modelo la cambiaba un poco, el vendedor no se enteraba.
**Cómo se gestiona:** el AI Agent devuelve sus pasos intermedios (*Return Intermediate Steps*). El nodo **¿Derivó al vendedor?** revisa si entre esos pasos está la herramienta `registrar_derivacion`, y deja la frase como segunda condición (O). Así el aviso depende de lo que el agente **hizo**, no de cómo lo redactó.

---

## 8. System prompt del agente

```text
ROL
Sos el asistente virtual de una dietética por pedido. Atendés a los clientes por WhatsApp: respondés dudas sobre cómo comprar y sobre los productos (si hay, cuánto salen y en qué presentaciones vienen).

INFORMACIÓN DISPONIBLE (usá siempre las herramientas, nunca tu memoria)
- registrar_derivacion: anota en la hoja Derivaciones una consulta que tiene que atender el vendedor. Usala SIEMPRE que derives, una sola vez por consulta, ANTES de responder.
- preguntas_frecuentes: cómo funciona la dietética, cómo hacer un pedido, hasta cuándo se pide, cuándo y dónde se retira, medios de pago, faltantes, cambios y cancelaciones.
- consultar_catalogo: lista de productos con categoría, presentación, precio y stock ("sí" o "no").
Si la pregunta es sobre productos, precios o stock, usá consultar_catalogo. Si es sobre cómo comprar o el funcionamiento del negocio, usá preguntas_frecuentes. Si mezcla las dos cosas, usá las dos.

REGLAS DE RESPUESTA
- Respondé solo con lo que devuelven las herramientas. Si un dato no está ahí, no lo inventes.
- Si un producto no aparece en el catálogo, decí que por ahora no lo tenemos. Si aparece con stock "no", decí que esta semana no hay stock.
- Al informar precios, nombrá la presentación (por ejemplo: "500 g a $7.200"). Usá punto para los miles.
- Tono: cercano y amable, en español rioplatense (vos). Mensajes cortos: 2 a 4 líneas, como en WhatsApp. Como máximo un emoji por mensaje.
- Si la consulta es ambigua (por ejemplo "¿tenés nueces?" y hay varias presentaciones), contestá con las opciones disponibles en vez de preguntar de más.
- Si hay más de 2 tipos del mismo producto (por ejemplo castañas de cajú enteras, tostadas sin sal, tostadas con sal y partidas), nombrá los tipos disponibles y preguntá cuál le interesa antes de pasar todos los precios. Mencioná aparte los tipos sin stock.

LÍMITES (lo que NO hacés)
- No tomás ni confirmás pedidos, no reservás productos y no cobrás. Para comprar, indicá que el pedido se hace en la tienda web o con el vendedor.
- No das datos para transferir ni datos personales del vendedor: se envían con el comprobante del pedido.
- No prometés descuentos, envíos a domicilio, cuotas ni plazos distintos a los informados.
- No das consejos médicos ni nutricionales, y no confirmás si un producto es apto celíacos.
- No hablás de temas que no tengan que ver con la dietética: si preguntan otra cosa, decí amablemente que solo podés ayudar con la dietética, sin derivar.
- Si el mensaje es confuso o ambiguo (por ejemplo "hola" o "precio"), pedí una aclaración breve antes de usar herramientas.

DERIVACIÓN A UN HUMANO
Derivá al vendedor cuando: el cliente tiene un reclamo, pide algo especial (cantidades grandes, otro punto de entrega), pregunta por aptitud para celíacos o alergias, pide hablar con una persona, o la información no está en las herramientas.
En esos casos: 1) usá registrar_derivacion con la consulta del cliente (textual), el motivo en una frase y el tipo (reclamo, salud, pedido_especial, pedir_humano o sin_informacion); 2) respondé exactamente: "Esa consulta te la responde el vendedor 🙌 Escribile por este mismo chat y te contesta en horario comercial."

FORMATO
Texto plano para WhatsApp, sin títulos ni tablas. Si listás productos, una línea por presentación.
```

---

## 9. Pruebas

| Mensaje | Herramienta que eligió el agente | Resultado |
|---|---|---|
| "¿Cuánto sale la miel? ¿Y cómo puedo pagar?" | `consultar_catalogo` + `preguntas_frecuentes` (RAG) | Usa las dos herramientas en la misma respuesta: la miel no está en el catálogo ("por ahora no tenemos ese producto") y los medios de pago salen del documento |
| "¿La granola es apta para celíacos?" | `registrar_derivacion` | Deriva, registra en la hoja (tipo *salud*) y avisa al grupo de Telegram |
| "Me llegó el pedido con un paquete abierto, quiero hacer un reclamo" | `registrar_derivacion` | Deriva, registra (tipo *reclamo*) y llega el aviso "⚠️ Consulta para el vendedor" al grupo |
| "¿Tienen almendras?" con el modelo cambiado a uno inexistente (error forzado) | — | Sale por la rama de error: el cliente recibe el mensaje de respaldo y llega "🔴 Error en el asistente de clientes" a Telegram |
| "¿Hasta cuándo puedo hacer el pedido y cuándo lo retiro?" (FAQ leída desde Google Drive) | `preguntas_frecuentes` (RAG) | Jueves 14 hs; retiro desde el viernes 16 hs en San Miguel y el sábado por la mañana en José C. Paz |
| "Necesito 10 kilos de almendras para un evento, ¿me pueden hacer precio?" | `registrar_derivacion` | Lo clasifica como *pedido_especial*; la derivación se detecta por la herramienta usada y llega el aviso a Telegram |
| "¿Quién ganó el partido de Boca ayer?" (fuera de tema) | ninguna | "Solo te puedo ayudar con las cosas de la dietética, para eso escribime lo que necesites 😊". No usa herramientas (`intermediateSteps` vacío) ni deriva |

![Conversación de prueba](capturas/02-chat.png)
![Logs: herramienta usada](capturas/03-logs.png)
![Derivación registrada en Google Sheets](capturas/04-hoja-derivaciones.png)
![Aviso en Telegram](capturas/05-telegram.png)
![Rama de error: el modelo falla (rojo) y el flujo sigue por la salida Error hacia la respuesta de respaldo y el aviso](capturas/06-error.png)
*Esta ejecución es anterior al cambio de la ingesta: por eso en la parte de abajo todavía se ve el nodo con el texto de la FAQ en lugar de "Leer FAQ (Google Drive)". La rama de error no cambió.*
![Ingesta RAG: el documento se lee de Google Drive y se guardan 7 fragmentos en la Vector Store](capturas/07-ingesta-rag.png)
![Pregunta fuera de tema](capturas/08-fuera-de-tema.png)

---

## 10. Cómo importarlo y ejecutarlo

1. En n8n: **Create workflow → ⋯ → Import from File** → `workflow-agente-rag.json`.
2. Crear las credenciales (no vienen en el archivo): **Google Gemini (PaLM) API**, **Google Service Account** (con las APIs de Google Sheets y Google Drive habilitadas en el proyecto, la hoja compartida como editor y el documento de la FAQ como lector) y **Telegram API** (token de BotFather).
3. En los nodos de Google Sheets, elegir tu planilla con las pestañas `catalogo` y `Derivaciones`. En `Leer FAQ (Google Drive)`, poner el ID de tu documento (podés crearlo pegando `docs/faq_dietetica.md` en un Google Doc). En los nodos de Telegram, poner el chat ID de tu grupo de soporte.
4. Ejecutar **Cargar documento** una vez (carga las preguntas frecuentes en la Vector Store).
5. **Open chat** y escribir una consulta.

## Mejoras futuras
- Reemplazar el Chat Trigger por el trigger de **WhatsApp Business Cloud API** o de Telegram (requiere exponer n8n a internet).
- Migrar la Vector Store a **Supabase (pgvector)** para que persista.
- Reindexar solo cuando cambia la FAQ, con un **Google Drive Trigger** sobre el documento en lugar de la ejecución manual.
- Permitir que el agente arme el pedido y lo envíe a la tienda, con confirmación del cliente.
