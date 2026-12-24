# Knowledge Base — How a Document Becomes Searchable

> status: done · updated: 2026-12-24 · phase: 1

---

## 1. Overview

A computer cannot search by meaning in a plain text file. So each document goes through four steps:

```mermaid
flowchart LR
    F["File<br/>PDF, DOCX, TXT, MD"] --> R["1. Read<br/>get the text out"]
    R --> C["2. Cut<br/>pieces of up to<br/>1,000 characters"]
    C --> E["3. Embed<br/>each piece becomes<br/>384 numbers"]
    E --> P[("4. Store<br/>Pinecone")]
```

*Source: [`diagrams/ingestion-pipeline.mmd`](../phase-0-product-spec-and-system-design/diagrams/ingestion-pipeline.mmd)*

---

## 2. The steps

**1. Read.** Each file type has its own reader. A PDF is read page by page.

**2. Cut into chunks.** The bot searches pieces, not whole files. A small piece is about one topic, so it is easier to match to a question. The cutter tries to break between paragraphs first, not in the middle of a sentence.

**3. Embed.** The model `all-MiniLM-L6-v2` turns each chunk into 384 numbers that stand for its meaning. This is why "I forgot my login" can find a section called "Self-service password reset", even though the words differ.

**4. Store.** The numbers and the original text go to Pinecone. When someone asks a question, the question is embedded too, and Pinecone returns the chunks whose numbers are closest.

---

## 3. The numbers

| Setting | Value | In simple words |
|---|---|---|
| Chunk size | 1,000 characters | The most a chunk can hold, roughly 150 words: enough for one topic |
| Overlap | 150 characters | Neighbouring chunks can share some text, so a rule that sits on a cut is not lost |
| Embedding size | 384 numbers | Fixed by the model. Pinecone must be set to the same size |
| Similarity | Cosine | Compares the **direction** of two lists of numbers. Same direction means same meaning |
| Top-k | 4 chunks | How many pieces the agent gets to read |

---

## 4. What is in it today

| Document | Characters | Chunks |
|---|---|---|
| VPN access and troubleshooting guide | about 4,500 | 5 |
| Password reset and MFA policy | about 5,100 | 6 |
| Project problem statement (4-page PDF) | — | 9 |
| **Total if each is loaded once** | | **20** |
| **Actually in Pinecone** (7 Nov 2026) | | **42** |

---

## 5. The duplicate problem

There should be 20 chunks, but there are 42. The sum shows why:

> 11 chunks × **3 copies** + 9 PDF chunks = 42

The two policy documents were loaded three times. Each load gives the chunks new IDs, so Pinecone keeps them all as if they were different.

**Why it matters:** the agent reads only 4 chunks. If 3 of them are the same text, it really sees just 2 different pieces. That happened in 31 of the 35 document questions in the [evaluation](../phase-3-evaluation/01-evaluation.md#3-finding-the-information).

**Until it is fixed:** run the ingestion script once, and do not upload the same file twice.

---

## 6. Good to know

- **Changing the embedding model can delete the index.** If the new model uses a different number size, `ensure_index()` removes the old Pinecone index and makes an empty one. All documents must then be loaded again.
- **Scanned PDFs do not work.** The reader needs real text, not a picture of text.
- `ingest_sample_kb.py` is an empty file. Use `ingestion_sample.py`.
