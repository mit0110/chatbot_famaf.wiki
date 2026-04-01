# Chatbot FaMAF

Este sistema tiene como objetivo asistir a las oficinas administrativas de la facultad en la respuesta a preguntas frecuentes a estudiantes de la universidad de manera automatizada, accesible y segura.

El chatbot actúa como una interfaz conversacional que permite a los estudiantes realizar consultas sobre normativas, calendarios académicos, trámites y procedimientos administrativos, reduciendo la carga operativa del personal y mejorando los tiempos de respuesta.

Desde el punto de vista técnico y organizacional, el sistema se diseña con tres objetivos prioritarios:
* Confiabilidad de la información: minimizar las alucinaciones propias de los modelos de lenguaje mediante el uso de fuentes controladas, validación de contexto y restricciones en la generación.
* Seguridad y privacidad: garantizar que no se exponga información sensible y que el acceso esté adecuadamente autenticado cuando corresponda.
* Bajo costo de adopción y mantenimiento: permitir una instalación simple, con requerimientos mínimos de infraestructura y sin necesidad de equipos técnicos dedicados para su operación diaria.
* Integración multiplataforma: este bot puede ser integrado tanto con Telegram como con WhatsApp, y funciona con múltiples backends como Gemini, Ollama y OpenAI.

## Funcionalidad

El chatbot está diseñado bajo un enfoque estrictamente controlado, basado exclusivamente en respuestas previamente validadas por la institución. El sistema no genera información nueva ni improvisa contenido, sino que opera sobre un conjunto cerrado de preguntas y respuestas aprobadas.

El flujo de procesamiento comienza con la ingesta de la consulta del usuario. Esta consulta se transforma en una representación semántica (embedding) y se compara contra los embeddings almacenados en la base vectorial gestionada en Pinecone. Se obtienen las cuatro preguntas semánticamente más cercanas, junto con sus respectivas respuestas y un score de similitud que actúa como indicador de confianza.

Las respuestas recuperadas, sus scores y un conjunto de instrucciones explícitas, se envían a un modelo de lenguaje (por ejemplo, Google Gemini). El modelo no tiene libertad generativa plena: su comportamiento está estrictamente condicionado por las siguientes reglas:

En primer lugar, si el score más alto supera un umbral predefinido y la respuesta asociada efectivamente responde a la consulta del usuario, el modelo debe devolver cuál es la respuesta. El sistema final mostrará en el mensaje el texto almacenado en la base de datos, asegurando la fidelidad de las respuestas.

En segundo lugar, si los scores de similitud son bajos y las respuestas recuperadas resultan irrelevantes para la consulta, se ejecuta un mecanismo de fallback. El sistema responde con un mensaje estándar indicando que no dispone de información suficiente para responder la consulta y sugiriendo canales formales de contacto.

En tercer lugar, existe una regla de derivación obligatoria a atención humana. Si la consulta está relacionada con violencia de género, acoso (sexual, laboral o académico), discriminación, situaciones de conflicto interpersonal dentro de la facultad o denuncias de conductas inapropiadas, el sistema no intenta responder automáticamente. En estos casos, el chatbot debe emitir un mensaje de derivación hacia los canales institucionales correspondientes. Esta regla opera como salvaguarda ética y organizacional, evitando que situaciones sensibles sean tratadas por un sistema automatizado.

# Arquitectura

```mermaid
flowchart TD
    User((🧑‍🎓 Estudiante))
    n8n("⚙️ n8n <br />(chatbot-whatsapp.json)")
    Redis[(⚡ Redis)]
    Pinecone[(🧠 Pinecone)]
    LLM[🤖 Modelo de Lenguaje]
    Langfuse([📊 Langfuse])

    User -->|"1. Consulta"| n8n
    n8n -->|"2. Verifica límite de uso"| Redis
    n8n -->|"3. Recupera contexto"| Pinecone
    n8n -->|"4. Envía Prompt + Contexto"| LLM
    n8n -->|"5. Respuesta final"| User
    n8n -.->|"6. Registra métricas"| Langfuse
```

La arquitectura del sistema está compuesta por módulos desacoplados que permiten orquestar las conversaciones, conectar con sistemas de inteligencia artificial, almacenar la base de conocimiento y monitorear el comportamiento del modelo en producción. El diseño prioriza simplicidad operativa, bajo costo de mantenimiento y trazabilidad completa de las interacciones.

### n8n: Orquestación y definición del agente

n8n se utiliza como motor de orquestación del sistema. En este módulo se define la lógica del agente conversacional, incluyendo el flujo de mensajes, la construcción de prompts, la invocación de modelos y la integración con servicios externos.

n8n actúa como capa intermedia entre los canales de comunicación y los proveedores de inteligencia artificial. Recibe los mensajes provenientes de clientes como WhatsApp o Telegram, ejecuta las transformaciones necesarias y coordina las llamadas a los servicios de selección de respuesta. De esta forma, el comportamiento del agente no queda embebido en código rígido, sino que puede modificarse mediante flujos declarativos, lo que reduce el costo de evolución del sistema.

### Pinecone: Almacenamiento vectorial

Pinecone funciona como base de datos vectorial para almacenar representaciones numéricas (embeddings) de preguntas y respuestas validadas por la institución. Estas representaciones permiten realizar búsquedas semánticas sobre el contenido disponible, facilitando la recuperación de información relevante ante nuevas consultas.

El uso de una base vectorial permite eliminar la dependencia de la generación libre del modelo y permite implementar estrategias de recuperación aumentada (RAG), contribuyendo a minimizar alucinaciones y mejorar la coherencia de las respuestas.

### Panel administrativo personalizado

El sistema incluye un panel administrativo desarrollado a medida que permite gestionar el corpus de preguntas y respuestas institucionales. A través de esta interfaz es posible agregar, modificar o eliminar entradas, lo que impacta directamente en el conocimiento disponible para el chatbot.

Este componente cumple un rol clave en la gobernanza del contenido. Permite que el control del conocimiento permanezca en manos de la facultad, sin requerir intervención técnica directa en la infraestructura del agente. Además, facilita la actualización continua de la información ante cambios normativos o administrativos.

### Langfuse: Observabilidad y trazabilidad (opcional)

Langfuse se emplea para registrar y analizar las trazas generadas durante la interacción con los modelos de lenguaje. Cada llamada al LLM queda asociada a su prompt, contexto, respuesta y metadatos relevantes, lo que permite auditar el comportamiento del sistema.

Este componente es central para detectar alucinaciones, analizar degradaciones en la calidad de respuesta y comprender el impacto de cambios en prompts o configuraciones. La observabilidad no se limita a métricas de infraestructura, sino que incluye métricas semánticas y de desempeño del modelo.

# Instrucciones de instalación

Todos los servicios utilizados por el chatbot se pueden levantar utilizando el docker compose alojado en /infra 

## Servicios

| Servicio       | Descripción               | URL Local                                       |
| -------------- | ------------------------- | ----------------------------------------------- |
| **n8n**        | Workflow Automation       | http://localhost:5678                           |
| **Langfuse**   | LLM Observability         | http://localhost:3000                           |
| **FastAPI**    | Admin Panel               | http://localhost:8000                           |
| **MongoDB**    | Base de datos Admin Panel | localhost:6000                                  |
| **PostgreSQL** | Base de datos Langfuse    | localhost:5432                                  |
| **ClickHouse** | Analytics Langfuse        | localhost:8123                                  |
| **MinIO**      | Object Storage            | localhost:9090 (API) / localhost:9091 (Console) |
| **Redis**      | Cache Langfuse            | localhost:6379                                  |
| **Traefik**    | Reverse Proxy             | localhost:80 / localhost:443                    |

## Configuración

Todas las variables a setear para todos los servicios pueden configurarse utilizando el archivo .env de docker, para facilitar este paso podes encontrar en /infra un archivo .env_example donde setear todas las variables 


### Descripción de variables

#### General

| Variable                      | Descripción                                                  |
| ----------------------------- | ------------------------------------------------------------ |
| `GENERIC_TIMEZONE`            | Zona horaria para n8n y otros servicios (ej: `America/Argentina/Buenos_Aires`) |
| `NODE_FUNCTION_ALLOW_BUILTIN` | Módulos de Node.js permitidos en n8n (ej: `crypto`)          |

#### N8N y acceso externo
| Variable       | Descripción                                                  |
| -------------- | ------------------------------------------------------------ |
| `N8N_HOST`     | Host público donde se accede a n8n (ej: `subdominio.dominio.com` o `localhost`) |
| `N8N_PROTOCOL` | Protocolo usado por n8n (`http` para local, `https` cuando se expone públicamente) |
| `WEBHOOK_URL`  | URL pública base que n8n utiliza para generar webhooks (ej: `https://subdominio.dominio.com/webhook/` o `https://subdominio.dominio.com/webhook-test/` en testing) |
| `SSL_EMAIL`    | Email para generar certificados SSL con Let's Encrypt (usado por Traefik) |
| - | **En caso de usar ngrok** |
| `DOMAIN_NAME`  | Dominio base para n8n (ej: `ngrok-free.dev`) |
| `SUBDOMAIN`    | Subdominio asignado por ngrok para tu instancia |

#### Langfuse

| Variable                      | Descripción                                                  |
| ----------------------------- | ------------------------------------------------------------ |
| `NEXTAUTH_SECRET`             | Clave secreta para encriptar sesiones de login. **Importante:** usar un valor fijo para evitar errores de sesión al reiniciar |
| `NEXTAUTH_URL`                | URL donde corre Langfuse (para redirecciones de auth)        |
| `LANGFUSE_INIT_ORG_ID`        | ID único de la organización inicial (requerido para activar la inicialización) |
| `LANGFUSE_INIT_ORG_NAME`      | Nombre de la organización que se crea automáticamente al iniciar |
| `LANGFUSE_INIT_PROJECT_ID`    | ID único del proyecto inicial                                |
| `LANGFUSE_INIT_PROJECT_NAME`  | Nombre del proyecto inicial                                  |
| `LANGFUSE_INIT_USER_EMAIL`    | Email del usuario administrador inicial                      |
| `LANGFUSE_INIT_USER_NAME`     | Nombre del usuario administrador inicial                     |
| `LANGFUSE_INIT_USER_PASSWORD` | Contraseña del usuario administrador inicial (debe incluir letras, números y caracteres especiales) |

##### 🔐 Generar un NEXTAUTH_SECRET seguro

Podés generar una clave segura con OpenSSL:

```bash
openssl rand -base64 32
```

####  Admin Panel (MongoDB)

| Variable                     | Descripción                                                  |
| ---------------------------- | ------------------------------------------------------------ |
| `MONGO_INITDB_ROOT_USERNAME` | Usuario administrador que se crea al iniciar MongoDB         |
| `MONGO_INITDB_ROOT_PASSWORD` | Contraseña del usuario administrador                         |
| `MONGO_INITDB_DATABASE`      | Base de datos inicial que crea MongoDB                       |
| `MONGO_DATABASE_URL`         | Cadena de conexión que usa FastAPI para conectarse a MongoDB |
| `CLIENT_ORIGIN`              | Origen permitido para CORS (`*` permite todos, se puede restringir a la url donde accedas a n8n para mas seguridad) |

#### Formato de MONGO_DATABASE_URL

```
mongodb://<usuario>:<password>@mongo:27017/<database>?authSource=admin
```

> **Nota:** Para una prueba inicial podés usar los valores por defecto, pero se recomienda elegir contraseñas más seguras en producción.

## Uso

### Levantar todos los servicios

**Primera vez** (construye la imagen de FastAPI):

```bash
docker compose up -d --build
```

**Siguientes veces:**

```bash
docker compose up -d
```

> **Nota:** Usá `--build` cada vez que modifiques el código de FastAPI o su Dockerfile.

### Acceder a los servicios

Una vez levantados los contenedores, podés acceder a:

| Servicio        | URL                                                          | Descripción                     |
| --------------- | ------------------------------------------------------------ | ------------------------------- |
| **n8n**         | http://localhost:5678<br />  (o url de ngrok si estas utilizandolo) | Crear y gestionar workflows     |
| **Langfuse**    | http://localhost:3000                                        | Observabilidad de LLMs          |
| **Admin Panel** | http://localhost:8000/admin                                  | Panel de administración FastAPI |

### Links internos para n8n

Cuando configures credenciales o conexiones desde n8n hacia otros servicios (como Langfuse o FastAPI), usa las URLs internas de Docker:

- Para Langfuse: `http://langfuse-web:3000`
- Para FastAPI: `http://fastapi:8000`
- Para N8N: `http://n8n:5678` si estas corriendo local (o la URL de ngrok en caso de utilizar ngrok) 

Estas URLs permiten que n8n se comunique directamente con los servicios dentro de la red de Docker, evitando problemas de acceso o firewall. No uses las URLs externas (localhost) para conexiones internas entre contenedores.

Ejemplo: Al crear una credencial en n8n para Langfuse, usar `http://langfuse-web:3000` como host.

### Ver logs

```bash
# Todos los servicios
docker compose logs -f

# Un servicio específico
docker compose logs -f n8n
docker compose logs -f langfuse-web
```

### Detener servicios

```bash
docker compose down
```

### Reiniciar un servicio

```bash
docker compose restart n8n
```

## Configurar n8n con ngrok (acceso externo) o Local

Para exponer n8n a internet usando ngrok:

### 1. Modificar .env

Descomentar / comentar las variables según el modo de uso:

- ✅ **Modo local (desarrollo sin acceso externo)** → usar las variables por defecto (`localhost`)
- 🌍 **Modo externo con ngrok** → comentar las de `localhost` y descomentar las de `ngrok`

```yaml
# ------------------------------------------------------------
# MODO NGROK (usar cuando exponés con dominio público)
# ------------------------------------------------------------
# DOMAIN_NAME=ngrok-free.dev
# SUBDOMAIN=tu-subdominio-ngrok
# N8N_HOST=${SUBDOMAIN}.${DOMAIN_NAME}
# N8N_PROTOCOL=https
# WEBHOOK_URL=https://${SUBDOMAIN}.${DOMAIN_NAME}/webhook/

# ------------------------------------------------------------
# MODO LOCAL (usar cuando accedés desde http://localhost:5678)
# ------------------------------------------------------------
N8N_HOST=localhost
N8N_PROTOCOL=http
WEBHOOK_URL=http://n8n:5678/webhook/

```

⚠️ Es importante que `WEBHOOK_URL` coincida exactamente con la URL desde donde accedés a n8n, agregando `/webhook/` para webhooks en producción o `/webhook-test/` para pruebas.

### 2. Configurar .env

Asegúrate de tener configurado tu dominio de ngrok:

```bash
DOMAIN_NAME=ngrok-free.dev
SUBDOMAIN=tu-subdominio-ngrok
```

### 3. Reiniciar n8n

```bash
docker compose restart n8n
```

### 4. Ejecutar ngrok

En una terminal separada:

```bash
# Asegurate de tener configurado ngrok con tu api_key (necesario solo la primera vez)
ngrok config add-authtoken <tu_token>

# Expone el puerto de n8n al dominio obtenido en ngrok
ngrok http 5678 --domain=tu-subdominio-ngrok.ngrok-free.dev

```

### 5. Acceder a n8n

Abrí en el navegador: `https://tu-subdominio-ngrok.ngrok-free.dev`

## 📂 Estructura del repositorio
La organización de las carpetas dentro del proyecto es la siguiente:

```text
├── admin_panel/
├── data/
├── infra/
├── notebooks/
└── workflows/
    ├── canned_responses/
    ├── rag/
    └── evaluation/
```

* **`admin_panel/`**: contiene el código de la interfaz web para gestionar la base de conocimiento del bot.
* **`data/`**: almacena las bases de conocimiento y los conjuntos de datos utilizados durante el desarrollo y la evaluación del chatbot.
* **`infra/`**: agrupa todo lo relacionado con la infraestructura y el despliegue del ecosistema (archivo Docker Compose y `.env` de ejemplo para su configuración).
* **`notebooks/`**: incluye los *Jupyter Notebooks* utilizados para calcular métricas, evaluar resultados y analizar el comportamiento del sistema.
* **`workflows/`**: contiene todos los flujos exportados de n8n que implementan la lógica del sistema, divididos según su propósito:
  * **`canned_responses/`**: arquitectura de un chatbot con respuestas predefinidas (**versión de producción**).
  * **`rag/`**: flujos que implementan una arquitectura RAG (Retrieval-Augmented Generation) en una versión experimental.
  * **`evaluation/`**: flujos creados para automatizar la evaluación y calcular métricas de las distintas versiones del chatbot que se desarrollaron a lo largo del proyecto.
