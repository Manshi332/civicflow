# CivicFlow
### Cleaner Cities. Happier Communities.

A civic issue management platform that connects **citizens, municipal officers, field technicians, and supervisors** through one end-to-end workflow: reporting, AI-assisted routing, dispatch authorization, field resolution, SLA tracking, escalation, and city-wide monitoring.

*From citizen complaint to field resolution, CivicFlow makes every civic issue visible, actionable, and accountable.*


![Python](https://img.shields.io/badge/python-3.10%2B-blue)
![Streamlit](https://img.shields.io/badge/built%20with-Streamlit-FF4B4B)


> **Live demo:** `https://civicflow.streamlit.app/` 

---

## Table of Contents
- [Problem](#problem)
- [Why Existing Approaches Fall Short](#why-existing-approaches-fall-short)
- [Our Solution](#our-solution)
- [How CivicFlow Works](#how-civicflow-works)
- [Four Role-Based Experiences](#four-role-based-experiences)
- [Feature Matrix](#feature-matrix)
- [System Architecture](#system-architecture)
- [End-to-End Workflow](#end-to-end-workflow)
- [AI & Intelligent Automation](#ai--intelligent-automation)
- [SLA & Escalation Engine](#sla--escalation-engine)
- [Authorization & Security](#authorization--security)
- [Reliability: Everything Fails Soft](#reliability-everything-fails-soft)
- [Technology Stack](#technology-stack)
- [Technology → Where It Is Used](#technology--where-it-is-used)
- [Project Structure](#project-structure)
- [Dashboard Screenshots](#dashboard-screenshots)
- [How CivicFlow Solves the Problem](#how-civicflow-solves-the-problem)
- [Why CivicFlow](#why-civicflow)
- [Quick Demo](#quick-demo)
- [Getting Started](#getting-started)
- [Running the Application](#running-the-application)
- [Configuration](#configuration)
- [Testing](#testing)
- [Deployment](#deployment)
- [Known Limitations](#known-limitations)
- [Future Scope](#future-scope)
- [Impact](#impact)
- [Design & UX](#design--ux)
- [Changelog, Team & License](#changelog-team--license)

---

## Problem

Civic issue reporting in most municipalities is still fragmented across phone calls, paper registers, and informal channels. This causes a handful of concrete, recurring failures:

- **Reporting is hard and language-limited.** A citizen describing an issue in English, Hindi, or Hinglish often has no structured way to submit it.
- **Routing is manual and inconsistent.** Nothing automatically decides which department (Electrical, Water, Roads, Sanitation) an issue belongs to.
- **Duplicate reports create noise.** The same pothole reported by five citizens can become five disconnected, untracked entries.
- **Citizens have no visibility once they report.** There's no shared place to track a complaint's status.
- **Field teams work from an undifferentiated queue**, with no consistent way to tell what's urgent from what's routine.
- **Nobody enforces response times.** Without SLA tracking, a critical ticket can sit unattended indefinitely.
- **Escalation doesn't happen on its own.** Someone has to notice a breached or disputed ticket manually.
- **Dispatch approval has no audit trail.** There's usually no consistent, explainable record of who authorized a costly emergency crew, or why.
- **Supervisors lack city-wide visibility.** There's no single view of hotspots, SLA compliance, or what to prioritize.

```
Citizen
   ↓
Complaint (text / photo / voice note)
   ↓
AI Triage & Routing
   ↓
Municipal Officer
   ↓
Field Resolution
   ↓
Supervisor Monitoring
   ↓
Citizen Feedback
```

---

## Why Existing Approaches Fall Short

| Challenge | Traditional Approach | CivicFlow |
|---|---|---|
| Reporting | Phone call or paper register, in a single language | In-app text with an optional photo, location and category; auto-detects English, Hindi, and Hinglish |
| Routing | A person reads the complaint and forwards it by hand | An explainable rule engine (`triage_rules.py`), optionally reviewed by a local LLM (`grievance_agent.py`), classifies department, ward, urgency, and team, and **shows its reasons** |
| Tracking | The citizen has to call back to ask for status | A ticket lifecycle (`lifecycle.py`) the citizen can follow under **My Complaints → Track Status** |
| Prioritization | First-come first-served, or ad hoc | Urgency scoring (1–5), an AI case summary, and ward-level hotspot detection bring the important tickets forward |
| Escalation | Someone has to remember to follow up | SLA timers auto-escalate breached or citizen-disputed tickets up the chain (`sla_escalation.py`) |
| Field Operations | Paper work orders | A structured queue per Field Technician with location, urgency, and required evidence |
| Supervisor Visibility | Spreadsheets, if anything | A live dashboard: heatmap, department breakdown, SLA compliance, escalation queue, AI priority brief |
| Citizen Feedback | Rarely captured | A 👍/👎 confirmation step that re-opens and escalates the ticket if the citizen disputes the fix |

CivicFlow doesn't claim to beat every traditional system on every dimension. It's a working prototype that demonstrates a **coherent, auditable, end-to-end pipeline**, where most such systems cover only one or two stages.

---

## Our Solution

CivicFlow implements the full civic-complaint lifecycle as one connected pipeline instead of a set of separate tools:

1. A **citizen** reports an issue in text, optionally with a photo, location, and category.
2. **Language detection** identifies English / Hindi / Hinglish and produces an English gloss for officers.
3. **AI triage** classifies department, ward, urgency, team, and a recommended action. A deterministic rule engine always runs; a local LLM (Strands + Ollama) reviews the result when it's available. Every ticket records **why** it was routed that way.
4. A **ticket** is created. If an active ticket already exists for the same department and locality, the report is **merged as a duplicate** instead.
5. The **Municipal Officer** reviews the AI-generated case summary and moves the ticket forward.
6. A **Field Technician** (or officer) dispatches a crew. The dispatch is gated by the **Cedar** policy engine.
7. The ticket moves through a defined **state machine**: `NEW → AI TRIAGED → ASSIGNED → IN PROGRESS → (AWAITING APPROVAL) → RESOLVED → CITIZEN VERIFIED → CLOSED`.
8. **SLA timers** run continuously against the ticket's urgency-based target.
9. **Escalation** fires automatically on an SLA breach or a citizen dispute.
10. The **Supervisor** monitors city-wide hotspots, SLA compliance, and an AI-generated priority brief.
11. The **citizen** confirms or disputes the resolution, closing the loop.

---

## How CivicFlow Works

At its core, CivicFlow is a **Streamlit application with one shared in-memory ticket store** (`core.py`, held in `st.session_state`). Four role-specific UI surfaces read and write it: `views.py` for citizens, and `staff_ui.py` for officers, technicians, and supervisors. All four operate on the same ticket lifecycle, SLA engine, and authorization layer.

The business logic (`triage_rules.py`, `lifecycle.py`, `sla_escalation.py`, `cedar_eval.py`, `hotspots.py`, `ai_insights.py`, `departments.py`) is plain Python with no UI imports, so it's fully covered by unit tests.

---

## Four Role-Based Experiences

### 1 Citizen

| Feature (as implemented) | What the citizen sees | Why it matters |
|---|---|---|
| **Home dashboard** | Welcome banner, personal stats (total / resolved / in progress / pending review), a report form, a mini issue map, and quick-pick common issues | One screen to report, track, and see the city at a glance |
| **Report an Issue** | **Text / Photo / Voice** tabs, an optional location field, a category selector (auto-detect or manual), and one-click sample complaints | Removes the friction of describing an issue in a fixed format |
| **AI routing result** | Ticket ID, language, department, ward, team, priority, and action, plus a **"Why was it routed this way?"** panel listing the exact reasons | The citizen can see *why* the system decided what it did |
| **Language handling** | The complaint is auto-detected as English, Hindi, or Hinglish, with an English gloss shown next to the original | Officers can act on a complaint without speaking the citizen's language |
| **My Complaints** | A table of every complaint the citizen has filed, with department, ward, status, priority, and last-updated time | Full personal history in one place |
| **Track Status** | A per-ticket lifecycle tracker plus the AI case summary, with a 👍/👎 confirmation step once a ticket is Resolved | Real-time visibility instead of "call back later" |
| **Map & Hotspots** | The same heatmap and ward-cluster map that staff use, plus the AI hotspot list | Shows what's happening across the city, not just the citizen's own ticket |
| **Common Issues** shortcuts | One-tap buttons (Street Light, Water Supply, Garbage, Pothole, Drainage, Other) that pre-fill a sample report | Faster reporting for the most frequent issue types |
| **Give Feedback** | An emoji rating plus free-text feedback, stored for the session | A lightweight satisfaction signal, separate from per-ticket confirmation |
| **Community** | Active city hotspots plus a short list of civic tips | Civic awareness beyond the citizen's own complaints |
| **Help & Support** | An urgent-helpline callout and an FAQ covering routing, SLA targets, disputing a fix, and language support | Answers the most common "how does this work?" questions in the app |

<img width="1916" height="970" alt="Citizen dashboard" src="https://github.com/user-attachments/assets/3dd28092-06a2-4a7a-9f51-9fc95bb9a17d" />

### 2 Municipal Officer

| Feature (as implemented) | What the officer does |
|---|---|
| **Dashboard** | KPI tiles (Critical / High / Medium / Low / SLA at risk), an assigned-to-you queue sorted by SLA urgency, a map, SLA compliance, the AI priority brief, recent activity, and quick actions |
| **Ticket Center (Command Center)** | Selects any ticket to see its **AI case summary**, lifecycle tracker, SLA gauge, escalation chain, and the next available action for the current state |
| **Approvals** | Two queues: high-urgency dispatches awaiting Cedar-gated authorization, and resolutions a technician has submitted that need officer sign-off (required whenever urgency ≥ 4) |
| **Resolution evidence review** | Views the technician's photo and the AI verification checklist (vision model or heuristics) before approving |
| **City Map & Hotspots** | The same heatmap and hotspot view as the Supervisor, scoped to active tickets |
| **Analytics** | Complaints by category, average resolution time by department, and per-ward SLA-met percentage |
| **Registry & Audit** | The full ticket registry and the authorization / lifecycle / escalation audit log |
| **Notifications** | SLA-risk and breach alerts for tickets in the officer's active set, plus city-wide broadcasts they can send |

<img width="1917" height="967" alt="Municipal officer dashboard" src="https://github.com/user-attachments/assets/1f4bf5ee-10fc-49ac-aecc-4047f4a31a3a" />

### 3 Field Technician

| Feature (as implemented) | What the technician does |
|---|---|
| **My Crew Queue** | Sees only tickets in the `ASSIGNED` or `IN PROGRESS` state, sorted by SLA urgency, with urgency badge, ward, department, and current SLA message |
| **Dispatch crew** | Moves a ticket from `ASSIGNED` to `IN PROGRESS`. This action is evaluated by the **Cedar** policy engine, which lets a technician self-dispatch only low-urgency Electrical & Power work under a cost ceiling; anything else needs an officer or supervisor |
| **Resolution evidence** | Uploads a completed-work photo and work notes; the AI verification step (vision model or heuristic checks) runs before the submission is accepted |
| **Ticket Center** | The same command-center detail view as the officer |
| **Map** | A read-only heatmap and ward view for situational awareness |

This role is the bridge between the digital ticket and the physical repair. It turns an abstract "ASSIGNED" ticket into a concrete work order with a location, an urgency, and a required proof-of-work step.

<img width="1917" height="967" alt="Field technician dashboard" src="https://github.com/user-attachments/assets/7f18ea4a-f389-4119-bd21-ed8087d9d2f5" />

### 4 Supervisor

| Feature (as implemented) | What the supervisor sees |
|---|---|
| **City-wide dashboard** | KPI tiles for total complaints, critical issues, SLA breaches, resolved this week, and active field crews |
| **City Issue Heatmap** | A PyDeck map with heatmap, ward-cluster, and per-issue marker layers; clicking through opens a ward detail panel |
| **Critical & Escalated Tickets** | A ranked list of urgency-5, at-risk, and breached tickets, each one click from opening |
| **Department-wise Tickets** | A bar breakdown of complaint volume by department |
| **SLA Compliance** | A donut chart of on-time / at-risk / breached tickets |
| **AI Priority Brief** | A ranked "what to fix first" list that blends hotspot scores with raw open-ticket signals |
| **Escalation Queue** | Every ticket that has escalated, been disputed by a citizen, or is at risk of or past its SLA |
| **Recent Activity** | A live feed of the latest lifecycle transitions across all tickets |
| **All Tickets / Registry & Audit** | The full ticket command center plus the complete audit log, downloadable as CSV |
| **Team Management** | Per-team counts (active / in progress / critical / breached) and a manual ticket-reassignment tool |
| **Ward Analytics** | The same category, resolution-time, and SLA-by-ward breakdown that officers see |
| **Approvals** | The same dispatch and resolution approval queues as the officer |
| **Policy & Authorization** | The Cedar decision log, an interactive authorization simulator (pick a role and a ticket, see the decision), and the raw `policies.cedar` source |
| **Reports** | A downloadable registry CSV plus the full AI Priority Brief |
| **Notifications** | SLA alerts plus the ability to send a city-wide broadcast |

<img width="1910" height="916" alt="Supervisor dashboard" src="https://github.com/user-attachments/assets/22693941-7e4d-4100-bd2d-935f2c55e9f1" />

---

## Feature Matrix

| Feature | Citizen | Officer | Field Technician | Supervisor |
|---|:---:|:---:|:---:|:---:|
| Report Issue | ✅ | | | |
| Multilingual Intake (EN/HI/Hinglish) | ✅ | | | |
| Explainable Routing ("why this department?") | ✅ | ✅ | ✅ | ✅ |
| Ticket Tracking | ✅ | ✅ | ✅ | ✅ |
| AI Case Summary | ✅ | ✅ | ✅ | ✅ |
| Duplicate Merge | ✅ (automatic) | | | |
| Dispatch Authorization (Cedar) | | ✅ | ✅ (restricted) | ✅ |
| Resolution Evidence & Verification | ✅ (views) | ✅ | ✅ (submits) | ✅ |
| SLA Monitoring | | ✅ | ✅ | ✅ |
| Automatic Escalation | | ✅ | | ✅ |
| Field Work Queue | | | ✅ | |
| City Heatmap | ✅ | ✅ | ✅ | ✅ |
| Ward Analytics | | ✅ | | ✅ |
| AI Hotspot Detection | ✅ (view only) | ✅ | | ✅ |
| AI Priority Brief | | ✅ (view) | | ✅ |
| Team Reassignment | | | | ✅ |
| Full-Text Ticket Search | ✅ | ✅ | ✅ | ✅ |
| Audit Log / Registry | | ✅ | | ✅ |
| Feedback / Community | ✅ | | | |
| Broadcast Notifications | (receives) | ✅ (sends) | (receives) | ✅ (sends) |

---

## System Architecture

```mermaid
flowchart TB
    Citizen["Citizen"]
    Officer["Municipal Officer"]
    Technician["Field Technician"]
    Supervisor["Supervisor"]

    UI["CivicFlow UI — Streamlit\napp.py · views.py · staff_ui.py · layout.py · theme.py"]

    Rules["Rule-based Triage\ntriage_rules.py + departments.py\ndepartment, ward, urgency, reasons"]
    Agent["Grievance Agent\ngrievance_agent.py + prompts.py\nStrands Agent + local Ollama LLM\n(validated, optional)"]
    Insights["AI Insights\nai_insights.py\nlanguage detection, case summaries,\npriority brief"]
    Hotspots["Hotspot Engine\nhotspots.py\n24h-vs-24h ward complaint analysis"]
    Evidence["Evidence Verification\nevidence.py\nOllama vision model (llava)\n+ heuristic fallback"]

    Lifecycle["Ticket Lifecycle Engine\nlifecycle.py — state machine"]
    SLA["SLA & Escalation Engine\nsla_escalation.py"]
    Auth["Cedar Policy Engine\ncedar_eval.py + policies.cedar"]

    Core["Application State\ncore.py — session-scoped ticket store"]
    Search["OpenSearch Index\nopensearch_search.py (optional)"]
    Notify["Dispatch Notifications\ndispatch_notifier.py — SNS via LocalStack"]
    Geo["Map / Geo Intelligence\ngeo_intel.py — PyDeck"]

    Citizen --> UI
    Officer --> UI
    Technician --> UI
    Supervisor --> UI

    UI --> Agent
    Agent --> Rules
    UI --> Insights
    UI --> Hotspots
    UI --> Evidence
    UI --> Lifecycle
    UI --> SLA
    UI --> Auth
    UI --> Geo

    Agent --> Core
    Insights --> Core
    Hotspots --> Core
    Evidence --> Core
    Lifecycle --> Core
    SLA --> Core
    Auth -->|ApproveDispatch decision| Lifecycle
    Core --> Search
    Lifecycle -->|dispatch authorized| Notify
```

### Layers explained

| Layer | Modules | Responsibility |
|---|---|---|
| **Presentation** | `app.py`, `views.py`, `staff_ui.py`, `layout.py`, `theme.py` | Role-based pages, header (search, bell, user switch), sidebar navigation and system status, design system |
| **Application / workflow** | `core.py`, `lifecycle.py` | Shared state, seed data, intake, duplicate merge, dispatch, resolution, citizen closure, audit log; the ticket state machine and role rules |
| **Domain data** | `departments.py` | Departments, crews, map colours, and known localities with their wards, shared by every module |
| **AI** | `triage_rules.py`, `grievance_agent.py`, `prompts.py`, `ai_insights.py`, `evidence.py` | Triage (rules + optional LLM), language detection and gloss, case summaries, priority brief, evidence verification |
| **SLA / escalation** | `sla_escalation.py`, `hotspots.py` | SLA status, auto-escalation, explainable escalation reports, 24h-vs-24h hotspot detection |
| **Authorization** | `cedar_eval.py`, `policies.cedar` | Cedar policy evaluation for dispatch, with a Python mirror fallback |
| **Data / persistence** | `st.session_state` (in `core.py`) | Tickets, audit log, and feedback live in session state (prototype) |
| **External services** | `dispatch_notifier.py`, `opensearch_search.py`, Ollama | SNS events, full-text search, local LLM, and vision model. All optional, all fail soft |

---

## End-to-End Workflow

```mermaid
flowchart LR
    A["Citizen reports<br/>text + optional photo"] --> B["Language detection<br/>and gloss"]
    B --> C["AI triage<br/>department, ward, team, urgency + reasons"]
    C --> D{"Same department and<br/>locality already open?"}
    D -- Yes --> E["Merge as duplicate<br/>raise urgency if higher"]
    D -- No --> F["Create ticket<br/>NEW to AI TRIAGED to ASSIGNED"]
    E --> G["Dispatch crew<br/>Cedar check + SNS event"]
    F --> G
    G --> H["Technician submits<br/>photo evidence"]
    H --> I["AI evidence verification"]
    I --> J{"Urgency 4 or 5?"}
    J -- Yes --> K["Officer approval"]
    J -- No --> L["Resolved"]
    K --> L
    L --> M{"Citizen response"}
    M -- Confirms --> N["Citizen verified, then Closed"]
    M -- Disputes --> O["Reopened and escalated<br/>to Supervisor"]
    O --> G
```

| Stage | What happens |
|---|---|
| Report | Complaint text is captured with an optional photo, location, and category |
| Triage | Department, ward, team, urgency, priority label, recommended action, and the **reasons** behind them are produced |
| Duplicate check | Same department and same known locality as an active ticket → merged |
| Ticket | A new ticket goes `NEW → AI TRIAGED → ASSIGNED` |
| Dispatch | A role dispatches; Cedar returns ALLOW or DENY; on ALLOW an SNS event is published and the ticket moves to `IN PROGRESS` |
| Evidence | The photo and notes are verified; failing evidence is flagged for review |
| Approval | Urgency ≥ 4 goes through `AWAITING APPROVAL` |
| SLA | Every rerun re-evaluates SLA status and escalates when thresholds pass |
| Closure | The citizen confirms (`CITIZEN VERIFIED`) and an officer closes, or the citizen disputes and the ticket returns to `IN PROGRESS` |
| Monitoring | Supervisors watch the whole flow through dashboards |

---

## AI & Intelligent Automation

| Feature | Type | Input → Output | Where used | If AI/service is unavailable |
|---|---|---|---|---|
| **Complaint triage** (`triage_rules.py`) | Weighted keyword engine (English + Hinglish) | Raw text → department, ward, urgency, team, action, clean title, **reasons** | `core.ingest_complaint` | Always runs; needs nothing external |
| **LLM review** (`grievance_agent.py`) | Strands Agent + Ollama (`llama3.2` by default) with a Pydantic-typed tool `emit_orchestrated_ticket` | Raw text → the same fields | Same | Skipped after a 1-second health check. When it does run, its output is **validated**: the department must be a known one, the ward must look like `Ward N`, and it may **raise but never lower** urgency |
| **Language detection + gloss** (`ai_insights.py`) | Dictionary / rule based | Text → `English`, `Hindi` (Devanagari) or `Hinglish` (romanised marker words) + a word-by-word English gloss | Routing card, case summary, registry | Pure local code. The gloss isn't machine translation, and Devanagari text has no dictionary entries |
| **Duplicate detection** (`core.py`) | Rule based | Department + locality vs. active tickets → merge, or a new ticket | Intake | n/a |
| **AI case summary** (`ai_insights.generate_case_summary`) | Keyword based | Ticket → problem, location, duration open, impact bullets, priority, action | Command center, citizen track view | Pure local code |
| **AI priority brief** (`ai_insights.generate_priority_brief`) | Scoring heuristic | Tickets + hotspots → ranked wards (score = hotspot score + 5 × critical + complaints) | Supervisor dashboard, Reports | Pure local code |
| **Hotspot detection** (`hotspots.py`) | Deterministic statistics | Report timestamps → growth in the last 24 h vs the previous 24 h, per ward and department, with "because" reasons | Dashboards, Community | Pure local code |
| **Resolution evidence check** (`evidence.py`) | Vision model (`llava`) **or** heuristics | Photo + filename + notes + ticket → checks for photo quality, subject, GPS distance (EXIF, ≤ 1.5 km), and whether the issue is resolved | Evidence form | Falls back to heuristics (image sanity, EXIF GPS, filename and notes keywords). The UI says which mode ran |
| **Escalation reasoning** (`sla_escalation.py`) | Rule based | Ticket + SLA → reasons (sensitive sites, hazard keywords, duplicates, disputes) and a recommended action | Command center, Escalations page | Pure local code |
| **Full-text search** (`opensearch_search.py`) | OpenSearch fuzzy `multi_match` | Query → ranked ticket IDs | Header search | Falls back to a substring scan over the same fields |

### How triage decides

| Step | Logic |
|---|---|
| **Department** | Weighted keywords per department, e.g. *kachra / garbage / bins → Sanitation*, *paani / pipe / hydrant → Water*, *bijli / cable / transformer → Electrical*, *sadak / gaddha / pothole → Roads*. A category the citizen picks always wins. |
| **Ward** | "ward 14" in the text → Ward 14. Otherwise a known locality: Market → Ward 9, Sector 4 → Ward 4, Dayalpur/Daulatpur → Ward 12. |
| **Urgency** | Hazard words (*live wire, snapped, gas leak, burst, pothole, blocked…*) set the level, then **+1 near a school, hospital, or children**. |
| **Title** | A cleaned first sentence of the complaint, with filler words and form prefixes removed. |

---

## SLA & Escalation Engine

**SLA** is the response-time target attached to each ticket by urgency:

| Urgency | Label | SLA target |
|:---:|---|---|
| 5 | Critical | 30 min |
| 4 | High | 2 h |
| 3 | Medium | 12 h |
| 2 | Routine / Low | 24 h |
| 1 | Low | 72 h |

**Status for open tickets**

| Status | Rule |
|---|---|
| `ON TRACK` | < 70% of the SLA used |
| `AT RISK` | ≥ 70% used |
| `BREACHED` | ≥ 100% used |
| `MET` / `MISSED` | For closed tickets: resolved inside or after the target. The clock stops at `RESOLVED` and restarts if the ticket is reopened |

**Escalation chain:** Field Technician → Municipal Officer → Supervisor.

- At **100%** of the SLA the ticket escalates to the **Municipal Officer**.
- At **150%** it escalates to the **Supervisor**.
- A **citizen dispute** escalates straight to the **Supervisor**.
- Escalation runs on every app rerun, is idempotent (each level fires once), and writes a note to the ticket history and the audit log.

Supervisors see escalations in *Critical & Escalated Tickets*, the *Escalation Queue*, the *Escalations* page, and the SLA Compliance card.

---

## Authorization & Security

Dispatching a crew commits money and people, so it's guarded by **Cedar** policies (`policies.cedar`), evaluated by `cedar_eval.py` with the `cedarpy` engine. If `cedarpy` isn't installed, a **Python mirror** of the same rules is used, and the decision says so.

| Policy | Effect |
|---|---|
| `EmergencyDispatchPolicy` | Municipal Officers may approve dispatch |
| `SupervisorFullAuthority` | Supervisors hold full dispatch authority |
| `NoSelfDispatchOnHighUrgency` | **Forbids** Field Technicians for urgency ≥ 4 |
| `FieldTechLowUrgencyElectrical` | Field Technicians may self-dispatch only urgency < 4, Electrical & Power, cost ≤ ₹25,000 |

- **Protected action:** `ApproveDispatch` (the `ASSIGNED → IN PROGRESS` step).
- **Where it runs:** `core.dispatch_crew`, called from the command center and the Approvals page.
- **Explainability:** every decision is stored on the ticket and in the audit log, and shown in **Authorization Details** (flow, principal, action, resource, cost, decision, policy ID, reason, engine). Supervisors can replay decisions in the **Policy simulator**.
- **Other steps** (approve resolution, close, citizen confirm) are guarded by role lists in `lifecycle.py`, not by Cedar.
- **SNS via LocalStack:** on an allowed dispatch, `dispatch_notifier.py` publishes a `DISPATCHED_TO_FIELD` event to the `civictech-dispatch-events` topic. Locally this uses **LocalStack** with mock credentials, so no AWS account is needed. Real AWS keys are never stored in the code.

![Cedar denies a technician's dispatch](docs/cedar-deny.png)
*A Field Technician tries to dispatch a critical ticket, and Cedar denies it with the policy and reason.*

---

## Reliability: Everything Fails Soft

CivicFlow runs with **zero setup**. Every external service is optional and detected automatically. The sidebar's **🔌 System status** panel shows which mode each integration is in.

| Integration | When available | Fallback |
|---|---|---|
| LLM triage (Strands + Ollama `llama3.2`) | LLM reviews the rule engine's result | Rule engine only (1-second health check, cached) |
| Photo check (Ollama `llava`) | Vision model judges the photo | Image quality + EXIF GPS + notes heuristics |
| Cedar (`cedarpy`) | Real Cedar engine | Python mirror of `policies.cedar` |
| Dispatch alerts (SNS via LocalStack / AWS) | Event published | Recorded locally (2-second timeout, cached offline flag, so the UI never freezes) |
| Search (OpenSearch) | Fuzzy full-text search | In-memory substring search |
| Optional packages (`strands-agents`, `boto3`) | Used | The app still starts and works without them |

---

## Technology Stack

**Frontend**
- Streamlit (wide layout, custom CSS design system), PyDeck (heatmap, clusters, markers), pandas, inline SVG icons

**Backend / application**
- Python 3.10+ (3.11 in Docker and CI), a dataclass-based lifecycle state machine, Pydantic schemas

**AI / ML**
- Strands Agents SDK with the Ollama model provider (`llama3.2` by default, configurable)
- Ollama vision model (`llava` by default) for resolution evidence
- Rule-based engines for triage, language detection, summaries, hotspots, and the priority brief

**Data / storage / search**
- Streamlit session state (prototype store)
- OpenSearch (`opensearch-py`), optional full-text search

**Authorization / security**
- Cedar policies via `cedarpy` (with a Python mirror fallback)

**Infrastructure / DevOps**
- Dockerfile (`python:3.11-slim`, non-root user, health check) and a compose stack: app + Ollama + LocalStack (SNS) + OpenSearch
- Docker or Finch for build and compose; boto3 for SNS; LocalStack for a local AWS-compatible endpoint
- GitHub Actions CI running the test suite on every push

**Development tools**
- pytest + Streamlit `AppTest` (82 tests), Pillow (image handling, placeholder photos, EXIF), environment-variable configuration

## Technology → Where It Is Used

| Technology | Where used | Purpose |
|---|---|---|
| Python | All modules; `Dockerfile` | Application logic |
| Streamlit | `app.py`, `views.py`, `staff_ui.py`, `layout.py`, `theme.py` | Role-based dashboards, navigation, forms |
| PyDeck | `geo_intel.py`, `staff_ui.py`, `views.py` | Heatmap, ward clusters, issue markers, click-to-select ward |
| pandas | `geo_intel.py`, `staff_ui.py`, `views.py` | Map data frames, tables, charts, CSV export |
| Pillow | `core.py`, `evidence.py` | Demo photos; image sanity checks and EXIF GPS |
| Pydantic | `grievance_agent.py` | Typed ticket schema for the agent tool |
| Strands Agents SDK | `grievance_agent.py`, `prompts.py` | Agent + `@tool emit_orchestrated_ticket` for triage |
| Ollama (`llama3.2`) | `grievance_agent.py` | Local LLM for the triage agent |
| Ollama (`llava`) | `evidence.py` | Vision check of resolution photos |
| Cedar / `cedarpy` | `cedar_eval.py`, `policies.cedar` | Dispatch authorization with explainable decisions |
| boto3 | `dispatch_notifier.py` | SNS publish |
| LocalStack (SNS) | `docker-compose.yml`, `dispatch_notifier.py` | Local AWS-compatible SNS endpoint |
| OpenSearch / `opensearch-py` | `opensearch_search.py`, `core.py`, `staff_ui.render_search` | Indexing tickets on every change, and fuzzy search |
| Docker / Finch | `Dockerfile`, `docker-compose.yml` | Build and run the whole stack |
| pytest / `AppTest` | `tests/` | Unit tests and end-to-end UI tests |
| GitHub Actions | `.github/workflows/tests.yml` | Runs the tests on every push |

---

## Project Structure

```text
civicflow/
├── app.py                  # Entry point: routing, header, sidebar, time machine, system status, auto-escalation
├── core.py                 # State, seed data, intake, duplicate merge, dispatch, resolution, citizen closure, audit log
├── departments.py          # Departments, crews, map colours, known localities → wards
├── triage_rules.py         # Explainable rule-based triage (department, ward, urgency, title, reasons)
├── grievance_agent.py      # Optional Strands + Ollama agent, validated against the rule engine
├── prompts.py              # System prompt for the triage agent
├── lifecycle.py            # Ticket state machine and role rules
├── sla_escalation.py       # SLA targets, status, auto-escalation, escalation reports
├── hotspots.py             # 24 h vs previous-24 h hotspot detection
├── geo_intel.py            # PyDeck heatmap, clusters, markers, ward drill-down
├── ai_insights.py          # Language detection, gloss, case summary, priority brief
├── evidence.py             # Resolution-evidence verification (llava or heuristics)
├── cedar_eval.py           # Cedar authorization + Python mirror
├── policies.cedar          # Dispatch policies
├── dispatch_notifier.py    # SNS publisher (LocalStack by default)
├── opensearch_search.py    # Optional OpenSearch index/search with fallback
├── views.py                # Citizen pages + shared components (command center, evidence, analytics)
├── staff_ui.py             # Officer / Technician / Supervisor dashboards and pages
├── layout.py               # Design system CSS, SVG icons, header, sidebar nav
├── theme.py                # Base theme, brand block, pills, stat cards
├── tests/                  # 82 pytest tests (logic + Streamlit AppTest UI flows)
├── docs/                   # Screenshots used in this README
├── .github/workflows/      # CI: runs the tests on every push
├── .streamlit/config.toml  # Streamlit theme and settings
├── Dockerfile
├── docker-compose.yml      # Full stack: app + Ollama + LocalStack + OpenSearch
├── requirements.txt        # App dependencies
├── requirements-dev.txt    # Test dependencies
├── CHANGELOG.md
├── LICENSE
└── README.md
```

| File | Responsibility |
|---|---|
| `app.py` | Chooses the view for the active role; runs SLA auto-escalation on every rerun; shows system status |
| `core.py` | The single source of business actions; re-indexes tickets into OpenSearch after each change |
| `triage_rules.py` | Pure, testable triage logic; every decision returns its reasons |
| `views.py` | The citizen experience; also hosts shared components used by staff pages |
| `staff_ui.py` | Staff dashboards and pages, search results, quick actions |
| `layout.py` | Header with working search, bell, and user switch; sidebar with icons; equal-height card CSS |

---

## Dashboard Screenshots

### Citizen: report and AI routing
![Citizen report and routing](docs/citizen-report.png)
*Report form with Text / Photo / Voice tabs, and the AI routing result with its "Why was it routed this way?" reasons.*

### Field Technician Dashboard

My Crew Queue Page
<p align="center">
  <img src="https://github.com/user-attachments/assets/b8961342-9953-4cc5-873d-7db5b5f78331" width="48%">
  <img src="https://github.com/user-attachments/assets/1620fec0-d754-4d5a-b75a-e2561b8eac2c" width="48%">
</p>
Ticket Center Page
<p align="center">
  <img src="https://github.com/user-attachments/assets/690e067f-0170-45b1-b0ed-08140af034a9" width="48%">
  <img src="https://github.com/user-attachments/assets/77113213-0d7d-487a-b0c0-8b39d6e5dcc0" width="48%">
</p>
Map Page
<p align="center">
  <img src="https://github.com/user-attachments/assets/abb98cbd-5d36-4f33-aea6-6b41e93bdabc" width="48%">
  <img src="https://github.com/user-attachments/assets/b89d84c0-91c6-45b4-8258-b4d0e508ffe9" width="48%">
</p>
Notification Page
<p align="center">
  <img src="https://github.com/user-attachments/assets/91c16245-f9a6-4f8f-9283-7ec905da23ef" width="48%">
</p>

### Supervisor Dashboard
*City heatmap with hotspot ward panel, critical and escalated tickets, department mix, SLA compliance, escalation queue.*
<img width="1912" height="915" alt="Supervisor dashboard" src="https://github.com/user-attachments/assets/664d4872-946c-48b8-9f77-77399c67fe6f" />
<img width="1915" height="903" alt="Supervisor dashboard" src="https://github.com/user-attachments/assets/77defeca-7ef1-4bed-b933-b40c95b2c099" />
<img width="1917" height="913" alt="Supervisor dashboard" src="https://github.com/user-attachments/assets/b8792180-3926-4969-85d2-847accd9a1ac" />

### Escalations
![Explainable escalation](docs/escalations.png)
*Each escalated ticket lists its reasons and a recommended action.*

### Ticket / Command Center
*AI case summary, lifecycle, SLA, actions, evidence verification, and authorization details.*
<img width="1912" height="925" alt="Command center" src="https://github.com/user-attachments/assets/9c64d8c8-c0c7-4d97-b912-951f4e224878" />
<img width="1912" height="921" alt="Command center" src="https://github.com/user-attachments/assets/1d597f72-accd-4981-8bf4-83b51fee84d9" />
<img width="1917" height="917" alt="Command center" src="https://github.com/user-attachments/assets/836e6dbf-fa5b-4218-9481-85eec24cb4d4" />

### AI / Analytics
*Category counts, resolution times, ward SLA performance, and the AI priority brief.*
<img width="1917" height="911" alt="Analytics" src="https://github.com/user-attachments/assets/38602ea2-cc2f-493b-8f70-ed02e36230ea" />

---

## How CivicFlow Solves the Problem

| Problem | CivicFlow mechanism | Result |
|---|---|---|
| Difficult reporting | Text / Photo / Voice tabs, sample complaints, language detection | Structured tickets from free-form input |
| Poor routing | Explainable rule engine + optional LLM; team and action assigned automatically | Every ticket starts with a department, team, urgency, and the reasons for them |
| Duplicate work | Department + locality merge | One ticket with a growing report count |
| Lack of transparency | Lifecycle tracker, notifications, citizen confirm/dispute | Citizens see progress and can challenge a fix |
| Delayed resolution | Urgency-based SLA targets | Every open ticket has a deadline and a status |
| SLA failures | Automatic escalation Officer → Supervisor | Breaches surface without anyone having to remember to check |
| Lack of field coordination | Crew queue, Cedar-checked dispatch, SNS event, evidence upload | Clear work items and proof of completion |
| Unclear authority | Cedar policies, decision log, simulator | Every dispatch decision has a reason |
| Lack of city-wide visibility | Heatmap, hotspots, analytics, priority brief, reports | Supervisors can see where to act first |

## Why CivicFlow

| Characteristic | In the implementation |
|---|---|
| **End-to-end lifecycle** | Eight states from `NEW` to `CLOSED`, with reopen on dispute |
| **Four role experiences** | Separate navigation, dashboards, and permissions per role |
| **Explainable AI** | Routing, escalation, hotspots, and authorization all show their reasons; fallbacks are stated in the UI |
| **Safety-first AI** | LLM output is validated and can only raise urgency, never lower a safety signal |
| **SLA-aware workflow** | Targets, status, automatic escalation, and reasons |
| **Evidence-based resolution** | A photo is required, verified by a vision model or transparent heuristics; failed evidence is flagged |
| **Policy-guarded actions** | Cedar policies with logged, explainable decisions |
| **Runs fully local** | LLM, events, and search run in local containers; no cloud account needed |
| **Fails soft** | Ollama, SNS, OpenSearch, and cedarpy are all optional, with fallbacks |
| **Tested** | 82 automated tests and CI on every push |

---

## Quick Demo

1. **Open the app.** You start as **Citizen (Priya Singh)** with 4 demo complaints.
2. **New ticket:** *Report an Issue → Try a sample complaint →* "Sanitation overflow (Ward 14)" → **Use** → **Submit Complaint**. A new ticket is created; the routing card shows the Hinglish tag, an English gloss, and *Why was it routed this way?*
3. **Duplicate merge:** submit the "High voltage cable snapped" sample. It merges into the existing Dayalpur electrical ticket (`CF-1042`).
4. **Switch role** (header → **Switch**) to **Field Technician**. Open `CF-1042` in *Ticket Center* and press **Dispatch crew**. Cedar returns **DENY** (urgency ≥ 4), and *Authorization Details* explains why.
5. **Switch to Municipal Officer** → *Approvals* → **Dispatch** `CF-1042`. Cedar returns **ALLOW**, and an SNS event is published (or recorded locally if LocalStack is offline).
6. **Switch to Field Technician** → open an `IN PROGRESS` ticket → upload any JPG/PNG (≥ 200 px) with notes such as "cable replaced" → review the AI verification → **Submit Resolution**.
7. **Switch to Officer** → *Approvals* → **Approve** the resolution.
8. **Switch to Citizen** → *Track Status* → **👎** with a reason. The ticket reopens and escalates to the Supervisor. (Or press **👍** to confirm.)
9. **Sidebar → Time machine → +2h.** Switch to **Supervisor** → *Dashboard* and watch the SLA breaches, the *Escalation Queue*, and *Critical & Escalated Tickets*.
10. **Supervisor extras:** *Team Management* (reassign a ticket), *Reports* (priority brief + CSV), *Policy & Authorization* (simulator), and the sidebar's **🔌 System status**.

---

## Getting Started

### Prerequisites

| Requirement | Needed for |
|---|---|
| Python 3.10+ (3.11 recommended) | Running the app |
| `pip` | Installing dependencies |
| Ollama with `llama3.2` and `llava` *(optional)* | Agent triage review and vision verification (rules and heuristics are used otherwise) |
| LocalStack (SNS) *(optional)* | SNS events on dispatch |
| OpenSearch *(optional)* | Fuzzy ticket search |
| Docker or Finch *(optional)* | One-command full stack |

### Clone and install

```bash
git clone https://github.com/Manshi332/civicflow.git
cd civicflow

# Linux / macOS
python3 -m venv .venv
source .venv/bin/activate

# Windows (Command Prompt)
python -m venv .venv
.venv\Scripts\activate

pip install -r requirements.txt
```

## Running the Application

**Option A: app only** (every optional service degrades gracefully)

```bash
streamlit run app.py
```

Open **http://localhost:8501**.

**Option B: turn on local AI** (no containers)

Install [Ollama](https://ollama.com), then run `ollama pull llama3.2` and `ollama pull llava`, and restart the app. The **System status** panel will show *"online (llama3.2)"*.

**Option C: full local stack** (app + Ollama + LocalStack + OpenSearch), with Docker or Finch

```bash
docker compose up -d          # or: finch compose up -d

# one-time setup
docker compose exec ollama ollama pull llama3.2
docker compose exec ollama ollama pull llava
docker compose exec localstack awslocal sns create-topic --name civictech-dispatch-events
```

Then open **http://localhost:8501**. The compose file sets the service URLs for the app container.

**Option D: image only**

```bash
docker build -t civicflow .   # or: finch build -t civicflow .
docker run -p 8501:8501 civicflow
```

---

## Configuration

| Variable | Default | Purpose |
|---|---|---|
| `CIVIC_USE_LLM` | `1` | Set to `0` to skip the LLM and use rules only |
| `OLLAMA_HOST` | `http://localhost:11434` | Ollama server |
| `OLLAMA_MODEL_ID` | `llama3.2` | Triage model |
| `CIVIC_USE_VISION` / `CIVIC_VISION_MODEL` | `1` / `llava` | Photo-check model |
| `CIVICFLOW_USE_LOCALSTACK` | `1` | `1` = LocalStack, `0` = real AWS SNS (uses your existing IAM role or credentials) |
| `LOCALSTACK_ENDPOINT` | `http://localhost:4566` | LocalStack URL |
| `CIVICFLOW_SNS_TOPIC_ARN` | LocalStack demo topic | SNS topic for dispatch alerts |
| `AWS_REGION` | `us-east-1` | AWS region |
| `CIVIC_USE_OPENSEARCH` / `OPENSEARCH_HOST` | `1` / `http://localhost:9200` | Search backend |

Never commit real AWS keys or `.env` files.

---

## Testing

```bash
pip install -r requirements-dev.txt
pytest
```

The **82 tests** run offline in about 15 seconds (`tests/conftest.py` switches external services off). They cover:

- **Triage:** department, ward, urgency, titles, category override, whole-word matching, and running without optional packages
- **Lifecycle & SLA:** role checks, invalid transitions, required evidence, officer approval, dispute reopen, SLA levels, idempotent escalation, escalation reasons
- **Cedar:** every policy, plus the Python mirror giving the same answers as the real engine
- **Insights:** language detection, gloss, hotspot windows, priority brief
- **Evidence:** invalid, blank, tiny, and good photos
- **UI (Streamlit `AppTest`):** every page for every role renders without errors; submitting, rejecting, and merging complaints; Cedar DENY for a technician and ALLOW for an officer

GitHub Actions runs the suite on every push (`.github/workflows/tests.yml`).

---

## Deployment

**Streamlit Community Cloud (free):** push this repo to GitHub, go to [share.streamlit.io](https://share.streamlit.io), choose **New app**, pick the repo with `app.py` as the main file, and click **Deploy**. It runs in fallback mode there (no Ollama, LocalStack, or OpenSearch), and every feature still works.

---

## Known Limitations

- Data lives in the **browser session** (Streamlit session state) and is seeded with demo tickets. Refreshing the page starts a fresh demo.
- **Voice notes are recorded but not transcribed.** The text box is what gets triaged.
- The Hindi/Hinglish translation is a **word-by-word gloss**, not full machine translation.
- The demo city (Dayalpur, Patna), its wards, and coordinates are illustrative.
- Role switching is a demo convenience; there's no real login yet.

## Future Scope

> These are possibilities, **not** implemented features.

- Real authentication and identity integration
- A production database instead of session state
- Managed cloud deployment (managed SNS and search endpoints can already be selected through environment variables)
- Real speech-to-text for voice notes, and computer-vision analysis of citizen photos
- Proper machine translation and Devanagari support
- Geocoding and real ward boundaries instead of a fixed location table
- Real-time push/SMS notifications to citizens
- A mobile application
- Predictive maintenance and forecasting from historical tickets
- Crew rosters, per-technician assignment, and availability

## Impact

| Audience | Value |
|---|---|
| **Citizens** | Easier reporting in their own language, visibility of progress, a way to dispute a fix |
| **Municipal Officers** | A prioritised queue, AI case summaries, clear approval tasks, an audit trail |
| **Field Teams** | Actionable work items with context, guardrails on dispatch, evidence-based completion |
| **Supervisors** | City-wide visibility, SLA monitoring, escalation management, analytics, and reports |

## Design & UX

- **Role-specific dashboards**, each with its own sidebar navigation.
- **A consistent design system** in `layout.py`: Inter typeface, KPI cards, card containers, pill badges, and inline SVG icons.
- **Status colours:** red / orange / yellow / green for urgency; coloured pills for lifecycle state and SLA status.
- **Information hierarchy:** the KPI row first, then the map and critical items, then the analytics and operations cards.
- **Maps and analytics:** a PyDeck heatmap with ward clusters, department bars, an SLA donut, and Streamlit charts.
- **Action-oriented flows:** buttons open the relevant ticket, page, or approval directly.
- **Desktop-first:** designed for a wide layout.

---

