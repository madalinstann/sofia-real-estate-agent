# Sofia — Real Estate AI Agent

A conversational AI agent that handles **inbound** leads for a real estate agency over
Telegram. It chats with prospects in Romanian, progressively qualifies them (property type,
budget, zone, urgency, purpose), persists everything to Supabase, and notifies the human agent
the moment a lead is sales-ready.

Built as a single **n8n** workflow with a tool-using **Claude** agent at its core.

> **Scope note:** this is an *inbound* assistant — clients message the bot first. It does no
> cold outreach. The communication channel is Telegram.

---

## What it does

1. A prospect messages the agency's Telegram bot.
2. Every user message is logged to Supabase (`conversations`).
3. **Sofia** (a Claude agent) replies — short, in Romanian, one question per turn — and decides
   on its own which tools to call:
   - **Get Properties** — reads live inventory from the DB so it never invents listings.
   - **Update Qualification** — extracts any new lead field from the message and upserts it.
     Saving is *progressive*: it commits each fact as it appears, not at the end.
   - **Notify Agent** — fires only when the lead is genuinely sales-ready (viewing requested +
     availability given, or phone confirmed), then pings the human agent on Telegram.
4. Conversation memory is kept per chat in Postgres, so Sofia never re-asks what it already knows.

---

## Architecture

```
 Telegram message
        │
        ▼
 Log user message ──────────────► Supabase: conversations
        │
        ▼
 ┌─────────────────────────────────────────────┐
 │              Sofia AI Agent                   │
 │  (LangChain agent, max 5 tool iterations)     │
 │                                               │
 │  model    → Claude (Anthropic)                │
 │  memory   → Postgres chat memory (per chat)   │
 │  tools    → Get Properties      (HTTP → DB)   │
 │             Update Qualification(RPC, $fromAI)│
 │             Notify Agent        (code → TG)   │
 └─────────────────────────────────────────────┘
        │
        ▼
 Log assistant reply ───────────► Supabase: conversations
        │
        ▼
 Send Telegram reply
```

### Why it's interesting (technical signal)
- **Agentic tool use** — the model chooses when to read inventory, persist a lead field, or
  escalate. The orchestration is not hardcoded branching; the agent drives it.
- **Structured extraction with `$fromAI`** — free-text Romanian is mapped to a typed schema
  (8 fields, correct types) and written through a single Postgres RPC (`upsert_lead_qualification`).
- **Stateful conversation** — per-chat memory means qualification spans multiple turns naturally.
- **Guarded escalation** — the notify tool has explicit pre-conditions so the human agent only
  gets pinged on real, qualified leads.

---

## Stack

| Layer | Tech |
|---|---|
| Orchestration | n8n (self-hosted) |
| LLM | Claude (Anthropic) via LangChain agent node |
| Channel | Telegram (trigger + send) |
| DB / memory | Supabase (Postgres) |
| Lead persistence | Postgres RPC + REST |

---

## Data model (Supabase)

Reconstructed from the workflow. Adjust to your project before importing.

```sql
-- chat transcript
create table conversations (
  id          bigint generated always as identity primary key,
  chat_id     text not null,
  role        text not null,           -- 'user' | 'assistant'
  message     text,
  created_at  timestamptz default now()
);

-- agency inventory the agent reads from
create table properties (
  id          uuid primary key default gen_random_uuid(),
  agency_id   uuid not null,
  title       text,
  price       numeric,
  type        text,                    -- apartament | casa | teren
  sqm         numeric,
  rooms       int,
  floor       text,
  description text,
  address     text,
  zone        text,
  available   boolean default true
);

-- qualified lead identity
create table sofia_leads (
  id          uuid primary key default gen_random_uuid(),
  agency_id   uuid not null,
  chat_id     text not null,
  name        text,
  phone       text,
  created_at  timestamptz default now()
);

-- progressively-filled qualification fields
create table sofia_lead_qualification (
  chat_id         text primary key,
  property_type   text,
  budget_min      numeric,
  budget_max      numeric,
  preferred_zone  text,
  urgency         text,
  purpose         text,
  updated_at      timestamptz default now()
);

-- escalation log
create table sofia_agent_notifications (
  id          bigint generated always as identity primary key,
  agency_id   uuid not null,
  chat_id     text not null,
  type        text,
  message     text,
  sent        boolean default false,
  created_at  timestamptz default now()
);

-- n8n Postgres chat-memory table is created/used by the memory node:
-- sofia_chat_memory

-- single entry point the agent calls to upsert a lead + its qualification fields.
-- Only non-null params overwrite; null params leave existing values untouched.
create or replace function upsert_lead_qualification(
  p_chat_id text, p_agency_id uuid,
  p_name text default null, p_phone text default null,
  p_budget_min numeric default null, p_budget_max numeric default null,
  p_property_type text default null, p_preferred_zone text default null,
  p_urgency text default null, p_purpose text default null
) returns void as $$
  -- implementation: upsert sofia_leads (name/phone) and
  -- sofia_lead_qualification (the rest), coalescing nulls to keep prior values.
$$ language plpgsql;
```

---

## Secrets / configuration

This file (`workflow.sanitized.json`) has **no real secrets** — all keys are placeholders.
In production these are n8n credentials and environment variables, never hardcoded:

| Placeholder | Where | What it is |
|---|---|---|
| `REPLACE_WITH_ANTHROPIC_CREDENTIAL` | Claude node | n8n Anthropic API credential |
| `REPLACE_WITH_TELEGRAM_CREDENTIAL` | Telegram nodes | n8n Telegram Bot credential |
| `REPLACE_WITH_POSTGRES_CREDENTIAL` | memory node | n8n Postgres credential |
| `YOUR_PROJECT` | HTTP URLs | Supabase project ref |
| `YOUR_SUPABASE_ANON_KEY` | HTTP headers | Supabase anon key |
| `YOUR_AGENCY_ID` | tools | agency UUID (multi-tenant) |
| `$env.*` in Notify Agent | code node | `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `TELEGRAM_BOT_TOKEN`, `AGENT_CHAT_ID`, `AGENCY_ID` |

---

## Run it locally

1. Import `workflow.sanitized.json` into n8n.
2. Create the three credentials (Anthropic, Telegram, Postgres) and attach them to the
   marked nodes.
3. Run the SQL above against your Supabase project and seed a few rows in `properties`.
4. Set the `$env` variables used by the **Notify Agent** node.
5. Activate the workflow and message the bot on Telegram.
