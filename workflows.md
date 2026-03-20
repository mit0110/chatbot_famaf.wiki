# Workflows

El directorio **`workflows/`** contiene todos los flujos de trabajo de n8n utilizados durante el desarrollo del proyecto.

## Estructura del Directorio

El directorio se divide de acuerdo a la **lógica usada para responder** y su **propósito** (operativo o de evaluación):
* **`canned-responses/`**: Workflows que responden con **respuestas predefinidas** y revisadas, extraídas de una base de datos vectorial usando búsqueda semántica.
    * Contiene la versión de **producción**.
* **`rag/`**: Workflows que conforman una **prueba de concepto** donde se utiliza la consulta del usuario para extraer información relevante para responderla, de una base de datos vectorial, y **generar la respuesta** con el contexto recuperado.
* **`evaluation/`**: Workflows para **calcular métricas, probar y validar** el funcionamiento del sistema.


### `canned-responses/` (respuestas predefinidas)

Hay tres tipos de workflows dentro de él:

* **`telegram-faq-bot`**: workflows que reciben un mensaje vía **Telegram** y **responden** mediante algún mecanismo que depende del workflow.

* **`create-question-embedding`**: workflows encargados de **alimentar la base de conocimiento del bot**. Procesan un archivo `.csv` con un formato específico y generan los **embeddings** para incrustarlos en la base de datos vectorial.

* **`scored-gated-rag/`**: workflows que extraen preguntas similares de la base de conocimiento y utilizan un modelo de lenguaje para **decidir si responder** (o derivar la consulta) y **qué respuesta predefinida utilizar**.


##### [`telegram-faq-bot`](https://github.com/mit0110/chatbot_famaf/blob/main/workflows/canned-responses/telegram-faq-bot.json)
![Imagen del workflow telegram-faq-bot](assets/telegram-faq-bot.png)

Es el flujo para responder más sencillo. Utiliza un **Modelo de Embedding** (p. ej., `gemini-embedding-001`) para generar el embedding de la consulta,  recupera la pregunta más cercana en **Pinecone** y responde con su respuesta asociada, **sin importar la puntuación de similitud**.

##### [`telegram-faq-bot-threshold`](https://github.com/mit0110/chatbot_famaf/blob/main/workflows/canned-responses/telegram-faq-bot-threshold.json)

![Imagen del workflow telegram-faq-bot-threshold](assets/telegram-faq-bot-threshold.png)

A diferencia de la versión simple, este flujo usa un **umbral de similitud (threshold)** para responder con un mensaje de falta de información predefinido, en lugar de lo recuperado, si la puntuación de similitud es menor que un valor establecido.

##### [`telegram-faq-bot-rate-limit`](https://github.com/mit0110/chatbot_famaf/blob/main/workflows/canned-responses/telegram-faq-bot-rate-limit.json)

![Imagen del workflow telegram-faq-bot-rate-limit](assets/telegram-faq-bot-rate-limit.png)

Extiende la versión con el umbral incorporando **Rate Limiting** con un nodo Redis para proteger los recursos. De manera que solo procesa la consulta si el usuario no excede el límite de **30 mensajes por minuto** (parámetros configurables). Si el usuario alcanza ese límite, le responde con un aviso.

##### [`create-question-embedding`](https://github.com/mit0110/chatbot_famaf/blob/main/workflows/canned-responses/create-question-embedding.json)
![Imagen del workflow create-question-embedding](assets/create-question-embedding.png)

Este workflow realiza la **vectorización** y la **ingesta** de las preguntas. Para eso, obtiene un archivo `.csv` desde el repositorio, extrae cada registro  y genera los **embeddings** de la pregunta para almacenarlos en Pinecone, dejando como metadatos su respuesta y categoría.

#### `multiturn/`

#### `scored-gated-rag/`

##### [`rag/score-gated-rag-v1`](https://github.com/mit0110/chatbot_famaf/blob/main/workflows/canned-responses/scored-gated-rag/score-gated-rag-v1.json)
![Imagen del workflow score-gated-rag-v1](assets/score-gated-rag-v1.png)

Este workflow busca las respuestas en una base de datos vectorial (Pinecone) basándose en la pregunta del usuario. Un agente de IA evalúa los resultados y, mediante un filtrado estricto por score (mínimo 0.73), decide si entrega una respuesta exacta, aplica un fallback o deriva la consulta a un humano en casos sensibles. El sistema utiliza modelos de Ollama y Gemini para procesar el lenguaje y mantener una memoria de los últimos cinco mensajes.

### `evaluation/` (evaluación)

### `rag/` (Generación Aumentada por Recuperación)

⚠️ Estas versiones permiten que el chatbot genere respuestas utilizando modelos de IA.

#### [`rag_ingestion`](https://github.com/mit0110/chatbot_famaf/blob/main/workflows/rag/rag_ingestion.json)

![Imgen del workflow rag_ingestion](assets/rag_ingestion.png)

Workflow que realiza la ingesta de **preguntas y respuestas** a la base de conocimiento del bot mediante un archivo CSV alojado en este repositorio. Cada registro se introduce como un documento con el contenido `Q: [pregunta] A: [respuesta]` antes de ser vectorizado y guardado en Pinecone.

#### [`rag_query`](https://github.com/mit0110/chatbot_famaf/blob/main/workflows/rag/rag_query.json)

![Imagen del workflow rag_query](assets/rag_query.png)

**Agente RAG** que responde preguntas de Telegram de manera **generativa** basándose en los documentos extraídos de Pinecone. La generación se realiza mediante Gemini.

#### [`rag_query_ollama_ccad`](https://github.com/mit0110/chatbot_famaf/blob/main/workflows/rag/rag_query_ollama_ccad.json)

![Imagen del workflow rag_query_ollama_ccad](assets/rag_query_ollama_ccad.png)

**Agente RAG** que responde preguntas de Telegram de manera **generativa** basándose en los documentos extraídos de Pinecone. La generación se realiza mediante modelos hosteados en [chat.ccad.unc.edu.ar](https://chat.ccad.unc.edu.ar/).
