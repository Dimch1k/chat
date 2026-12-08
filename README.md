# chat

A local RAG (retrieval-augmented generation) chat assistant built with Spring AI, Ollama and pgvector. Documents are indexed into a Postgres/pgvector store and used as context for chat responses, with BM25-based reranking and chat history persisted per conversation.

## Stack

- Java 21, Spring Boot
- Spring AI (chat client, advisors, Ollama model provider, pgvector vector store)
- Ollama for local LLM + embedding model inference
- PostgreSQL + pgvector for document storage and similarity search
- Thymeleaf UI with server-sent events (SSE) for streaming responses

## Running locally

### 1. Start the supporting services

```bash
docker compose up -d
```

This starts:
- `postgres` (pgvector) on port `5432`
- `pgadmin` on port `5050` (default login via `.env`, see below)
- `ollama` on port `11431`, auto-pulling the chat and embedding models on first start

### 2. Configure environment variables (optional)

Copy `.env.example` to `.env` and adjust values if you want anything other than the local defaults:

```bash
cp .env.example .env
```

`docker-compose.yml` reads `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`, `PGADMIN_DEFAULT_EMAIL`, `PGADMIN_DEFAULT_PASSWORD` and `PGADMIN_PORT` from the environment (falling back to the values in `.env.example` if unset).

The Spring Boot app reads `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USERNAME` and `DB_PASSWORD` the same way (see `src/main/resources/application.properties`), so make sure they match whatever you set for the `postgres` service above.

### 3. Run the application

```bash
./mvnw spring-boot:run
```

The app listens on `http://localhost:8081`.

## Notes

- The default credentials in `.env.example` are placeholders meant for local development only — change them before exposing any of these services beyond your own machine.
- Document ingestion into the knowledge base is handled by `DocumentLoaderService`; see `src/main/resources/knowledgebase` for sample content.

## License

[MIT](LICENSE)
