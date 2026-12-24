# Phase 2 — App & Deployment

> status: done · updated: 2026-12-24
>
> **Live site:** https://enterprise-it-rag-bot.vercel.app

## Objective

Let anyone use the agent from a browser, and update the live site by itself when the code changes.

## Deliverables

- [x] [App](01-app.md): the API and the chat website
- [x] [Deployment](02-deployment.md): how it runs online, and what the free plans cost us

## Concepts used

| Concept | Simple meaning |
|---|---|
| API | A door into the backend. The website knocks, the backend answers |
| Endpoint | One specific door, like `/api/chat` |
| Docker | A box holding the app and everything it needs, so it runs the same on any machine |
| CI/CD | When code reaches `main`, the live site rebuilds without anyone doing it by hand |
| Proxy | A go-between that passes requests along |
| Cold start | The wait while a sleeping server wakes up |

## Input, processing, output

| Step | In this phase |
|---|---|
| **Input** | A typed question, or an uploaded document |
| **Processing** | The API checks the request, runs the agent, and saves a log line |
| **Output** | An answer with a badge, its sources and the steps taken |

## Tests

Checked by hand on the live site. There are no automatic tests for the API or the website yet.

| Date | What was tried | Result |
|---|---|---|
| 17 Dec 2026 | "My VPN shows error VPN-610. How do I fix it?" typed in the chat page | Correct, from the VPN guide |
| 24 Dec 2026 | "What does VPN error VPN-408 mean?" sent to the live API | Correct, in 3.8 seconds |

## Failure scenarios

| If this happens | The app does this |
|---|---|
| The backend is asleep or down | Shows a "Backend not reachable" bar and checks again every 30 seconds |
| A question fails | Shows "Request failed" with the reason, and keeps the chat |
| The wrong admin key is used | Refuses the upload |
| The file type is not supported | Says which types are allowed |
| The user is tired of waiting | A stop button cancels the question |

## What the next phase enables

It works, but **how well?** [Phase 3](../phase-3-evaluation/README.md) measures it.
