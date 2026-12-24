# Evaluation — How Good Is It, and How Do We Know?

> status: first run done, RAGAS needs a re-run · updated: 2026-12-24 · phase: 3
>
> All scores come from **one run on 7 November 2026**, with 39 questions and the bot model `openai/gpt-oss-120b`.

---

## 1. Overview

```mermaid
flowchart LR
    T["39 questions<br/>with known answers"] --> B["The real bot<br/>answers them"]
    B --> S1["Find<br/>right document?"]
    B --> S2["Decide<br/>right path?"]
    B --> S3["Write<br/>right answer?"]
    S1 --> REP["Report"]
    S2 --> REP
    S3 --> REP
```

*Source: [`diagrams/evaluation-flow.mmd`](../phase-0-product-spec-and-system-design/diagrams/evaluation-flow.mmd)*

The bot works in three steps: **find** the information, **decide** the path, **write** the answer. Each step gets its own scores, so a low score shows **which step** to fix.

---

## 2. The test set

| Type | Count | What it tests |
|---|---|---|
| Single fact | 24 | "What is the minimum password length?" |
| Step by step | 4 | "How do I set up MFA?" |
| Two documents needed | 3 | "I changed my password and now the VPN fails" |
| Trick question | 2 | "Since passwords expire every **90** days..." (it is 180) |
| Real user question | 2 | Taken from the audit log |
| Not in the documents | 3 | The bot must **not** invent a policy |
| Greeting | 1 | "Thanks for the help!" |
| **Total** | **39** | |

35 of them can be answered from the documents. The search scores use only those 35.

---

## 3. Finding the information

No AI is used here. The script simply checks whether the right text came back in the 4 chunks.

| Metric | Score | The sum | In simple words |
|---|---|---|---|
| **doc hit@4** | **0.97** | 34 ÷ 35 | The right document was among the 4 results |
| **evidence recall@4** | **0.87** | 30.5 ÷ 35 | The exact sentences needed were there too. Right book **and** right page |
| **MRR** | **0.84** | 29.5 ÷ 35 | How near the top the right chunk was |
| **duplicate rate** | **0.44** | 15.5 ÷ 35 | How much of the result was repeated text. **Lower is better** |

**How MRR is worked out.** MRR means Mean Reciprocal Rank. Each question scores 1 divided by the position of the first useful chunk:

| Useful chunk was | Points each | Questions | Total |
|---|---|---|---|
| 1st | 1 | 28 | 28 |
| 2nd | 0.5 | 2 | 1 |
| 4th | 0.25 | 2 | 0.5 |
| Not found | 0 | 3 | 0 |
| | | **35** | **29.5** |

29.5 ÷ 35 = **0.84**. A perfect score is 1.

**How evidence recall is worked out.** 29 questions had all their evidence (1 point), 3 had half (0.5 points) and 3 had none. That is 30.5 points out of 35.

**About the duplicates.** In 31 of the 35 questions, half of the results were repeats, so the bot saw only 2 different chunks instead of 4. The documents were [loaded three times](../phase-1-knowledge-base-and-agent/01-knowledge-base.md#5-the-duplicate-problem).

---

## 4. Choosing the path and writing the answer

| Metric | Score | The sum | In simple words |
|---|---|---|---|
| **Route accuracy** | **0.87** | 34 ÷ 39 | It took the right path: documents, web, or just chat |
| **Citation accuracy** | **0.97** | 29 ÷ 30 | It named every file it should have. Only counts answers from the documents |
| **Keyword coverage** | **0.89** | 31 ÷ 35 | The must-have fact was in the answer, like "180 days" |
| **Correct** (AI judge) | **0.90** | 35 ÷ 39 | The answer matches the answer key |
| **Grounded** (AI judge) | **0.92** | 36 ÷ 39 | It did not invent a rule, number or step |

### Checking the judge

An AI judge can be wrong too. So all 39 answers were read again, with Claude's help, against the documents (24 Dec 2026). Three marks changed:

| Question | Judge said | Second check | Why |
|---|---|---|---|
| "summarise me the policy docs" | Correct | **Wrong** | It summarised general policies from the web, not our two documents |
| Stolen laptop and phone | Grounded | **Not grounded** | Right advice, but it invented a ticket category, "Network > Laptop Issue" |
| Contractor VPN access | Grounded | **Not grounded** | Right advice, but it added an approval step the guide does not have |

| | AI judge | After the second check |
|---|---|---|
| **Correct** | 35 of 39 (90%) | **34 of 39 (87%)** |
| **Grounded** | 36 of 39 (92%) | **34 of 39 (87%)** |

The honest summary is **"about 87 to 90% correct"**.

### By question type, after the second check

| Type | Correct |
|---|---|
| Single fact | 21 of 24 |
| Step by step | 4 of 4 |
| Two documents needed | 3 of 3 |
| Trick question | 1 of 2 |
| Real user question | 1 of 2 |
| Not in the documents | 3 of 3 |
| Greeting | 1 of 1 |

Most of these groups are very small. One question more or less changes them a lot.

---

## 5. RAGAS scores: do not use these yet

| Metric | First run | In simple words |
|---|---|---|
| Faithfulness | 0.63 | How much of the answer is backed by the text the bot found |
| Context recall | 0.74 | Whether the search brought back everything the answer key needs |
| Factual correctness | 0.59 | How well the facts match the answer key |

**Why they cannot be trusted:**

- 130 of the 276 judge calls (47%) went to `allam-2-7b`, a small model, because the better ones had used up their free daily limit. The marks in section 4 came from the same group of judges, which is why they were checked again.
- Many of its calls failed because the text was too long for it. Only 24 of the 35 questions got all three scores.

The script now sends long requests to bigger models, and the test set has shorter answer keys. It has **not been run again** since those changes. Factual correctness is also measured differently now, so the new number cannot be compared with 0.59.

---

## 6. What went wrong

| Question | What the bot did | Which step failed |
|---|---|---|
| Oldest allowed VPN version | The search missed the right line. It went to the web and gave the version of a **different product** | Find |
| "Since passwords expire every 90 days..." | It **found** the right text, but called it weak. The web answer then agreed with the wrong 90 | Decide (evidence check) |
| "According to the FDE problem statement..." | Treated as just chat, so it answered without looking anything up | Decide (router) |
| "summarise me the policy docs" | Too broad for 4 chunks. It summarised general web policies | Find |
| Which characters a password needs | Listed them all, but left out "must not contain your name". A strict mark | Write |
| MFA codes rejected **and** VPN certificate errors | Went to the web. The right cause (a wrong clock) was in the answer, but not at the top. Counted as correct | Decide |

**The pattern:** when the bot stayed with the company documents, 29 of 30 answers were marked correct. When it answered a company question any other way, only 1 of 5 was.

---

## 7. Limits of this test

- **Small and home-made.** 39 questions, written from the same 3 documents the bot uses. Real employees will ask stranger things.
- **One run.** AI answers can change a little each time, and we have not measured by how much.
- **Speed is not reported.** The middle time was 17.7 seconds, but that includes waiting for the free plan's limits. The [deployment doc](../phase-2-app-and-deployment/02-deployment.md#4-the-cost-of-free-waiting-time) has real examples.

---

## 8. Explain it in 30 seconds

> "I tested the bot with a 39-question exam built from its own documents, and scored each step on its own. Search found the right document 97% of the time. The bot took the right path 87% of the time, and about 87 to 90% of answers were correct. I did not rely only on the AI judge: a second read of all the answers lowered its score. The biggest lesson is that answers are very good when the bot trusts its documents, so the evidence check is the part to improve next."
