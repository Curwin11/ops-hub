# AI Operations Centre

An [n8n](https://n8n.io) workflow that runs a small "AI back office" for **askOsca**: three Claude-powered agents, a shared CRM table, a task log, and a single-page dashboard served straight from n8n webhooks.

| Agent | What it does | Entry point |
|---|---|---|
| **Administration Agent** | Reads and updates CRM customer records from plain-English requests | `POST /ops-admin` |
| **Call Centre Agent** | Answers customer enquiries about plan, status and account by looking up the CRM | Hosted chat (n8n Chat Trigger) and `POST /ops-chat` |
| **Company Assistant** | Answers questions about askOsca from an embedded knowledge base (no tools, no CRM access) | `POST /ops-company` |

Every agent task is written to a task log, which feeds the dashboard.

---

## Architecture

```
                       ┌────────────────────────────┐
 GET  /ops-app ───────▶│ Respond App Page (SPA HTML) │
                       └────────────────────────────┘

 POST /ops-admin ─────▶ Administration Agent ──▶ Log Admin Task ──▶ Respond Admin
                          ├─ Claude (Admin)
                          ├─ admin_get_customers   (read CRM)
                          └─ admin_update_customer (update CRM by email)

 Customer Chat ───────▶ Call Centre Agent ──▶ Log Call Centre Task
 (hosted chat)            ├─ Claude (Call Centre)
                          └─ lookup_customers (read CRM)

 POST /ops-chat ──────▶ Call Centre Agent (Web) ──▶ Log Web Chat Task ──▶ Respond Web Chat
                          ├─ Claude (Web Chat)
                          └─ web_lookup_customers (read CRM)

 POST /ops-company ───▶ Company Assistant ──▶ Log Company Question ──▶ Respond Company Chat
                          └─ Claude (Company Assistant)

 GET  /ops-stats ─────▶ Read Task Log ─▶ Read Customers ─▶ Build Stats JSON ─▶ Respond Stats
 GET  /ops-dashboard ─▶ Read Task Log ─▶ Build Dashboard HTML ─▶ Respond Dashboard
```

All three agents use **Claude Sonnet 5.5** (`claude-sonnet-5-5`) through n8n's managed "Gateway credits" Anthropic credential.

---

## Endpoints

Base URL (production): `https://curwin-projects.app.n8n.cloud/webhook`

| Method | Path | Purpose | Request body | Response |
|---|---|---|---|---|
| `GET` | `/ops-app` | Serves the full dashboard web app (HTML) | – | `text/html` |
| `GET` | `/ops-stats` | JSON feed for the dashboard (latest 100 tasks + all customers) | – | `{ generatedAt, tasks[], customers[] }` |
| `GET` | `/ops-dashboard` | Lightweight server-rendered HTML report of the 25 latest tasks | – | `text/html` |
| `POST` | `/ops-admin` | Run an admin task | `{ "request": "..." }` | `{ "agent": "administration", "result": "..." }` |
| `POST` | `/ops-chat` | Customer enquiry (web simulator) | `{ "message": "...", "history": "..." }` | `{ "agent": "call_centre", "reply": "..." }` |
| `POST` | `/ops-company` | Company knowledge question | `{ "message": "...", "history": "..." }` | `{ "agent": "company_assistant", "reply": "..." }` |

`history` is an optional plain-text transcript (`User: ...\nAssistant: ...\n`) that the dashboard builds client-side so the agents have conversational context. The webhooks themselves are stateless.

The workflow also exposes a **hosted public chat** (`Customer Chat`, Chat Trigger with streaming) whose URL is shown in the n8n editor on the trigger node.

### Examples

```bash
# Administration agent
curl -X POST https://curwin-projects.app.n8n.cloud/webhook/ops-admin \
  -H "Content-Type: application/json" \
  -d '{"request": "List customers on trial and suggest follow-ups"}'

# Call centre agent
curl -X POST https://curwin-projects.app.n8n.cloud/webhook/ops-chat \
  -H "Content-Type: application/json" \
  -d '{"message": "Which plan is Ada Lovelace on?", "history": ""}'

# Company assistant
curl -X POST https://curwin-projects.app.n8n.cloud/webhook/ops-company \
  -H "Content-Type: application/json" \
  -d '{"message": "Do we charge if an email is not found?"}'
```

---

## Data tables

The workflow depends on two n8n **Data Tables**.

### `ops_crm_customers` (ID `OuLYqnx2dY427xqJ`)

| Column | Notes |
|---|---|
| `customer_name` | Display name |
| `email` | Used as the unique key when updating a customer |
| `plan` | e.g. Starter, Pro |
| `status` | `active`, `trial` or `churned` |
| `notes` | Free text |

### `ops_task_log` (ID `pZW1Q5CoYf3mfmH4`)

| Column | Notes |
|---|---|
| `agent` | `administration`, `call_centre` or `company_assistant` |
| `request` | The original user request |
| `result` | The agent's output |
| `status` | Currently always `completed` |
| `createdAt` | Added automatically by n8n, used for sorting |

---

## The agents in detail

### Administration Agent
- **Input:** `body.request` from the webhook.
- **Tools:**
  - `admin_get_customers`: returns all rows from `ops_crm_customers`.
  - `admin_update_customer`: finds a customer by `email` and sets `status` and `notes`.
- **Behaviour:** concise, states exactly what it did. Result is logged, then returned to the caller.

### Call Centre Agent (hosted chat) and Call Centre Agent (Web)
Same persona and rules, two entry points:
- Friendly support agent for a software company.
- Must look up the customer by name or email before answering account questions.
- Told never to reveal other customers' data.
- Escalates to a human if it cannot resolve an enquiry.
- The web variant is told to keep replies short and receives `history` + `message` in its prompt.

### Company Assistant
- Answers **only** from the knowledge block in its system prompt (sourced from askosca.com): services, data verification, targeting, SPIN methodology, BPO, international reach, headline stats, client names and testimonials.
- Has no tools. If the answer isn't in the knowledge block it says so and suggests booking a call via askosca.com.
- To update what it knows, edit the `COMPANY KNOWLEDGE` section of the system message on the **Company Assistant** node.

---

## Dashboard (`/ops-app`)

A self-contained single-page app (askOsca branding: Montserrat / Open Sans, navy `#0b455f`, blue `#2ea3f2`, lime `#d7df27`) with six views:

1. **Overview**: KPIs (total tasks, completion rate, needs attention, active customers), workload by agent, customers by plan and status, latest activity.
2. **Company assistant**: chat UI with sample question chips.
3. **Administration agent**: free-text task box with sample chips.
4. **Call centre agent**: customer-enquiry simulator.
5. **Customers**: searchable, filterable CRM table.
6. **Activity log**: filterable by agent and status.

It polls `/ops-stats` every 15 seconds and after each agent interaction. The `BASE` constant at the top of the page script points at the n8n webhook base URL.

---

## Setup

1. **Import** the workflow JSON into n8n (Workflows → Import from file).
2. **Create the data tables** `ops_crm_customers` and `ops_task_log` with the columns above, then re-select them in every Data Table node (the IDs in the JSON are specific to the original instance).
3. **Credentials:** assign an Anthropic credential to the four chat-model nodes (Claude (Admin), Claude (Call Centre), Claude (Web Chat), Claude (Company Assistant)). The export references n8n's managed "Gateway credits".
4. **Seed customers:** add a few rows to `ops_crm_customers` (the dashboard samples reference Ada Lovelace, Grace Hopper and Alan Turing).
5. **Update `BASE`** in the `Respond App Page` node if your n8n host differs from `curwin-projects.app.n8n.cloud`.
6. **Activate** the workflow. Production webhooks live under `/webhook/…`; while testing in the editor, use `/webhook-test/…`.
7. Open `https://<your-n8n-host>/webhook/ops-app`.

Workflow settings: timezone `Africa/Johannesburg`, execution order `v1`, not exposed via MCP.

---

## Known limitations and hardening to-do

These are worth fixing before using real customer data:

- **No authentication.** `ops-admin`, `ops-chat`, `ops-company`, `ops-stats`, `ops-dashboard`, `ops-app` and the hosted chat are all public. Anyone with the URL can read customer data or modify records via the admin agent. Add Header Auth / Basic Auth on the webhooks, or restrict access at a proxy.
- **Customer data exposure.** The call centre agents' lookup tools use `returnAll`, so the model sees the *entire* CRM on every lookup. "Never reveal other customers' data" is a prompt instruction, not an enforcement. Filter by email or name in the tool instead of returning all rows.
- **`plan` cannot be updated.** `admin_update_customer` only writes `status` and `notes`, yet the sample chip says "Upgrade Alan Turing to the Pro plan". Add `plan` to the update columns if you want that to work.
- **Notes are overwritten, not appended.** The update tool replaces `notes`; the agent must re-supply existing notes.
- **Status is always `completed`.** The log nodes hard-code `status: completed`, so the "Needs attention" KPI and `failed` badge never trigger. Add an error branch that logs `failed`.
- **Admin writes are unconfirmed.** The agent changes records immediately with no approval step or audit of the previous value.
- **Prompt injection surface.** Customer-controlled text (chat messages, CRM `notes`) flows into agent prompts that have write access in the admin flow.
- **Knowledge is static.** Company facts and stats are copied into the system prompt and won't update when the website changes.

---

## Node reference

| Group | Nodes |
|---|---|
| Admin flow | Admin Request, Administration Agent, Claude (Admin), admin_get_customers, admin_update_customer, Log Admin Task, Respond Admin |
| Call centre (hosted chat) | Customer Chat, Call Centre Agent, Claude (Call Centre), lookup_customers, Log Call Centre Task |
| Call centre (web) | Web Chat Request, Call Centre Agent (Web), Claude (Web Chat), web_lookup_customers, Log Web Chat Task, Respond Web Chat |
| Company assistant | Company Chat Request, Company Assistant, Claude (Company Assistant), Log Company Question, Respond Company Chat |
| Dashboard | App Page Request, Respond App Page, Stats Request, Read Task Log (Stats), Read Customers (Stats), Build Stats JSON, Respond Stats, Dashboard Request, Read Task Log, Build Dashboard HTML, Respond Dashboard |
