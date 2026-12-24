# Deployment — How It Runs Online

> status: live · updated: 2026-12-24 · phase: 2
>
> **Live site:** https://enterprise-it-rag-bot.vercel.app

---

## 1. Overview

The website and the backend live in two different places, both on free plans.

```mermaid
flowchart LR
    DEV["Push to main<br/>on GitHub"] -->|"rebuilds"| V["Vercel<br/>website"]
    DEV -->|"rebuilds"| R["Render<br/>backend in Docker"]
    U["Visitor"] --> V
    V -->|"passes /api requests on"| R
    R --> S["Pinecone, Groq,<br/>Tavily"]
```

*Source: [`diagrams/deployment.mmd`](../phase-0-product-spec-and-system-design/diagrams/deployment.mmd)*

| | Vercel | Render |
|---|---|---|
| **Runs** | The website | The backend |
| **Built from** | `frontend/` | `Dockerfile` |
| **Why here** | Free and fast for websites | Free, and can run Docker |
| **Updates** | On every push to `main` | On every push to `main` |

---

## 2. How the two talk to each other

Browsers block a page on one address from calling a server on another, unless that server allows it. This rule is called **CORS**. Our backend only allows `localhost`.

Instead of changing the code, Vercel works as a **proxy**. The page calls its own address, `/api/chat`, and Vercel passes the request to Render. The browser only ever sees one address, so nothing is blocked.

This rule lives in the **Vercel project settings** (the build command), not in the repo. If the project is set up again somewhere else, it has to be added again.

---

## 3. Settings

The secret values are typed into Render. They are never saved in the repo.

| Setting | Needed? | What it is |
|---|---|---|
| `GROQ_API_KEY` | Yes | For the language model |
| `PINECONE_API_KEY` | Yes | For the document store |
| `TAVILY_API_KEY` | Yes | For web search |
| `ADMIN_API_KEY` | Yes | The key for uploads. Choose your own |
| `PINECONE_INDEX_NAME`, `PINECONE_NAMESPACE`, `GROQ_MODEL`, `EMBEDDING_MODEL` | No | The code has defaults |

---

## 4. The cost of "free": waiting time

Render's free plan puts the backend to sleep after about 15 minutes with no visitors.

| Situation | Measured on the live site | Date |
|---|---|---|
| First request, server asleep | 24 seconds to wake up | 17 Dec 2026 |
| First question after waking up | 13 seconds | 17 Dec 2026 |
| Question while awake | 4 seconds | 24 Dec 2026 |

*One try each, so treat these as examples and not averages.*

The first question is slower because the embedding model is loaded at that moment.

---

## 5. The memory problem

This was the hardest part of the deployment.

- The backend loads an embedding model. The normal way uses **PyTorch**, a very large library.
- Render's free plan gives **512 MB** of memory and a tenth of a processor.
- On 6 November the build worked, but the server never finished starting.

| Date | What happened |
|---|---|
| 6 Nov 2026 | First build failed: two libraries wanted different versions of `langchain-core`. Fixed by using 1.6.6 |
| 6 Nov 2026 | The build passed, but the start timed out on the free plan |
| 27 Nov 2026 | A lighter version was merged, using **FastEmbed** in place of PyTorch. It was undone the same evening |
| 24 Dec 2026 | The live backend answers correctly |

**Still open:** the code on `main` is the PyTorch version, the one that timed out. We have not confirmed which version Render is running now. Check this on Render's Events page **before** the next code change goes live.

---

## 6. Good to know

- **Documentation changes do not need a new deploy.** Put `[skip render]` in the commit message and [Render leaves the backend alone](https://render.com/docs/deploys#skipping-an-auto-deploy).
- **The audit log and uploaded files are temporary** on the free plan. They are lost when the server restarts. The document chunks are safe, because they are in Pinecone.
