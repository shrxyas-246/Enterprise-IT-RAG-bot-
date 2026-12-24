# Phase 3 — Evaluation

> status: in progress · updated: 2026-12-24
>
> **First full run: done** (7 Nov 2026). **RAGAS part: needs a re-run** with better judges.

## Objective

Replace "it seems to work" with numbers, and find out **where** it goes wrong.

## Deliverables

- [x] A test set of 39 questions with known answers
- [x] A script that runs the bot and scores it
- [x] [The results, explained](01-evaluation.md)
- [ ] Trustworthy RAGAS scores

## Problem statement

The same AI can answer well today and badly after a small change. Trying three questions by hand does not show that. An **evaluation** is an exam for the bot: the same questions every time, with the right answers written down first.

## Concepts used

| Concept | Simple meaning |
|---|---|
| Test set | The exam paper, with the answer key |
| Metric | One number that answers one question, such as "did it find the right document?" |
| AI judge | Another AI that marks the answers against the answer key |
| Grounded | Every statement is backed by the evidence. Nothing is invented |
| RAGAS | A ready-made library of metrics for RAG systems |

## Results in short

| Part | Main score | Verdict |
|---|---|---|
| Finding information | 34 of 35 right documents (97%) | Strong |
| Choosing the path | 34 of 39 (87%) | The main weak spot |
| Answering | 34 to 35 of 39 correct (87–90%) | Good, when it uses the company documents |

**The most useful finding:** when the bot answered from company documents, **29 of 30** answers were marked correct. Most mistakes happened when it left the documents even though the answer was there.

## What the next step enables

These scores are the **baseline**. After any change, run the same exam again and compare.
