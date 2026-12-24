# Phase 1 — Knowledge Base & Agent

> status: done · updated: 2026-12-24

## Objective

Build the core of the copilot: documents that can be searched by meaning, and an agent that decides how to answer.

## Deliverables

- [x] [Knowledge base](01-knowledge-base.md): how a document becomes searchable
- [x] [Agent](02-agent.md): how a question becomes an answer

## Problem statement

Simple RAG always does the same thing: search, then answer. If the search finds something unrelated, it still writes an answer, and that answer may be wrong. This phase adds the missing step: **checking the evidence first**.

| | Simple RAG | This project |
|---|---|---|
| **Path** | Always the same | Chosen for each question |
| **Weak evidence** | Answers anyway | Tries the web, then tries again |
| **Nothing found** | May make something up | Says "I couldn't find it" |

## Concepts used

| Concept | Simple meaning |
|---|---|
| Chunk | A small piece of a document, about one or two sections long |
| Embedding | A list of numbers that stands for the **meaning** of a text. Similar meanings get similar numbers |
| Vector database | A store that finds the closest embeddings quickly. Ours is Pinecone |
| Top-k | How many chunks the search returns. Ours returns 4 |
| Node and edge | A node is one step of the agent. An edge is the arrow to the next step |
| State | The agent's notepad. Every step reads it and writes to it |

## Files

| File | What it does |
|---|---|
| [`app/services/ingestion.py`](../../app/services/ingestion.py) | Reads files and cuts them into chunks |
| [`app/rag/vectorstore.py`](../../app/rag/vectorstore.py) | Makes embeddings, stores and searches them |
| [`app/rag/workflow.py`](../../app/rag/workflow.py) | The agent: 10 steps and the arrows between them |
| [`app/rag/state.py`](../../app/rag/state.py) | What the notepad holds |
| [`app/rag/llm.py`](../../app/rag/llm.py) | Connects to Groq |

## Results

- 3 documents loaded: the VPN guide, the password and MFA policy, and the project's problem statement
- 10 agent steps, 4 possible endings
- Every answer carries its sources and the steps taken

## What the next phase enables

The agent works, but only from Python. [Phase 2](../phase-2-app-and-deployment/README.md) puts an API and a website in front of it and puts it online.
