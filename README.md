# ChatMate: engineering case study

**ChatMate** ([chatmate-eg.com](https://chatmate-eg.com)) is an Arabic/English AI support assistant for small businesses, currently in early access. An owner uploads menus, price lists and PDFs and gets a chat on their website that answers only from their own files, shows where each answer came from, and hands anything it can't answer to the team.

I'm the founder and I built it with AI coding agents (Claude Code, Codex): I own the plan, the architecture and every release decision, and I review every change before it ships.

> The product code is private because it's a live commercial product. This repo explains how it's built and why. I'm happy to walk through the code on a call.

---

## The problem

Small businesses in Egypt answer the same questions all day on their website and social pages: prices, opening hours, what's on the menu, whether something is in stock. Customers write in Egyptian Arabic, English, or Arabic in Latin letters. Generic chatbots either make things up or need a developer to set up.

ChatMate's rule: **answer from the business's own documents or don't answer.**

## Architecture

```mermaid
flowchart LR
  V[Visitor on the business's site] --> W[Chat widget]
  W --> C[Chat API<br/>FastAPI, streaming]
  C --> A[Agent loop<br/>provider-agnostic]
  A --> R[Hybrid retrieval<br/>full-text + embeddings, fused with RRF]
  A --> M[LLM provider<br/>Claude Haiku, with fallback]
  R --> DB[(Postgres<br/>Row-Level Security per tenant)]
  O[Owner dashboard<br/>Next.js] --> CP[Control API] --> DB
  E[Eval harness<br/>1,000+ cases] -. gates every release .-> C
```

## Key decisions

### 1. Tenant isolation in the database, not in application code
Every table holding customer data is protected by Postgres **Row-Level Security**, so one missed `WHERE tenant_id = ?` can't leak another business's data. A forgotten filter doesn't throw an error; it silently returns someone else's rows.

The first live test showed why this has to be tested, not assumed: the policy SQL was correct, but the app was connecting as a superuser, and superusers skip RLS entirely. The fix was a dedicated runtime role that can't bypass RLS. The same kind of bug came back later in another form: a database view running with its owner's rights. **Lesson: privilege-chain bugs change shape, so isolation is checked by tests that try to read across tenants.**

### 2. The model can't choose what it shouldn't
Every tool parameter is tagged with who supplies it: fixed by the server, filled in by a human, or chosen by the model. The tenant ID is bound by the server, so a model that tries `{"company_id": "a-competitor"}` has that value dropped before the tool runs. An eval case tries exactly that on every release.

Write actions follow **propose → human approves → execute**. The function that performs the write takes no model input at all, so there's no path for the model to change what was approved.

### 3. Hybrid retrieval with Reciprocal Rank Fusion
Answers come from Postgres full-text search plus multilingual embeddings, fused by **rank** (RRF) rather than by blending scores, so the two rankings never need to be on the same scale. Real documents surfaced bugs that reading the code never would have:
- PDF pages came out as one block, so three offers became one diluted chunk. Fixed in the chunker.
- Full-text search required **every** word of a question to match, so the keyword half silently returned nothing. Fixed in the query builder.
- Arabic diacritics and spelling variants (ا/أ/إ, ة/ه) blocked matches. Fixed with light Arabic normalization, verified character by character.

### 4. Choosing the model on evidence
The agent loop talks to one internal message format, and each provider translates to and from it. Adding Claude didn't change the loop by a single line.

I benchmarked **Claude Haiku against gpt-oss-120b** on accuracy, hallucination, injection resistance, latency and cost, using real Arabic and English questions. I shipped Haiku with **prompt caching (about 69% cheaper)** and a fallback provider.

The benchmark also found a non-obvious bug: Arabic text inside a tool's **schema**, not the prompt, caused about half of one model's tool calls to come back malformed. I found it by testing variants side by side, not by deciding "the model is bad at Arabic".

### 5. Evals gate every release
A harness of **1,000+ cases** runs before anything reaches production. It covers grounded answers, refusing what isn't in the files, prompt-injection attempts, cross-tenant attempts, and Egyptian Arabic, MSA and Arabizi phrasing. Releases go to staging first; production changes only with a passing run.

## How I work with AI agents

- **Plan first.** Every change starts as a written plan with a stopping point. The agent builds to that point, and I review before the next step.
- **Verified, not assumed.** A claim like "RLS works" or "the provider swap is clean" counts only once a live test shows it, against a real database or a real model.
- **Honest limits.** Anything not measured is written down as not measured.

## Stack

Python · FastAPI · Next.js · Postgres / Supabase (RLS) · Claude · Render

## Contact

[LinkedIn](https://www.linkedin.com/in/ahmed-fathy-5778ba269/) · [GitHub](https://github.com/AhmeedFathy)
