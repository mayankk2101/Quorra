# Product Requirements Document (PRD)

## Vision
Quorra is an AI Database Engineer that helps users understand, query, and analyze relational databases safely using natural language.

## Target Audience
Business Users, Analysts, and Developers.

## Core Problems Solved
- Eliminates the need to write complex SQL for business queries.
- Prevents dangerous operations (like `DROP`, `DELETE`) by using read-only execution guardrails.
- Explains the reasoning behind a generated SQL query, rather than just returning the output, building trust.

## Initial Feature List
- **Natural Language to SQL**: Generate queries from English requests.
- **Read-Only Execution**: Safely execute queries with automated validation against destructive commands.
- **Schema Contextualization**: Automatically retrieve relevant tables/columns via semantic search to feed the LLM.
- **Explainability**: Output natural language explanations of what the generated SQL is doing (e.g., "Joined Orders with Customers").
- **Cost Estimation & Planning**: Provide an execution plan to the user prior to running heavy queries.
- **Basic Visualization**: Return simple charts (bar/pie) for aggregate results.
