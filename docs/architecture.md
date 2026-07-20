# Architecture and Tech Stack

## High-Level Architecture Diagram
```mermaid
graph TD
    User([User Request]) --> UI[React Frontend]
    UI --> API[FastAPI Backend]
    
    API --> IA[Intent Analyzer]
    IA --> SR[Schema Retriever]
    SR --> RAG[(ChromaDB - Schema Index)]
    SR --> RE[Reasoner]
    RE --> SG[SQL Generator - LLM]
    SG --> SV[SQL Validator - sqlglot]
    
    SV -- If Safe --> EP[Execution Planner]
    EP --> QE[Query Executor]
    QE --> DB[(PostgreSQL)]
    
    QE --> EXP[Result Explainer]
    EXP --> UI
```

## Tech Stack
- **Frontend**: React, Tailwind CSS (Simple UI, fetching API).
- **Backend**: Python, FastAPI (Fast, async, built-in validation with Pydantic).
- **LLM Integration**: OpenAI SDK (Direct API calls, no LangChain initially).
- **Database ORM**: SQLAlchemy (For connection pooling and execution).
- **Vector Search / RAG**: ChromaDB (For indexing tables, columns, and relationships).
- **SQL Parsing/Validation**: `sqlglot` (For validating ASTs and ensuring read-only queries).
- **Workflow**: LangGraph (Introduced later when complexity requires node/edge state).

## Database Choice
**Primary Database**: PostgreSQL
**Why**: PostgreSQL is the industry standard for relational databases. It has exceptional support in Python (via SQLAlchemy), provides advanced features like `information_schema` for introspection (crucial for our schema understanding), and scales easily into enterprise environments.
