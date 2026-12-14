# CallSync: Requirements

Status: **v1.0** (agreed). Changes after this point are made as new versions.
Version history: v0.1 first draft; v0.2 CRM-agnostic design; v0.3 data model, lead page, model shortlist; v0.4 real-conversation flag, $5 key limit; v1.0 AWS Free plan and sign-off.

## 1. Purpose

CallSync is an AI tool that plugs into a CRM. After a sales call, it reads the call transcript, suggests updates to the lead, and applies them to the CRM only after the salesperson approves.

It is built to work with **any CRM**. During development, **Odoo 19** is the CRM that is used.

It is also a portfolio project: it must behave like a corporate product (clear requirements, tests, evaluation of the AI, CI/CD, monitoring) while staying simple.

## 2. Problem

A (fictional) real estate company tracks leads in a CRM. After each call, salespeople spend time typing updates, and they sometimes forget follow-ups. Result: lost time, stale data, missed follow-ups.

## 3. Users

| User | Needs |
|---|---|
| Salesperson (one sales agent) | Updates in the CRM without typing; full control over what is written; automatic follow-up reminders. This person approves every AI suggestion. |
| Developer / operator (you) | Measure AI quality and cost; compare models; deploy and monitor the system |

There is no manager role and no login system in the first version.

## 4. Scope

**In scope:** transcript-to-suggestions pipeline, lead page and call page, CRM update, evaluation and comparison of LLMs, deployment to AWS with CI/CD, monitoring.
**Later (still planned):** audio recording and transcription (Whisper or Nova).
**Out of scope:** replacing the CRM, making calls, real company data, autonomous AI actions (agents), languages other than English and Egyptian Arabic.

## 5. Flow

```
Call ends → transcript (.txt; audio later) → AI extracts fields → call page (transcript + old vs new)
          → salesperson approves / edits / rejects → CRM is updated (+ follow-up reminder)
```

## 6. Architecture (high level)

```
 React pages ◄──► FastAPI backend ──► LLM (through OpenRouter)
                     │   │
                     │   └──► CallSync database (PostgreSQL)
                     ▼
              CRM adapter (interface)
                     │
                     └──► Odoo adapter (first implementation) ──► Odoo
```

- The core (extraction, comparison, approval rules) never talks to a specific CRM. It talks to a **CRM adapter** with a small fixed set of operations: get a lead, update fields, change stage, mark lost, create a reminder, build a link to the lead.
- Each CRM needs its own adapter. Odoo is the first. A second CRM would need only a new adapter.
- The core uses its own standard field names (for example `budget`); the adapter maps them to the CRM's names (for Odoo, `x_budget`).

## 7. Data

### 7.1 Lead fields (live in the CRM)

| Group | Fields |
|---|---|
| CRM's own | name, phone |
| Required before closing | purpose of buying, budget (EGP), location, unit type, unit size (m²), bedrooms, project, selected apartment, agreed price (EGP), payment plan, signing date |
| Updated every call | call summary, next step, follow-up date |

Allowed values:
- **Purpose:** living, investment, other.
- **Unit type:** apartment, ground apartment, villa, town house, twin house.
- **Location:** New Cairo, Sheikh Zayed, 6th October, New Capital, North Coast, Mostakbal City, Madinty, or **Other**. When the client names another area, the location is set to Other and the name the client said is kept next to it. The salesperson can approve or edit it.

Rules:
- In Odoo these are `x_` fields on `crm.lead`, added by a custom add-on. The CRM is the source of truth for lead data.
- Fields are never required by the database; calls fill them gradually.
- Each lead is unique and has its own ID. The same person can have several leads.

### 7.2 Lead stages

| Stage | Meaning |
|---|---|
| New | No real conversation yet |
| Negotiation | After the first real conversation. **A lead stays here until all required fields are filled.** |
| Closed | All required fields filled, a specific apartment chosen, price and payment plan agreed |
| Lost | Client is not interested (Odoo's "mark as lost" action; not a stage) |

Odoo has no Won state in this project; Closed is the final stage.

### 7.3 Call outcome

Each call gets one of two outcomes:
- **interested** (the default): the client may still ask for a later call, or the call may have failed. Neither means lost.
- **not interested**: the client clearly says they do not want to continue. This is the only outcome that produces a "mark as Lost" suggestion. If the client does not clearly say it, the outcome is interested.

Separately, the AI reports whether **a real conversation took place** (yes/no). It is not an outcome. It is used only to suggest moving a lead from New to Negotiation. A call that did not connect, or where nothing meaningful was said, is "no"; it still counts as interested, never as lost.

### 7.4 Languages

Calls are in English, Egyptian Arabic, or a mix. Extracted values are normalized to one standard form (for example "التجمع" becomes New Cairo, and "٤ مليون" becomes 4000000).

### 7.5 CallSync database (PostgreSQL)

Stores everything CallSync itself needs. Lead data is not copied here: the CRM stays the source of truth. There is no users table (one salesperson).

```
leads 1───N calls 1───N extraction_runs 1───N suggestions
                  └──────────────────────────N──┘
```

| Table | One row is... | Main columns |
|---|---|---|
| `leads` | a reference to a lead in a CRM | id, crm_system (e.g. "odoo"), crm_lead_id; unique together |
| `calls` | one call transcript for a lead | id, lead_id, call_date, file_name, transcript_text, outcome, real_conversation, status (new / in review / done) |
| `extraction_runs` | one AI attempt on one call | id, call_id, model, prompt_version, raw_output, tokens_in, tokens_out, cost, latency, is_active |
| `suggestions` | one proposed change from a run | id, call_id, run_id, type (field / stage / lost / reminder), field_name, old_value, suggested_value, status (suggested / approved / edited / rejected), final_value, decided_at |
| `eval_runs` | one evaluation of a model on the test set | id, model, prompt_version, started_at, totals (accuracy, cost, time) |
| `eval_results` | one field of one test call in an eval run | id, eval_run_id, case_name, field_name, expected, actual, correct |

How they relate:
- A **lead** has many **calls** (the call roster on the lead page).
- A **call** can have several **extraction runs** (for example a re-run or a different model). One run is marked active; its suggestions are the ones shown.
- A **run** has many **suggestions**, one per proposed change. Each suggestion records old value, suggested value, the decision and the final value written. This is the audit trail.
- **Evaluation tables** are separate from live data. The 35 test calls and their expected answers are files in the repo; only the results are stored.

## 8. Functional requirements

**Input**
- FR-1 A call is added from a transcript `.txt` file whose **file name contains the lead ID and the call date**, for example `45_2026-12-17.txt` (`_2` is added for a second call on the same day). Later, the transcription tool adds transcribed calls to the lead automatically using the same convention.
- FR-2 The lead ID decides which lead the call belongs to; the date is the call date.

**Extraction**
- FR-3 It extracts the fields in section 7.1 and returns them in a validated, structured form.
- FR-4 Anything not said in the call is null. The AI never guesses.
- FR-5 Relative dates ("Thursday", "الخميس") are converted to real dates using the call date.
- FR-6 Locations are normalized to the list in 7.1; other areas become Other plus the spoken name.
- FR-7 The AI classifies the call outcome as interested or not interested, and reports whether a real conversation took place (7.3).

**Suggestions**
- FR-8 The system reads the lead's current values from the CRM and compares them with the extracted values.
- FR-9 A null (not mentioned) value never erases an existing value.
- FR-10 A changed value is shown as old vs new for approval.
- FR-11 The AI may suggest a stage move (New → Negotiation when a real conversation took place), but never moves a lead to Closed by itself.
- FR-12 A lead is not moved out of Negotiation until **all** required fields are filled. Closing is suggested only when, in addition, a specific apartment, price and payment plan are agreed.
- FR-13 A "not interested" outcome produces a suggestion to mark the lead Lost. "Call me later" does not.
- FR-14 When a follow-up date is approved, the system creates a reminder (activity) in the CRM for that date, assigned to the lead's salesperson, of type Call (in Odoo).

**Pages** (separate web app, FastAPI backend + React frontend)
- FR-15 **Lead page:** shows the lead's current details and a **call roster**: the history of all its calls (date, outcome, review status). Each call opens its call page. New calls are added here by uploading the file (later also automatically by the transcription tool).
- FR-16 **Call page:** shows the transcript and the suggested changes side by side, as old vs new. The salesperson can approve, edit or reject each change.
- FR-17 Every decision (suggested, approved, edited, rejected) is recorded in the CallSync database.
- FR-18 Nothing is written to the CRM before approval. Only approved (or edited) values are written, through the CRM's API.
- FR-19 The lead page is linked from the lead in the CRM (a button in Odoo), and links back to the lead.

**CRM integration**
- FR-20 The core talks to the CRM only through the CRM adapter (section 6).
- FR-21 The Odoo adapter uses Odoo's JSON-2 API. A custom Odoo add-on adds the fields, a "Property Details" tab and the link button on the lead form.
- FR-22 API keys are kept out of the code and the repository.

**Evaluation**
- FR-23 A test set of about **35 calls** with expected answers covers all kinds of scenarios (English, Egyptian Arabic, mixed; missing fields; changed values; silent calls; "call me later"; "not interested"; other locations; relative dates; ready to close; and so on). Accuracy is measured per field.
- FR-24 The same test set runs on several LLMs and the results are compared on accuracy, cost and speed (section 10).

## 9. Non-functional requirements

- NFR-1 **Accuracy:** at least 90% overall and 100% on money fields (budget, agreed price), measured on the test set.
- NFR-2 **Safety:** no writes without approval; no data loss from silent calls; no invented values.
- NFR-3 **Cost and speed:** cost per call and response time are measured and shown. The model is a setting, so models can be swapped.
- NFR-4 **Security:** API keys only in environment settings, never printed, logged or committed.
- NFR-5 **Data:** synthetic data only, in English and Egyptian Arabic; no real company data.
- NFR-6 **Simplicity:** a plain workflow; no agents unless clearly justified.
- NFR-7 **Portability:** no CRM-specific code outside its adapter.
- NFR-8 **Operations:** automated tests and deployment (CI/CD); monitoring of errors, cost, latency and approval rates.

## 10. Model shortlist (OpenRouter, prices per million tokens, input / output)

All support structured output. Prices are from OpenRouter's list on 2026-12-14 and can change.

| Tier | Model | Price |
|---|---|---|
| Budget | `qwen/qwen4-35b-a3b` | $0.024 / $0.144 |
| Budget | `deepseek/deepseek-v4-flash` | $0.09 / $0.18 |
| Budget | `google/gemma-4-26b-a4b-it` | $0.09 / $0.27 |
| Budget | `mistralai/mistral-small-3.2-24b-instruct` | $0.075 / $0.20 |
| Mid | `openai/gpt-6-luna` | $0.10 / $0.50 |
| Mid | `anthropic/claude-haiku-5.5` | $0.10 / $0.50 |
| Quality reference | `anthropic/claude-sonnet-5.5` | $2 / $10 |

Why this mix: four cheap open-weight models show how far low cost can go; two mid-priced models are likely candidates for production; one stronger model shows the best accuracy we can expect, so we know what the cheaper ones lose. Cost of running all 7 on 35 calls is only a few cents to about a dollar. The OpenRouter key has a **$5 limit**, so the evaluation must stay within it: cheap models first, Sonnet last, and the cost of every run is recorded. Gemini 4 models were left out for now because they cost $1.50 to $4 per million input tokens. The Egyptian-Arabic quality of each model is untested; the evaluation will tell.

## 11. Constraints and assumptions

- Development CRM: Odoo 19 with PostgreSQL 16 via Docker Compose; database `callsync`. The Odoo database and volumes must never be deleted or recreated.
- LLMs through OpenRouter (OpenAI-compatible API). The API key has a **$5 spending limit**; cost is tracked per run (NFR-3).
- Backend: Python + FastAPI. Frontend: React. Database: PostgreSQL.
- The Odoo add-on from the earlier prototype must be restored and updated before Odoo is restarted: new unit types, a Location with the 7 areas plus Other (and a field for the spoken name), and the link button.
- **Deployment:** the CallSync app (backend, frontend, database) is deployed on **AWS**, without Odoo. It connects to an Odoo that runs elsewhere (for example on your machine through a tunnel). Deploying Odoo as well, for a live demo, is an optional extra. AWS is a learning goal: previous experience is Railway and Vercel only, so each step will be explained. A new AWS account gets about $100 in free credits (up to about $200 by completing starter activities) on a Free plan lasting at most 6 months, and a payment method is required to sign up. A budget alert is set up first. **Decision: use the Free plan.** It closes the account when the credits or the 6 months run out, so the AWS work (milestone 5) must be finished, and the demo recorded, well inside those 6 months, and the account should not be created before milestone 5 starts. If a longer-lived demo is needed, the account can be upgraded to the Paid plan within the 6 months, which keeps the credits. Some AWS services may be unavailable on the Free plan; we will pick services that are allowed, starting small.
- Transcripts are `.txt` files for now; Whisper or Nova later.

## 12. Milestones

1. Foundation: repo, Odoo add-on, CRM adapter
2. Extraction and evaluation (35 test calls, model comparison)
3. Backend, database, lead page and call page (approval flow)
4. Audio transcription
5. Deploy to AWS with CI/CD (CallSync only; Odoo optional)
6. Monitoring, README, demo

## 13. Decisions

- Real conversation = a meaningful exchange about the property, even brief. Not voicemail, no answer, wrong number, dropped call or only greetings.
- AWS: Free plan, account created only when milestone 5 starts, budget alert first.
- Next step: project plan for milestone 1 (foundation).
