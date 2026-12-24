# Agent — How a Question Becomes an Answer

> status: done · updated: 2026-12-24 · phase: 1

---

## 1. Overview

Think of a careful helpdesk worker. They first look in the company handbook. If the page does not really answer the question, they look online and tell you so. If that fails too, they say "I don't know, please raise a ticket". The agent does the same.

---

## 2. The full map

```mermaid
flowchart TD
    S(["Question"]) --> R{"Router<br/>company question?"}
    R -->|"no, just chat"| DA["Direct answer"]
    R -->|"yes"| KB["Search the documents<br/>4 chunks"]
    KB --> GK{"Is the evidence<br/>good enough?"}
    GK -->|"good"| AK["Answer from<br/>the documents"]
    GK -->|"weak"| WEB["Search the web<br/>5 results"]
    WEB --> GW{"Is the web evidence<br/>good enough?"}
    GW -->|"good"| AW["Answer from the web,<br/>labelled as external"]
    GW -->|"weak, first time"| RW["Rewrite the question"]
    RW --> KB
    GW -->|"weak again"| INS["Say: I couldn't find it,<br/>please raise a ticket"]
    DA --> E(["Done"])
    AK --> E
    AW --> E
    INS --> E
```

*Source: [`diagrams/agent-workflow.mmd`](../phase-0-product-spec-and-system-design/diagrams/agent-workflow.mmd)*

---

## 3. The steps

| Step | What it does | Uses |
|---|---|---|
| **Router** | Decides: company question, or just chat? | Groq |
| **Search documents** | Gets the 4 closest chunks | Pinecone |
| **Check documents** | Says "good" or "weak" | Groq |
| **Answer from documents** | Writes the answer using **only** those chunks, and names the files | Groq |
| **Search the web** | Gets up to 5 results | Tavily |
| **Check the web** | Says "good" or "weak" | Groq |
| **Rewrite the question** | Adds useful technical words, then starts the search again. Only once | Groq |
| **Answer from the web** | Writes the answer and says it is external | Groq |
| **Direct answer** | A short, friendly reply | Groq |
| **Not enough evidence** | A fixed message. No AI, so nothing can be invented | None |

---

## 4. The four endings

| Badge on the page | Meaning | AI calls needed |
|---|---|---|
| **Private KB** | Answered from company documents | 3 (6 if the question was rewritten) |
| **Web search** | Answered from the web | 4 (7 if the question was rewritten) |
| **Direct answer** | Just chat | 2 |
| **No reliable evidence** | Stopped honestly | 6 |

More calls means a slower answer and more of the free quota used. That is the price of checking.

---

## 5. A real example

Question: *"What is the guest Wi-Fi password for the office?"* The documents do not have it. These are the steps the bot recorded:

1. Router → KB
2. KB retrieval → 4 chunks
3. KB evidence grade → **WEAK**
4. Web search → 5 results
5. Web evidence grade → **WEAK**
6. Query rewrite → a longer version of the question
7. KB retrieval → 4 chunks
8. KB evidence grade → **WEAK**
9. Web search → 5 results
10. Web evidence grade → **WEAK**
11. Stopped → insufficient reliable evidence

A normal chatbot could have invented a password here. This one told the person to raise a ticket.

---

## 6. Design decisions

| We chose | Why | What we give up |
|---|---|---|
| Company documents first, web second | Company rules beat general advice | A little time when the web was needed anyway |
| A separate evidence check | Stops answers built on unrelated text | One extra AI call per search |
| Only one retry | Keeps the wait and the cost limited | Some hard questions could have worked on a third try |
| Temperature 0 | The AI gives steadier answers to the same question | Less varied wording |
| Recording every step | You can see **why** an answer happened | A little more data to store |

---

## 7. Known weak spots

Found during the [evaluation](../phase-3-evaluation/01-evaluation.md#6-what-went-wrong):

- The evidence check is sometimes **too strict**. It called the right passage "weak", so the bot went to the web and came back with a wrong answer.
- The router sometimes treats a question about the project as **just chat**.
- Broad requests like "summarise the policy docs" do not fit into 4 chunks.
- Each question stands alone. "And how do I fix that?" does not work, because the bot does not see the earlier message.
