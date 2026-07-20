# Development Roadmap

The roadmap focuses on incremental learning and building. We will only introduce new concepts when the next feature requires them.

- **Phase 0**: Monorepo Foundation (Git, folder structure, `.env`).
- **Phase 1**: Backend Foundation (FastAPI skeleton, no AI).
- **Phase 2**: Database Connection (PostgreSQL, SQLAlchemy, hardcoded SQL).
- **Phase 3**: Frontend (React UI connecting to the API).
- **Phase 4**: First LLM Call (OpenAI SDK to generate SQL, no execution).
- **Phase 5**: Execute Generated SQL (Run against DB, return results).
- **Phase 6**: Schema Discovery (Introspection, extracting metadata).
- **Phase 7**: RAG (Embeddings, ChromaDB for relevant schema retrieval).
- **Phase 8**: Workflow Orchestration (LangGraph for pipeline).
- **Phase 9**: Guardrails (sqlglot for `DROP`/`UPDATE` prevention).
- **Phase 10**: Explanation Engine (Prompt chaining for explanations).
- **Phase 11**: Query Planning (Cost estimation before execution).
- **Phase 12**: Evaluation (Automated benchmarking on 100 questions).
