# Workflows

<img width="640" height="256" src="https://github.com/user-attachments/assets/58e8206a-4b65-45c5-aa90-38b0fbb3af58" alt="Logo n8n" style="display: block; margin: 0 auto;">

El directorio **`workflows/`** contiene todos los flujos de trabajo de n8n utilizados durante el desarrollo del proyecto.

## Estructura del Directorio

```
workflows/
├── canned-responses/
│   ├── chatbot-whatsapp.json
│   ├── create-question-embedding-webhook.json
|   └── experimental/
|       ├── multiturn/
|       |   ├── rag_query_ollama_ccad-memory-gen-V1.json
|       |   └── rag_query_ollama_ccad-memory-gen-V2.json
│       ├── scored-gated-rag/
│       |   ├── score-gated-rag-v1.json
│       |   ├── score-gated-rag-v2.json
│       |   └── score-gated-rag-v2-secure.json
|       ├── chatbot-telegram.json
|       ├── create-question-embedding.json
|       ├── create-question-embedding-via-admin.json
|       ├── telegram-faq-bot.json
|       ├── telegram-faq-bot-threshold.json
|       └── telegram-faq-bot-rate-limit.json
├── evaluation/
│   ├── embeddings/
|   |   ├── embedding_metrics.json
|   |   ├── embedding_latency.json
|   |   └── embedding_generate_traces.json
|   ├── helpers/
|   |   ├── RAG_no_memory.json
|   |   ├── get_execution_info.json
|   |   ├── save_metrics.json
|   |   └── save_traces_to_langfuse.json
|   ├── scored-gated-rag/
|   |   ├── evaluation_metrics_accuracy+wildbench.json
|   |   ├── evaluation_metrics_accuracy.json
|   |   ├── evaluation_wildbench.json
|   |   ├── generate_traces_score-gated-rag-v1.json
|   |   ├── generate_traces_score-gated-rag-v2.json
|   |   └── generate_traces_score-gated-rag-v2-multiturno.json
│   ├── evaluation_metrics.json
|   ├── generate_traces.json
|   ├── generate_traces_threshold.json
|   ├── generate_traces_v2.json
|   └── generate_traces_v3.json
└── rag/
    ├── rag_ingestion.json
    ├── rag_query.json
    └── rag_query_ollama_ccad.json
```

El directorio se divide de acuerdo a la **lógica usada para responder** y su **propósito** (operativo o de evaluación):
* **`canned-responses/`**: workflows que responden con **respuestas predefinidas** y revisadas, extraídas de una base de datos vectorial usando búsqueda semántica.
    * Contiene la versión de **producción**.
* **`rag/`**: workflows que conforman una **prueba de concepto** donde se utiliza la consulta del usuario para extraer información relevante para responderla, de una base de datos vectorial, y **generar la respuesta** con el contexto recuperado.
* **`evaluation/`**: workflows para **calcular métricas, probar y validar** el funcionamiento del sistema.


### [`canned-responses/`](https://github.com/mit0110/chatbot_famaf/tree/main/workflows/canned-responses) (respuestas predefinidas)

Dentro de este directorio encontraremos:

* Una carpeta **`experimental/`** que contiene iteraciones anteriores, flujos de prueba o usados en experimentos.
* Un workflow **`create-question-embedding-webhook`** para alimentar la base de conocimiento del bot, usado por el panel de administrador **en producción**.
* Un workflow **`chatbot-whatsapp`** que es la **versión de producción del bot** para WhatsApp.

#### [`experimental/`](https://github.com/mit0110/chatbot_famaf/tree/main/workflows/canned-responses/experimental)

Contiene flujos de trabajo de **prueba**, **experimentaciones** y también **iteraciones previas** que ayudaron a conformar la arquitectura final del bot de respuestas predefinidas.

> 💡 Fue creado con el objetivo de mantener la raíz del proyecto limpia y organizada, manteniendo solo las versiones finales.

Hay cuatro tipos de flujos dentro de él:

* **`telegram-faq-bot`**: workflows que reciben un mensaje vía **Telegram** y **responden** mediante algún mecanismo que depende del workflow **solo usando modelos de embeddings**, sin un LLM.

* **`create-question-embedding`**: workflows encargados de **alimentar la base de conocimiento del bot**. La mayoría procesan un archivo `.csv` con un formato específico y generan los **embeddings** para incrustarlos en la base de datos vectorial.

* **`scored-gated-rag/`**: workflows que extraen preguntas similares de la base de conocimiento y utilizan un modelo de lenguaje para **decidir si responder** (o derivar la consulta) y **qué respuesta predefinida utilizar**.

* **`multiturn/`**: workflows que usan el contexto de la conversación para **reformular la consulta usando un LLM** y **repreguntar** en caso de falta de información.

##### [`telegram-faq-bot`](https://github.com/mit0110/chatbot_famaf/blob/main/workflows/canned-responses/experimental/telegram-faq-bot.json)

![Imagen del workflow telegram-faq-bot](assets/telegram-faq-bot.png)

Es el flujo para responder más sencillo. Utiliza un **Modelo de Embedding** (p. ej., `gemini-embedding-001`) para generar el embedding de la consulta,  recupera la pregunta más cercana en **Pinecone** y responde con su respuesta asociada, **sin importar la puntuación de similitud**.

##### [`telegram-faq-bot-threshold`](https://github.com/mit0110/chatbot_famaf/blob/main/workflows/canned-responses/experimental/telegram-faq-bot-threshold.json)

![Imagen del workflow telegram-faq-bot-threshold](assets/telegram-faq-bot-threshold.png)

A diferencia de la versión simple, este flujo usa un **umbral de similitud (threshold)** para responder con un mensaje de falta de información predefinido, en lugar de lo recuperado, si la puntuación de similitud es menor que un valor establecido.

##### [`telegram-faq-bot-rate-limit`](https://github.com/mit0110/chatbot_famaf/blob/main/workflows/canned-responses/experimental/telegram-faq-bot-rate-limit.json)

![Imagen del workflow telegram-faq-bot-rate-limit](assets/telegram-faq-bot-rate-limit.png)

Extiende la versión con el umbral incorporando **Rate Limiting** con un nodo Redis para proteger los recursos. De manera que solo procesa la consulta si el usuario no excede el límite de **30 mensajes por minuto** (parámetros configurables). Si el usuario alcanza ese límite, le responde con un aviso.

##### [`chatbot-telegram`](https://github.com/mit0110/chatbot_famaf/blob/whatsapp-integration/workflows/canned-responses/experimental/chatbot-telegram.json)

![Imagen del workflow chatbot-telegram](assets/chatbot-telegram.png)

Este workflow es una **versión de producción para Telegram** conformado por la seguridad y la protección de los recursos presentes en los flujos `telegram-faq-bot-rate-limit` y `score-gated-rag-v2-secure`, aplicando un filtro para las entradas que evita: **exceso de solicitudes** y **mensajes con formatos no soportados**, informando al usuario en cada caso.

> 💡 El nodo "Establecer Campos para Rate Limiting" permite configurar la cantidad de peticiones `message_limit_per_duration` y en qué intervalo de tiempo (`duration_in_sconds`).

Si el mensaje pasa por esos filtros, utiliza un LLM (Agente RAG) para decidir si entregar al usuario una **respuesta predefinida**, un contacto para **derivar los casos sensibles** o usar un *fallback*. Una vez entregada la respuesta, **se guarda la entrada, la salida y la latencia en Langfuse** para mantener un seguimiento del chatbot.


##### [`create-question-embedding`](https://github.com/mit0110/chatbot_famaf/blob/main/workflows/canned-responses/experimental/create-question-embedding.json)

![Imagen del workflow create-question-embedding](assets/create-question-embedding.png)

Este workflow realiza la **vectorización** y la **ingesta** de las preguntas. Para eso, obtiene un archivo `.csv` desde el repositorio, extrae cada registro  y genera el **embedding** de la pregunta para almacenarlo en Pinecone, dejando como metadatos su respuesta y categoría.

##### [`scored-gated-rag/`](https://github.com/mit0110/chatbot_famaf/tree/main/workflows/canned-responses/experimental/scored-gated-rag)

En los flujos de este directorio, se reemplaza el umbral estático (*threshold*) por un **modelo de lenguaje**. El modelo analiza dinámicamente los resultados recuperados de acuerdo a la consulta recibida para decidir si la puntuación de similitud es suficiente para entregar una de las respuestas enlatadas o si debe usar un mensaje de *fallback*.

> ⚠️ Estos workflows incluyen un **filtrado de consultas sensibles** (violencia, acoso o discriminación) para brindar medios de contacto donde puedan ser atendidas por un humano.

###### [`score-gated-rag-v1`](https://github.com/mit0110/chatbot_famaf/blob/main/workflows/canned-responses/experimental/scored-gated-rag/score-gated-rag-v1.json)

![Imagen del workflow score-gated-rag-v1](assets/score-gated-rag-v1.png)

Este workflow extrae una **cierta cantidad de respuestas posibles** junto con sus respectivas **puntuaciones de similitud** desde una base de datos vectorial (Pinecone) a partir de la pregunta del usuario. A continuación, un **modelo de lenguaje evalúa** la consulta y las respuestas para:
1. **Filtrar temas sensibles**: identificar consultas que requieren derivación a un humano (p. ej., violencia, acoso o discriminación).
2. **Seleccionar respuesta**: de acuerdo con la puntuación de las respuestas decide si entrega una **respuesta enlatada** o ***fallback***.

> ⚠️ **Problema encontrado:** durante las pruebas de esta versión, se descubrió que el agente, al procesar el texto completo de las respuestas, cambiaba o eliminaba los enlaces. Además, el uso de nodos *Edit Fields (Set)* para establecer las respuestas generaba errores de formato.

###### [`score-gated-rag-v2`](https://github.com/mit0110/chatbot_famaf/blob/main/workflows/canned-responses/experimental/scored-gated-rag/score-gated-rag-v2.json)

![Imagen del workflow score-gated-rag-v2](assets/score-gated-rag-v2.png)

Esta versión cambia ligeramente la arquitectura de decisión, los cambios principales son:
* **Manejo de respuestas**: a diferencia de la v1, el modelo de lenguaje ya no devuelve el texto completo de la respuesta. En su lugar, trabaja con **identificadores** (`response_num`) de la respuesta seleccionada. Esto garantiza que las respuestas no sean alteradas.
* **Nodos de Código**: se reemplazaron los nodos *Edit Fields (Set)* por **nodos Code**. Este cambio elimina los errores de formato.
* **Punto de corte configurable**: ahora es posible ajustar el umbral de similitud (*threshold*) para adaptarlo a diferentes modelos de embedding.

###### [`score-gated-rag-v2-secure`](https://github.com/mit0110/chatbot_famaf/blob/main/workflows/canned-responses/score-gated-rag-v2-secure.json)

![Imagen del workflow score-gated-rag-v2](assets/score-gated-rag-v2-secure.png)

La **versión v2 secure** extiende la funcionalidad de la versión 2, mejorando la **seguridad** y el **uso eficiente de los recursos**. Los cambios principales son:

1. **Filtrado de Entrada**: el flujo ahora solo procesa **mensajes de texto**. Cualquier otro tipo de mensaje (imágenes, audios, vídeos, stickers o emojis) es filtrado al principio evitando llamadas innecesarias a los modelos, respondiendo con un mensaje predeterminado solicitando el tipo adecuado.
2. **Mensaje de Errores en el Agente**: se responde con un **mensaje de error predeterminado y configurable** en caso de que el agente falle en la respuesta.

##### [`multiturn/`](https://github.com/mit0110/chatbot_famaf/tree/main/workflows/canned-responses/experimental/multiturn)

Este subdirectorio contiene workflows que utilizan un LLM para **reformular la consulta** de Telegram, incluyendo información de mensajes anteriores si el modelo la considera relevante para optimizar la búsqueda de la **respuesta enlatada** en Pinecone. Su nombre proviene de la posibilidad de generar **interacciones multi-turno** (especificamente en la v2) volviendo a preguntar cuando falte contexto para responder.

![Imagen del workflow rag_query_ollama_ccad-memory-gen-V1](assets/rag_query_ollama_ccad-memory-gen-V1.png)

* [**rag_query_ollama_ccad-memory-gen-V1.json**](https://github.com/mit0110/chatbot_famaf/blob/main/workflows/canned-responses/experimental/multiturn/rag_query_ollama_ccad-memory-gen-V1.json): reformula la pregunta del usuario usando, en caso de ayudar a la reformulación, hasta 5 mensajes previos.

![Imagen del workflow rag_query_ollama_ccad-memory-gen-V2](assets/rag_query_ollama_ccad-memory-gen-V2.png)

* [**rag_query_ollama_ccad-memory-gen-V2.json**](https://github.com/mit0110/chatbot_famaf/blob/main/workflows/canned-responses/experimental/multiturn/rag_query_ollama_ccad-memory-gen-V2.json): a diferencia de la versión anterior, ésta no solo reformula la consulta sino que además evalúa si el contexto es suficiente para responder a dicha pregunta. En caso de que no, repregunta.

#### [`create-question-embedding-webhook`](https://github.com/mit0110/chatbot_famaf/blob/main/workflows/canned-responses/create-question-emmbeding-webhook.json)

![Imagen del workflow create-question-embedding-webhook](assets/create-question-embedding-webhook.png)

A diferencia de los flujos para generar *embeddings* manualmente (haciendo clic sobre *"Execute workflow"* dentro de n8n), este workflow se ejecuta automáticamente mediante un nodo **Webhook**. Es decir, se ejecuta cada vez que recibe una petición **POST** con las preguntas a cargar en la base de conocimiento.

**Lógica de actualización:** el flujo al ejecutarse **limpia el *namespace*** de Pinecone antes de cargar las preguntas recibidas a través de la petición.

> 💡 Fue creado con el objetivo de automatizar la carga de datos directamente desde el *admin panel*.

#### [`chatbot-whatsapp`](https://github.com/mit0110/chatbot_famaf/blob/whatsapp-integration/workflows/canned-responses/chatbot-whatsapp.json)

![Imagen del workflow chatbot-whatsapp](assets/chatbot-whatsapp.png)

Este workflow es la **versión de producción para WhatsApp**. Mantiene el **filtrado de formato sobre las entradas** (solo texto) y ***Rate Limiting*** para proteger la infraestructura usada en [la versión para Telegram](https://github.com/mit0110/chatbot_famaf/blob/whatsapp-integration/workflows/canned-responses/experimental/chatbot-telegram.json). En su parte central, utiliza un modelo de lenguaje como evaluador para seleccionar la mejor respuesta predefinida, derivar casos sensibles o usar *fallback*. Además, incluye el guardado en Langfuse de la traza y envío de mensajes en caso de que suceda algún error procesando la consulta.

> 💡 El nodo *"Establecer Campos para Rate Limiting y Longitud Máxima de Entrada"* permite configurar la cantidad de peticiones `message_limit_per_duration` y en qué intervalo de tiempo (`duration_in_sconds`). Además de la longitud máxima deseada (`max_query_size`) de las consultas entrantes.

### [`evaluation/`](https://github.com/mit0110/chatbot_famaf/tree/main/workflows/evaluation) (evaluación)

Este directorio agrupa los flujos usados para **experimentación, validación y medición de métricas de desempeño** de diferentes arquitecturas.

Contenido del directorio:
* **`embeddings/`**: Contiene los workflows utilizados para evaluar y comparar diferentes modelos de *embedding*. Estos flujos fueron usados para la experimentación [*embedding benchmark*](https://docs.google.com/document/d/1EC6ADsilP3oBhF6OFeuoPqWHkgeqJGgf4ot6L1j5cTw/edit?tab=t.3c230qo5g17q#heading=h.wj3xnpx99z42), sobre la que basamos la elección del modelo de producción.
* **`score-gated-rag`**: Workflows dedicados a medir el rendimiento de las arquitecturas `score-gated-rag-vX`.
* **`generate_traces`**: Flujos que guardan información de ejecuciones de arquitecturas en Langfuse sobre un conjunto de datos para su posterior análisis.
* **`evaluation_metrics`**: Workflows que usan la información falmacenada en las trazas para calcular métricas de desempeño (como *accuracy*).

#### [`embeddings/`](https://github.com/mit0110/chatbot_famaf/tree/main/workflows/evaluation/embeddings)

Este subdirectorio contiene flujos de trabajo que juntos, conforman un **pipeline de evaluación** diseñado para evaluar el **rendimiento, la latencia y la precisión de los modelos de embedding** que forman parte del proceso de recuperación (*Retrieval*) del chatbot.

El pipeline automatiza el ciclo de vida completo: desde la ingesta en la base de datos y las consultas de prueba hasta el cálculo objetivo de métricas de calidad (*Recall@1* y *MRR@5*) y la limpieza de recursos.

##### [**`embedding_latency`**](https://github.com/mit0110/chatbot_famaf/blob/main/workflows/evaluation/embeddings/embedding_latency.json) (inicio del pipeline)

![Imagen del workflow embedding_latency](assets/embedding_latency.png)

Su objetivo es **medir el rendimiento del modelo para el proceso de ingesta**. Primero, crea un índice de Pinecone con un nombre descriptivo, luego descarga el conjunto de datos de referencia (`faq_dataset_v1.csv`) y genera los *embeddings* de las preguntas para almacenarlas en el índice creado. Finalmente, registra la **latencia** de generar e insertar los embeddings y llama al flujo `embedding_generate_traces`.

##### [**`embedding_generate_traces`**](https://github.com/mit0110/chatbot_famaf/blob/main/workflows/evaluation/embeddings/embedding_generate_traces.json)

![Imagen del workflow embedding_latency](assets/embedding_generate_traces.png)

Este flujo descarga un **conjunto de datos de prueba** desde Langfuse para simular consultas de usuarios. Para cada registro del conjunto, realiza una búsqueda por similitud (***Top-K*=5**) en Pinecone y registra información sobre la ejecución usando **OTLP** para poder calcular métricas en el siguiente flujo del pipeline. Al finalizar, elimina el índice de Pinecone y llama a `embedding_metrics`.

##### [**`embedding_metrics`**](https://github.com/mit0110/chatbot_famaf/blob/main/workflows/evaluation/embeddings/embedding_metrics.json)

![Imagen del workflow embedding_latency](assets/embedding_metrics.png)

Este flujo cruza los datos recuperados de las trazas con los valores esperados del conjunto de datos de prueba para calcular métricas de calidad (***Recall@1*** y ***MRR@5***).

> ⚠️ El resto de las métricas del embedding fueron calculadas usando [estos notebooks](https://github.com/mit0110/chatbot_famaf/tree/main/notebooks).

#### [`scored-gated-rag`](https://github.com/mit0110/chatbot_famaf/tree/main/workflows/evaluation/scored-gated-rag)

En este directorio se encuentran los flujos de evaluación para las arquitecturas `scored-gated-rag-vX`. Estos flujos incluyen algunas mejoras como un nodo de configuración donde definir el **dataset a evaluar**, la **URL de Langfuse** y el **nombre** con el que se guardarán las trazas.

La lógica de evaluación está dividida en dos fases:
* **Generación de Trazas**: Workflows encargados de ejecutar las consultas del dataset, **generar las trazas** de ejecución en Langfuse y llamar a **cualquiera de los evaluadores**.
* **Cálculo de Métricas (Evaluación)**: Flujos que procesan las trazas generadas para obtener métricas de rendimiento, tales como ***Accuracy***, ***WildBench*** (basado en [este paper](https://allenai.github.io/WildBench/WildBench_paper.pdf)) o la combinación de **ambas**.


##### `generate_traces_score-gated-rag-v1`

![Imagen del workflow generate_traces_score-gated-rag-v1](assets/generate_traces_score-gated-rag-v1.png)

Genera las trazas para la evaluación de [`score-gated-rag-v1`](https://github.com/mit0110/chatbot_famaf/blob/main/workflows/canned-responses/experimental/scored-gated-rag/score-gated-rag-v1.json)

> ⚠️ El nodo *Limit* es para pasar **una cierta cantidad de registros** del conjunto de datos, fue necesario por los límites de frecuencia del plan gratuito de las APIs de Google.

##### `generate_traces_score-gated-rag-v2`

![Imagen del workflow generate_traces_score-gated-rag-v2](assets/generate_traces_score-gated-rag-v2.png)

Genera las trazas para la evaluación de [`score-gated-rag-v2`](https://github.com/mit0110/chatbot_famaf/blob/main/workflows/canned-responses/experimental/scored-gated-rag/score-gated-rag-v2.json) y también [`score-gated-rag-v2-secure`](https://github.com/mit0110/chatbot_famaf/blob/main/workflows/canned-responses/score-gated-rag-v2-secure.json).

##### [`generate_traces_score-gated-rag-v2-multiturno`](https://github.com/mit0110/chatbot_famaf/blob/main/workflows/evaluation/scored-gated-rag/generate_traces_score-gated-rag-v2-multiturno%20.json)

![Imagen del workflow generate_traces_score-gated-rag-v2-multiturno](assets/generate_traces_score-gated-rag-v2-multiturno.png)

Genera las trazas para la **segunda versión de Scored-Gated-RAG** con soporte adicional para **manejar memoria dentro de una misma conversación**. Para utilizar este generador, el dataset multiturno asociado debe contar con un ID de conversación, lo que permite evaluar la relevancia y correcta utilización del contexto previo.

> ⚠️ El nodo *Limit* es para pasar **una cierta cantidad de registros** del conjunto de datos, fue necesario por los límites de frecuencia del plan gratuito de las APIs de Google.

##### [`evaluation_metrics_accuracy`](https://github.com/mit0110/chatbot_famaf/blob/main/workflows/evaluation/scored-gated-rag/evaluation_metrics_accuracy.json)

![Imagen del workflow evaluation_metrics_accuracy](assets/evaluation_metrics_accuracy.png)

Este flujo obtiene el **resultado de las trazas** y el **valor esperado** desde el conjunto de datos de prueba para calcular la métrica ***Accuracy***. Finalmente, registra el valor de esta métrica para cada traza en Langfuse.

##### [`evaluation_wildbench`](https://github.com/mit0110/chatbot_famaf/blob/main/workflows/evaluation/scored-gated-rag/evaluation_wildbench.json)

![Imagen del workflow evaluation_wildbench](assets/evaluation_wildbench.png)

Ejecuta **exclusivamente la evaluación del *benchmark WildBench***, sin métricas de accuracy usando un modelo **LLM como evaluador** y la lista de tareas mencionada en el [paper](https://allenai.github.io/WildBench/WildBench_paper.pdf).

##### [`evaluation_metrics_accuracy+wildbench`](https://github.com/mit0110/chatbot_famaf/blob/main/workflows/evaluation/scored-gated-rag/evaluation_metrics_accuracy+wildbench.json)

![Imagen del workflow evaluation_metrics_accuracy+wildbench](assets/evaluation_metrics_accuracy+wildbench.png)

Calcula la métrica **Accuracy** y también genera un **registro del *benchmark WildBench*** guardando ambos en Langfuse.

### [`rag/`](https://github.com/mit0110/chatbot_famaf/tree/main/workflows/rag) (Generación Aumentada por Recuperación)

Este directorio contiene una **prueba de concepto** de un Agente RAG que guarda las preguntas y respuestas en su base de conocimiento para luego extraer la información que necesita para generar la respuesta que le entregará al usuario.

El agente RAG está dividido en dos fases:

* **Fase de ingesta (`rag_ingestion`)**: Se construye la base de conocimientos del bot insertando *embeddings* de preguntas frecuentes con sus respectivas respuestas a una base de datos vectorial en Pinecone.
* **Fase de Consulta (`rag_query` y `rag_query_ollama_ccad`)**: El agente RAG que responde a las consultas que le llegan vía Telegram recuperando la información desde la base de conocimientos.

> ⚠️ Esta arquitectura permite que el chatbot **genere las respuestas** utilizando un modelo LLM. Al contrario de las versiones dentro de `canned-responses/` que usan respuestas predefinidas.

#### [`rag_ingestion`](https://github.com/mit0110/chatbot_famaf/blob/main/workflows/rag/rag_ingestion.json)

![Imgen del workflow rag_ingestion](assets/rag_ingestion.png)

Workflow que realiza la ingesta de **preguntas y respuestas** a la base de conocimiento del bot mediante un archivo CSV alojado en este repositorio. Cada registro se introduce como un documento con el contenido `Q: [pregunta] A: [respuesta]` antes de ser vectorizado y guardado en Pinecone.

#### [`rag_query`](https://github.com/mit0110/chatbot_famaf/blob/main/workflows/rag/rag_query.json)

![Imagen del workflow rag_query](assets/rag_query.png)

**Agente RAG** que responde preguntas de Telegram de manera **generativa** basándose en los documentos extraídos de Pinecone. La generación se realiza mediante Gemini.

#### [`rag_query_ollama_ccad`](https://github.com/mit0110/chatbot_famaf/blob/main/workflows/rag/rag_query_ollama_ccad.json)

![Imagen del workflow rag_query_ollama_ccad](assets/rag_query_ollama_ccad.png)

**Agente RAG** que responde preguntas de Telegram de manera **generativa** basándose en los documentos extraídos de Pinecone. La generación se realiza mediante modelos hosteados en [chat.ccad.unc.edu.ar](https://chat.ccad.unc.edu.ar/).
