# Phase 0 — Product Specification & System Design

> status: done · updated: 2026-12-24

## Objective

Agree on **what** the copilot should do and **how** its parts fit together, before looking at any code.

## Deliverables

- [x] [PRD](01-prd.md): the problem, the users, the features and the limits
- [x] [Architecture](02-architecture.md): the parts, the flow, and why each tool was chosen
- [x] [Diagrams](diagrams): the source of every diagram in these docs

## Concepts used

| Concept | Simple meaning |
|---|---|
| LLM | A large language model. The AI that reads and writes text |
| RAG | Retrieval-Augmented Generation. **Look it up first, then answer**, like an open-book exam |
| Agent | A program where the AI also makes decisions, such as "is this enough?" or "search again" |
| Knowledge base (KB) | The company documents the bot is allowed to search |
| Hallucination | When an AI states something confidently that is not true |

## Input, processing, output

| Step | In this project |
|---|---|
| **Input** | A question from an employee, in normal words |
| **Processing** | Decide the path, look for evidence, check the evidence, write the answer |
| **Output** | An answer, its sources, and the list of steps taken |

## What the next phase enables

With the design settled, [Phase 1](../phase-1-knowledge-base-and-agent/README.md) builds the core: the searchable documents and the agent that uses them.
