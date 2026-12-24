# Architecture — How the Copilot Is Built

> status: v1, matches the code · updated: 2026-12-24 · phase: 0

The [PRD](01-prd.md) explains **what** and **why**. This document explains **how**.

---

## 1. Overview

There are two separate flows:

1. **Adding knowledge.** A document is cut into small pieces and stored so it can be searched by meaning. This happens once per document.
2. **Answering.** Every question goes through the agent, which looks for evidence, checks it, and writes the answer.

---

## 2. High-level architecture

```mermaid
flowchart TB
    U["Employee's browser"]

    subgraph VERCEL["Vercel"]
        UI["1. Website<br/>React chat page"]
    end

    subgraph RENDER["Render, one Docker container"]
        API["2. API<br/>FastAPI"]
        AG["3. Agent<br/>LangGraph"]
        ING["4. Ingestion<br/>read, cut, embed"]
        AUD[("5. Audit log<br/>SQLite")]
    end

    subgraph EXT["Outside services"]
        PC[("6. Pinecone<br/>document chunks")]
        GQ["7. Groq<br/>gpt-oss-120b"]
        TV["8. Tavily<br/>web search"]
    end

    U --> UI
    UI -->|"/api/chat"| API
    UI -->|"/api/ingest, admin key"| API
    API --> AG
    API --> ING
    API -->|"save question + steps"| AUD
    AG -->|"find 4 chunks"| PC
    AG -->|"decide, check, write"| GQ
    AG -->|"only if evidence is weak"| TV
    ING -->|"store chunks"| PC
```

*Source: [`diagrams/high-level-architecture.mmd`](diagrams/high-level-architecture.mmd)*

| # | Part | Its one job |
|---|---|---|
| 1 | Website | Shows the chat, sources and steps. Knows nothing about how answers are made |
| 2 | API | The only door into the backend. Checks requests and passes them on |
| 3 | Agent | Makes the decisions and writes the answer |
| 4 | Ingestion | Turns a file into searchable pieces |
| 5 | Audit log | Remembers each question and the path taken |
| 6 | Pinecone | Finds passages with a similar **meaning** |
| 7 | Groq | Runs the language model |
| 8 | Tavily | Searches the web and returns readable text |

---

## 3. One question, end to end

```mermaid
sequenceDiagram
    autonumber
    actor E as Employee
    participant UI as Website
    participant API as API
    participant AG as Agent
    participant LLM as Groq
    participant PC as Pinecone
    E->>UI: What does VPN-408 mean?
    UI->>API: POST /api/chat
    API->>AG: ask(question)
    AG->>LLM: Company question or just chat?
    LLM-->>AG: Company question
    AG->>PC: Find the 4 closest chunks
    PC-->>AG: 4 chunks from the VPN guide
    AG->>LLM: Is this enough to answer?
    LLM-->>AG: Good
    AG->>LLM: Answer using ONLY these chunks
    LLM-->>AG: MFA timeout, approve within 60 seconds
    AG-->>API: Answer, sources, steps
    API->>API: Save to the audit log
    API-->>UI: Response
    UI-->>E: Answer with a "Private KB" badge
```

*Source: [`diagrams/request-flow.mmd`](diagrams/request-flow.mmd)*

This is the most common path. The others are in [Phase 1](../phase-1-knowledge-base-and-agent/02-agent.md).

---

## 4. Technology choices

| We chose | For | Why | What we give up |
|---|---|---|---|
| LangGraph | The agent | The steps and branches are written as a clear map, so every decision can be seen | One more library to learn |
| Groq | The language model | Very fast, with a free plan | The free plan has minute and daily limits |
| Pinecone | Storing chunks | Hosted, so documents survive when the server restarts | Depends on an outside service |
| `all-MiniLM-L6-v2` | Embeddings | Small, free, and runs on our own server | Less accurate than bigger models, and needs memory |
| Tavily | Web search | Returns clean text made for AI, not a page of links | Depends on an outside service |
| FastAPI | The API | Simple, checks input by itself, free API page at `/docs` | None worth noting here |
| SQLite | The audit log | One file, no setup | On Render's free plan the file is lost when the server restarts |

---

## 5. Failure handling

The rule: **a clear message is better than a confident wrong answer.**

| If this happens | The copilot does this |
|---|---|
| The documents do not cover the question | Searches the web and labels the answer |
| The web is not good enough either | Rewrites the question and tries once more |
| Still nothing reliable | Says so, and points to the IT Service Desk |
| Groq, Pinecone or Tavily fails | Returns error 502 with the reason. The page shows "Request failed" |
| The audit log cannot be written | Still answers. The log is a bonus, not a blocker |

---

## 6. Open questions

- Should people have to log in before asking?
- Where should the audit log live, so that it survives a restart?
- Should the bot remember earlier questions in the same chat?
