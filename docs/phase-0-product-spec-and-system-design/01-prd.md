# PRD — Product Requirements Document

> status: v1 · updated: 2026-12-24 · phase: 0

This document explains **what** the copilot should do and **why**. The [architecture](02-architecture.md) explains how.

---

## 1. Introduction

The copilot is an IT helpdesk chatbot for a company called **NovaRetail**, with 3,000 employees. NovaRetail is fictional. It comes from the learning exercise this project is based on, "Enterprise IT Support Agentic RAG Copilot".

---

## 2. Problem Statement

- The company already has documents about VPN, passwords and MFA. Employees still raise the same tickets, because they do not know **which document** holds the answer.
- Keyword search returns a list of documents, not one clear answer.
- A normal chatbot is risky. It can sound sure of itself **even when it has no company information**.
- Some questions need current public information that no company document has.

**Goal:** fast answers that come from company documents whenever possible, always show their source, and never pretend.

---

## 3. Target Users

| Role | What they want |
|---|---|
| **Employee** | A clear answer now, without raising a ticket |
| **Admin** | To add documents and see what people ask |

---

## 4. Core Features

| # | Feature | What it means | Phase |
|---|---|---|---|
| 1 | Document search | Finds the right passage even when the words differ | 1 |
| 2 | Evidence check | Decides whether what it found is enough to answer | 1 |
| 3 | Web fallback | Searches the web when the documents are not enough | 1 |
| 4 | Honest "I don't know" | Stops and points to the IT Service Desk when nothing reliable is found | 1 |
| 5 | Sources and steps | Shows where the answer came from and how it got there | 1–2 |
| 6 | Chat website | Ask, read, and upload documents from a browser | 2 |
| 7 | Audit log | Saves each question and the path taken | 2 |
| 8 | Evaluation | Measures how good the answers are | 3 |

---

## 5. Expected Behaviour

| Someone asks | The copilot should |
|---|---|
| "My VPN shows error VPN-610" | Answer from the VPN guide and name the file |
| "What is the latest Microsoft Teams outage guidance?" | Notice the documents do not cover it, search the web, and **label the answer as external** |
| "What is the guest Wi-Fi password?" | Say it could not find it, and suggest a ticket |
| "Hi, thanks!" | Reply briefly, with no search |

---

## 6. Product Boundaries

**Version 1 does not:**

- Log users in, or limit who can ask
- Remember earlier questions in a chat
- Create tickets or change anything in company systems
- Handle many users at once (it runs on free plans)

---

## 7. Success Criteria

| Area | What success looks like | How it is checked |
|---|---|---|
| **Finds it** | The right document is in the search results | doc hit@4, MRR |
| **Decides well** | It takes the right path | Route accuracy |
| **Answers well** | Answers are correct and invent nothing | AI judge, plus a second check |

The scores are in [Phase 3](../phase-3-evaluation/01-evaluation.md).
