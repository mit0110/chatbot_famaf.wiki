# Respuestas predefinidas (canned-responses )

Tenemos dos tipos de workflows:

* `telegram-faq-bot`: workflows que reciben un mensaje vía Telegram y devuelven una respuesta mediante algún mecanismo que depende del workflow.

* `create-question-embedding`: workflows encargados de recuperar la base de conocimiento del chatbot y generar los *embeddings* de su contenido en Pinecone.

  | Workflow                                                     | función                                                      |
  | :----------------------------------------------------------- | :----------------------------------------------------------- |
  | [create-question-embedding.json](https://github.com/mit0110/chatbot_famaf/blob/main/workflows/canned-responses/create-question-embedding.json) | Se utiliza para cargar la base de conocimiento del bot mediante un archivo CSV que debe estar alojado en GitHub. |
  | [create-question-embedding-via-admin.json](https://github.com/mit0110/chatbot_famaf/blob/main/workflows/canned-responses/create-question-embedding-via-admin.json) | Se utiliza para cargar la base de conocimiento del bot solicitando los datos al panel del administrador mediante un endpoint. |
  | [telegram-faq-bot.json](https://github.com/mit0110/chatbot_famaf/blob/main/workflows/canned-responses/telegram-faq-bot.json) | Recibe una consulta del usuario y devuelve la respuesta más cercana en el embedding de Pinecone. |
  | [telegram-faq-bot-threshold.json](https://github.com/mit0110/chatbot_famaf/blob/main/workflows/canned-responses/telegram-faq-bot-threshold.json) | Recibe una consulta del usuario y devuelve la respuesta más cercana en el embedding de Pinecone o una respuesta predefinida que indica que no tiene información en caso de que el puntaje del contenido recuperado sea menor a un *threshold* fijado. |
  | [telegram-faq-bot-rate-limit.json](https://github.com/mit0110/chatbot_famaf/blob/main/workflows/canned-responses/telegram-faq-bot-rate-limit.json) | Extiende el workflow anterior agregando una capa de seguridad: los recursos del bot solo se utilizan si el usuario no realizó más de 30 consultas en 1 minuto; en caso contrario, se devuelve una respuesta predefinida indicando que se alcanzó el límite de consultas por minuto. |

# Evaluación (evaluation)

# Generación Aumentada por Recuperación (RAG)

⚠️ Estas versiones permiten que el chatbot genere respuestas utilizando modelos de IA.

| Workflow                                                     | función                                                      |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| [rag_ingestion.json](https://github.com/mit0110/chatbot_famaf/blob/main/workflows/rag/rag_ingestion.json) | Se utiliza para cargar la base de conocimiento del bot mediante un archivo CSV que debe estar alojado en GitHub. |
| [rag_query.json](https://github.com/mit0110/chatbot_famaf/blob/main/workflows/rag/rag_query.json) | Agente RAG que responde preguntas de Telegram de manera generativa basándose en los resultados obtenidos del embedding de Pinecone. La generación se realiza mediante Gemini. |
| [rag_query_ollama_ccad.json](https://github.com/mit0110/chatbot_famaf/blob/main/workflows/rag/rag_query_ollama_ccad.json) | Agente RAG que responde preguntas de Telegram de manera generativa basándose en los resultados obtenidos del embedding de Pinecone. La generación se realiza mediante modelos hosteados en [chat.ccad.unc.edu.ar](https://chat.ccad.unc.edu.ar/). |
