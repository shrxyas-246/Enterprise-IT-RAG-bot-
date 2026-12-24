# App — The API and the Website

> status: done · updated: 2026-12-24 · phase: 2

---

## 1. The API

Three endpoints, all in [`app/api/router.py`](../../app/api/router.py).

| Endpoint | What it is for | Who can use it |
|---|---|---|
| `GET /api/health` | "Are you awake?" Also says which model and index are in use | Anyone |
| `POST /api/chat` | Ask a question | Anyone |
| `POST /api/ingest` | Add a document | Only with the admin key |

**Example.** The website sends:

```json
{ "question": "What does VPN error VPN-408 mean?" }
```

The API answers:

```json
{
  "answer": "VPN-408 means MFA timeout...",
  "source_used": "private_kb",
  "citations": [{ "title": "vpn_troubleshooting_guide.md", "url": "", "type": "private_kb" }],
  "trace": ["Router → KB", "KB retrieval → 4 chunks", "KB evidence grade → GOOD", "Answer generation → PRIVATE KB"]
}
```

*(Shortened. A real title can also contain the folder path.)*

**Limits:** a question can be 1 to 4,000 characters. Files can be `.pdf`, `.txt`, `.md` or `.docx`.

**Audit log:** each answered question is saved with the time, the path and the steps. This helps find questions the bot handles badly. Two of them are now in the [test set](../phase-3-evaluation/01-evaluation.md#2-the-test-set).

---

## 2. The website

A chat page built with React. The code is in [`frontend/`](../../frontend).

| On the page | What it tells you |
|---|---|
| **Badge** | Which path was taken: Private KB, Web search, Direct answer, or No reliable evidence |
| **Sources** | The files or web pages behind the answer. Web pages can be clicked |
| **Agent steps** | Every step, in order. Closed by default |
| **Paperclip** | Upload a document. Needs the admin key |
| **Admin menu** | Enter the key, and see whether the backend is awake |

**Why show the steps?** Trust. A person can check *why* the bot said something, not just *what* it said.

**Where chats are kept:** in the visitor's own browser, up to 50 of them. They are not sent anywhere else, and another device starts fresh. The bot does not read them either: **each question is answered on its own**.

---

## 3. Design decisions

| We chose | Why | What we give up |
|---|---|---|
| Website and backend kept separate | Each can be changed and hosted on its own | Two things to deploy |
| Chats saved in the browser | No accounts and no user database needed | Clearing the browser deletes them |
| One shared admin key for uploads | Simple to build | No way to tell admins apart. **Always set your own long `ADMIN_API_KEY`** and never use the default in the code |

---

## 4. Not done yet

- No login, and no limit on how many questions one person can ask
- No automatic tests
- No way to see or delete uploaded documents from the page
