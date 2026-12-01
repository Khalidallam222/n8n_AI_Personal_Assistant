# 🤖 AI Personal Assistant — Telegram → ClickUp + Google Calendar

An AI-powered personal productivity system built in **n8n**. It turns Telegram (text or voice) into a natural-language interface for managing tasks, calendar events, and expenses — backed by a sync engine that mirrors ClickUp and Google Calendar into n8n Data Tables, so the assistant can answer from local tables instead of live API calls.

> Built as a real, daily-use system — not a demo template. Shared here to show how the automation is designed: multi-agent routing, tool-calling, data persistence, and error handling.

---

## 💡 The problem

Managing tasks across ClickUp, events across Google Calendar, and shared expenses across chats meant constant app-switching just to jot things down or check "what's on today." I wanted one interface — Telegram — that could understand plain language (typed or spoken) and route it to the right action automatically.

## ✅ What it does

Send a message like:
- *"Remind me to call the dentist Thursday at 3pm"* → creates a ClickUp task and a matching Google Calendar event (no time given → first free 30-minute slot)
- *A voice note in another language* → transcribed, translated to English, and processed the same way (text messages also pass through the translation step)
- *"What do I have going on tomorrow?"* → reads the synced `tasks_merged` table and replies with a formatted schedule
- *"Move the dentist call to Friday"* → finds the task, asks you to confirm, then updates it in ClickUp and Google Calendar
- *"Paid Sarah 40 for dinner"* → logged as a structured cash transfer entry (default currency MYR)
- *"Any free time tomorrow?"* → finds gaps of 30+ minutes between your tasks within working hours (9 AM–6 PM)

All replies come back in the same Telegram chat, formatted and with direct links back to ClickUp/Calendar.

---

## 🏗️ Architecture

The system is two cooperating n8n workflows:
### 1. AI Assistant (`telegram-ai-assistant.json`)
![image](docs/system1.jpeg)

Telegram is the entry point for both text and voice messages.

```
Telegram (text/voice)
   → Route by input type
       → [voice] Download → Transcribe → Translate to English
       → [text]  Straight through
   → Load this chat's recent history (conversation_history table)
   → Intent Parser (LLM) → JSON intent
   → Router:
       • fetch           → Code node reads tasks_merged and formats it (no agent, no API call)
       • create / slots  → Create & Free-Slots Agent (ClickUp create + Google Calendar)
       • update / delete → Update/Delete Agent (ClickUp update/delete + Google Calendar)
       • cash            → Cash Agent (reads cash_transfers, logs new transfers to ClickUp)
       • chat            → Chat Agent (conversation + clarifying questions)
   → Merge Results → Format for Telegram (Markdown → HTML) → Reply
   → Save the turn to conversation_history
   → Errors routed separately to an admin alert + a friendly user-facing message
```

Each agent is a scoped OpenAI tool-calling agent — it only has access to the tools it needs (e.g. the Cash Agent can only log transfers, and only the Update/Delete Agent can change or remove tasks), which keeps responses predictable and auditable.

### 2. Sync Engine (`clickup-calendar-sync.json`)
![image](docs/system2.jpeg)
Runs on ClickUp webhook events (`taskCreated`, `taskUpdated`, `taskDeleted`) to keep a local source of truth:

```
ClickUp API  ─┐
              ├─► Upsert into n8n Data Tables ─► Merge by task name ─► "tasks_merged" table
Google Cal ───┘

ClickUp webhook (taskCreated / taskUpdated)
   → re-pull ClickUp tasks + Calendar events → upsert all three tables

ClickUp webhook (taskDeleted)
   → delete that task's rows from clickup_tasks, gcal_events and tasks_merged

ClickUp webhook (expense list only)
   → Parse task description → structured "cash_transfers" table
```

This means the AI Assistant never has to hit the ClickUp/Calendar APIs live when answering "what's on my schedule" — it reads from a pre-synced table, which is fast and avoids rate limits.

Limits to know: the sync pulls only tasks and events from 5 days before to 5 days after today; tasks and events are matched by name; calendar events with no matching ClickUp task don't appear in `tasks_merged`; and a change made only in Google Calendar is picked up on the next ClickUp event.

---

## 🛠️ Tech stack

| Layer | Tool |
|---|---|
| Orchestration | n8n |
| AI / NLU | OpenAI (intent parsing, multi-agent tool calling, translation) |
| Messaging | Telegram Bot API (text + voice) |
| Task management | ClickUp API + webhooks |
| Calendar | Google Calendar API |
| Persistence | n8n Data Tables (task/event/expense mirror + conversation memory) |

---

## 🗄️ Data Table schemas

The sync engine maintains four n8n Data Tables that act as the system's local database:

**`clickup_tasks`** — raw mirror of ClickUp tasks
| Column | Type | Notes |
|---|---|---|
| `task_id` | string | ClickUp task ID (upsert key) |
| `name` | string | Task title |
| `status` | string | e.g. "in progress" |
| `status_type` | string | ClickUp status category (open/done/closed) |
| `start_date` | dateTime | |
| `due_date` | dateTime | |
| `url` | string | Link to task in ClickUp |

**`gcal_events`** — raw mirror of Google Calendar events
| Column | Type | Notes |
|---|---|---|
| `event_id` | string | Calendar event ID (upsert key) |
| `name` | string | Event summary/title |
| `start_date` | dateTime | |
| `end_date` | dateTime | |
| `url` | string | Link to event in Google Calendar |

**`tasks_merged`** — tasks and events joined by matching name, used to answer schedule queries
| Column | Type | Notes |
|---|---|---|
| `task_id` | string | Upsert key |
| `event_id` | string | Linked calendar event, if matched |
| `name` | string | |
| `status` / `status_type` | string | |
| `start_date` / `due_date` | dateTime | |
| `clickup_url` / `calendar_url` | string | |

**`cash_transfers`** — structured log of expense/payment messages
| Column | Type | Notes |
|---|---|---|
| `transfer_id` | string | ClickUp task ID of the logged transfer (upsert key) |
| `direction` | string | SENT / RECEIVED |
| `payer` / `payee` | string | Parsed from natural language |
| `amount` | number | |
| `currency` | string | Defaults to local currency if unspecified |
| `transaction_date` | dateTime | |
| `payment_method` | string | Cash / Transfer |
| `description` / `notes` / `project` | string | Free text |
| `clickup_url` | string | |
| `status` | string | |

**`conversation_history`** — chat memory, written by the AI Assistant (not the sync engine)
| Column | Type | Notes |
|---|---|---|
| `chat_id` | string | Telegram chat ID (rows are read per chat) |
| `role` | string | user / assistant |
| `content` | string | Message text (assistant replies cut to 150 characters) |

The assistant reads this chat's rows on each message and passes the most recent messages to the intent parser and the agents (last 6; the create agent gets 10), so follow-ups like "yes, delete it" work.

---

## ⚙️ Setup

1. Import both workflow JSON files into your n8n instance.
2. Create credentials for: ClickUp (OAuth2), Google Calendar (OAuth2), Telegram Bot API, OpenAI.
3. In n8n, create the Data Tables: `clickup_tasks`, `gcal_events`, `tasks_merged`, `conversation_history` (and `cash_transfers` if using expense tracking) — column schemas are defined inside the Upsert / Write nodes and listed above.
4. Replace every `YOUR_...` placeholder (ClickUp team / space / list / user IDs, the cash list's custom field and option IDs, Telegram user IDs, Data Table IDs) and `YourName` in the Cash Agent prompt and the sync's Parse Description node with your own values, and change the timezone (`Asia/Kuala_Lumpur`) in the Code nodes and prompts if needed.
5. Set up a ClickUp webhook pointing to the sync workflow for real-time updates.
6. Activate both workflows.

---

## 🔒 Notes on this repo

Workflow JSON has been sanitized — all credential references, workspace IDs, and personal identifiers are placeholders. This repo is shared to demonstrate workflow design and n8n proficiency, not as a plug-and-play template (you'll need to adapt IDs/lists to your own ClickUp/Calendar setup).

---

## 📬 About

Built by [khalidallam](https://www.linkedin.com/in/khalid-allam-738294234/) — freelance n8n / workflow automation. 

Open to building similar AI-driven ops systems (task management, CRM automation, reporting pipelines, chat-based interfaces) for clients.
