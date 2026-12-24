# Enterprise IT Support — Agentic RAG Copilot

A chatbot that answers employees' IT questions from the company's own documents, shows where each answer came from, and says "I couldn't find it" instead of guessing.

**Live site:** https://enterprise-it-rag-bot.vercel.app (the first question after a quiet spell is slow, because the free server has to wake up)

## What it does

- Answers questions about VPN, passwords and MFA from **private company documents**
- **Checks its evidence** before answering. If the documents are not good enough, it searches the web and labels the answer as external
- Shows its **sources** and every **step** it took
- Lets an admin **add documents** (PDF, DOCX, TXT, MD) from the chat page

## How it works, in one picture

```mermaid
flowchart LR
    Q["Employee asks"] --> R{"Company<br/>question?"}
    R -->|"just chat"| D["Short reply"]
    R -->|"yes"| K["Search company<br/>documents"]
    K --> G{"Good enough<br/>evidence?"}
    G -->|"yes"| A["Answer + sources"]
    G -->|"no"| W["Search the web"]
    W --> A2["Labelled web answer,<br/>or 'I couldn't find it'"]
```

## Work

- [x] **Phase 0** — product specification & system design → [docs](docs/phase-0-product-spec-and-system-design/README.md)
- [x] **Phase 1** — knowledge base & agent → [docs](docs/phase-1-knowledge-base-and-agent/README.md)
- [x] **Phase 2** — app & deployment → [docs](docs/phase-2-app-and-deployment/README.md)
- [ ] **Phase 3** — evaluation *(first full run done, one part needs a re-run)* → [docs](docs/phase-3-evaluation/README.md)

## Results at a glance

Measured on a 39-question test set. [What each number means and how it is worked out](docs/phase-3-evaluation/01-evaluation.md).

| Question | Score |
|---|---|
| Does it find the right document? | **97%** (34 of 35) |
| Does it take the right path? | **87%** (34 of 39) |
| Is the answer correct? | **90%** by the AI judge, **87%** after a second check |
| Is the answer free of invented facts? | **92%** by the AI judge, **87%** after a second check |

## Stack

| Part | Tech |
|---|---|
| Agent | LangGraph, LangChain |
| Language model | `openai/gpt-oss-120b` on Groq |
| Knowledge base | Pinecone, with `all-MiniLM-L6-v2` embeddings |
| Web search | Tavily |
| Backend | FastAPI, SQLite for the audit log |
| Frontend | React, TypeScript, Vite, Tailwind CSS |
| Hosting | Vercel (frontend), Render with Docker (backend) |
| Evaluation | RAGAS and an AI judge |

## Run it

You need Python 3.11, Node.js 18 or newer, and free API keys from Groq, Pinecone and Tavily.

**1. Create `.env` in the project folder**

```
GROQ_API_KEY=...
PINECONE_API_KEY=...
TAVILY_API_KEY=...
ADMIN_API_KEY=choose-your-own-long-secret
```

**2. Start the backend**

```bash
pip install -r requirements.txt
python ingestion_sample.py        # loads the sample documents. Run this ONCE
uvicorn app.main:app --reload --port 8080
```

**3. Start the frontend** in a second terminal

```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:5173.

> Running the ingestion script again adds **second copies** of every document. [Why that matters](docs/phase-1-knowledge-base-and-agent/01-knowledge-base.md#5-the-duplicate-problem).

## What's real and what isn't

| Real | Not real, or not there yet |
|---|---|
| The agent, its decisions, and its sources | The company: NovaRetail and its policies are made up |
| Search over the documents and the web | Login: anyone with the link can ask questions |
| Document upload, with an admin key | Memory: each question is answered on its own |
| The test set and the scores | Load testing with many users |

## Layout

```
app/
  api/router.py          the three endpoints: health, chat, ingest
  rag/workflow.py        the agent: every step and decision
  rag/vectorstore.py     embeddings and Pinecone
  services/ingestion.py  reads files and cuts them into chunks
  services/audit.py      saves every question to SQLite
  core/config.py         all settings
data/sample_kb/          the two sample policy documents
frontend/                the chat website
docs/                    this documentation, one folder per phase
Dockerfile               how the backend is packaged
```
