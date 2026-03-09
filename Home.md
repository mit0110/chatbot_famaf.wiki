# Chatbot FaMAF

Este sistema tiene como objetivo asistir a las oficinas administrativas de la facultad en la respuesta a preguntas frecuentes a estudiantes de la universidad de manera automatizada, accesible y segura.

El chatbot actúa como una interfaz conversacional que permite a los estudiantes realizar consultas sobre normativas, calendarios académicos, trámites y procedimientos administrativos, reduciendo la carga operativa del personal y mejorando los tiempos de respuesta.

Desde el punto de vista técnico y organizacional, el sistema se diseña con tres objetivos prioritarios:
* Confiabilidad de la información: minimizar las alucinaciones propias de los modelos de lenguaje mediante el uso de fuentes controladas, validación de contexto y restricciones en la generación.
* Seguridad y privacidad: garantizar que no se exponga información sensible y que el acceso esté adecuadamente autenticado cuando corresponda.
* Bajo costo de adopción y mantenimiento: permitir una instalación simple, con requerimientos mínimos de infraestructura y sin necesidad de equipos técnicos dedicados para su operación diaria.
* Integración multiplataforma: este bot puede ser integrado tanto con Telegram como con WhatsApp, y funciona con múltiples backends como Gemini.

## Funcionalidad

El chatbot está diseñado bajo un enfoque estrictamente controlado, basado exclusivamente en respuestas previamente validadas por la institución. El sistema no genera información nueva ni improvisa contenido, sino que opera sobre un conjunto cerrado de preguntas y respuestas aprobadas.

El flujo de procesamiento comienza con la ingesta de la consulta del usuario. Esta consulta se transforma en una representación semántica (embedding) y se compara contra los embeddings almacenados en la base vectorial gestionada en Pinecone. Se obtienen las cuatro preguntas semánticamente más cercanas, junto con sus respectivas respuestas y un score de similitud que actúa como indicador de confianza.

Las respuestas recuperadas, sus scores y un conjunto de instrucciones explícitas, se envían a un modelo de lenguaje (por ejemplo, Google Gemini). El modelo no tiene libertad generativa plena: su comportamiento está estrictamente condicionado por las siguientes reglas:

En primer lugar, si el score más alto supera un umbral predefinido y la respuesta asociada efectivamente responde a la consulta del usuario, el modelo debe devolver cuál es la respuesta. El sistema final mostrará en el mensaje el texto almacenado en la base de datos, asegurando la fidelidad de las respuestas.

En segundo lugar, si los scores de similitud son bajos y las respuestas recuperadas resultan irrelevantes para la consulta, se ejecuta un mecanismo de fallback. El sistema responde con un mensaje estándar indicando que no dispone de información suficiente para responder la consulta y sugiriendo canales formales de contacto.

En tercer lugar, existe una regla de derivación obligatoria a atención humana. Si la consulta está relacionada con violencia de género, acoso (sexual, laboral o académico), discriminación, situaciones de conflicto interpersonal dentro de la facultad o denuncias de conductas inapropiadas, el sistema no intenta responder automáticamente. En estos casos, el chatbot debe emitir un mensaje de derivación hacia los canales institucionales correspondientes. Esta regla opera como salvaguarda ética y organizacional, evitando que situaciones sensibles sean tratadas por un sistema automatizado.

# Arquitectura

TODO: Diagrama de la arquitectura incluyendo todos los componentes

2. Arquitectura General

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

## n8n

## langfuse y admin panel

## otros

# Estructura del repositorio 

``` text
.
├── admin_panel/
├── data/
├── infra/
├── notebooks/
└── [workflows/](workflows)
    ├── canned_responses/
    ├── rag/
    └── evaluation/
```

**admin_panel/**
Contiene los archivos que conforman el panel de administración.

**data/**
Bases de conocimiento desarrolladas y utilizadas durante el desarrollo y evaluación del chatbot.

**infra/**
 Configuración de infraestructura y deployment (Docker, docker-compose, networking entre servicios, etc.).

**notebooks/**
Notebooks utilizados para procesar y analizar los datos de evaluación del proyecto.

[**workflows/**](workflows)
 Workflows de n8n que implementan la lógica del sistema.

- **canned_responses/**: arquitectura principal del chatbot basada en respuestas predefinidas.
- **rag/**: workflows que utilizan **Retrieval-Augmented Generation (RAG)**.  
   ⚠️ Estas versiones permiten que el chatbot genere respuestas utilizando modelos de IA.
- **evaluation/**: flujos utilizados para evaluar el comportamiento y la performance de las distintas versiones desarrolladas durante el proyecto.
