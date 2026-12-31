# Northstar · Agentic AI Support Assistant

[Project index](README.md) · [GitHub profile](../README.md)

**IT support agent · December 2026 · Public source and live deployment**

[Source code](https://github.com/sampath-k26/AI-SUPPORT-ASSISTANT) · [Live application](https://ai-support-assistant-ebon.vercel.app/) · [Architecture documentation](https://github.com/sampath-k26/AI-SUPPORT-ASSISTANT/blob/main/docs/architecture.md) · [Deployment guide](https://github.com/sampath-k26/AI-SUPPORT-ASSISTANT/blob/main/docs/deployment.md)

## What I built

Northstar is a full-stack IT support assistant that answers questions from PDF troubleshooting guides, retains user context across conversations and creates support tickets after human approval. The React workspace supports streaming conversations, knowledge-base uploads, source previews, tickets and conversation history.

## Engineering decisions

- **Explicit agent workflows.** LangGraph loads saved memory, classifies the user's intent with a structured LangChain model response, and routes the request to retrieval, clarification, ticket lookup or ticket creation. A human-in-the-loop interrupt pauses ticket creation until the user approves the draft.
- **Persistent memory and recovery.** LangGraph PostgresSaver stores per-thread checkpoints in PostgreSQL. A separate user profile stores explicit facts, such as an operating system or device, across conversations. Stable request IDs and advisory locks support safe retries and avoid duplicate tickets.
- **Document-grounded responses.** The ingestion service extracts page-numbered PDF text, creates chunks and stores 1120-dimensional Gemini embeddings in pgvector. Queries retrieve accessible passages using cosine similarity. NVIDIA Nemotron generates grounded answers, and the graph validates citations before presenting them to the user.
- **Streaming and deployment.** Express streams graph progress and model responses to React through Server-Sent Events (SSE). Vercel serves the frontend and backend together, with Neon PostgreSQL for persistent data and Docker PostgreSQL for local development. Existing shared PDF vectors were migrated to Neon to reuse the index.

## Verification

- 15 automated tests passed, including graph, embedding, PDF, streaming and database integration scenarios.
- Live model and Neon-backed tests verified memory recall across conversations, persistent ticket approval after an API restart, and document-grounded answers.
- Production browser testing confirmed PDF upload and indexing, streamed RAG answers and page-level PDF citation previews.
- The GitHub repository is connected to Vercel for automatic production deployments from `main`.

**Stack** · TypeScript, React, Node.js, Express.js, LangChain, LangGraph, NVIDIA Nemotron, Gemini, PostgreSQL, pgvector, Drizzle ORM, Docker, Neon, Vercel
