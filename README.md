# Ascendra: long-term AI-assisted personal analytics

BSc thesis project, Eötvös Loránd University (ELTE), Faculty of Informatics, Budapest.

You write naturally about your weight, study time or spending. Ascendra extracts the measurable facts, stores them, and shows them on a calendar and an analysis page. You can then ask the assistant questions about your own history and get answers grounded in your own records.

> **Status:** thesis in progress. The source code is not public while the thesis is under review, but it is **available on request**, and I'm happy to talk about the project, the design choices and the results. Get in touch below.

## Three contributions

| # | Contribution | What it does |
|---|---|---|
| C1 | **Schema-validated extraction** | A JSON Schema generated from one Pydantic model constrains the LLM's output. Only a schema-valid, plausible object becomes a stored metric. |
| C2 | **Retrieval-augmented context (RAG)** | A scored, deduplicated, token-budgeted context block is built from the user's own records. Every line carries a citable record id, and the model answers only from it. |
| C3 | **Model Context Protocol (MCP)** | A real MCP server (JSON-RPC over Streamable HTTP) that the model queries for calendar and analytics data through tool calls. |

**Stack:** Python 3.12, FastAPI, SQLite (FTS5 / BM25), Pydantic, MCP, vanilla JavaScript client, pytest.

## Architecture

![Component and deployment view](images/architecture.png)

The browser never talks to the LLM provider. The API key and all stored user data live only on the backend, and every request is resolved to a user id before any data is read.

## Retrieval pipeline (C2)

![Retrieval pipeline](images/retrieval-pipeline.png)

Candidates come from a structured filter plus an FTS5 match, are scored on lexical match, domain and recency, deduplicated, and packed into a fixed token budget. If nothing scores above a threshold, the model is told there are no matching records, so it says so instead of inventing data.

## Testing and evaluation

- **173 automated tests in 12 test files** (pytest): authentication, extraction, retrieval, MCP tools, MCP protocol conformance over HTTP, the API, provider failure handling, consistency under interrupted writes and concurrency, and security (the API key never appears in responses, logs or the OpenAPI docs).
- **Evaluation harnesses** for each contribution, each writing a result file that records the provider and the retrieval parameters used.

Measured so far (offline, no API key, development machine):

| Measurement | Result |
|---|---|
| Retrieval: answering record reaches the prompt, before date recognition | 95% recent, 20% mid-range, 5% old questions |
| Retrieval: after recognising named days ("12 August", "yesterday") | 100% in every age group, with about half the context |
| Retrieval latency (median / p95) | 2.5 ms / 3.9 ms |

The 100% figure comes from 60 questions that each name a specific day, which is the case the change targets. A held-out set with date-free questions is the next step, and I don't claim general retrieval quality from this number.

Model-dependent results (extraction precision and recall, tool-selection accuracy) are still to be measured with the real model.

## What I did

I designed the architecture, wrote the requirements and UML design documents, built the system, and wrote the tests and evaluation harnesses. I used AI coding tools (Claude Code) during development and recorded where they were used.

## Let's talk

If you'd like the code, a walkthrough or a demo, message me.


Dana Al Tamimi · Budapest · [LinkedIn](https://www.linkedin.com/in/dana-altamimi-b26b0b378) · danaaltamimi@outlook.com
