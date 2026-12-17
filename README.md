# 🏛️ CivicFlow: AI Grievance Triage & Escalation Platform

**CivicFlow turns messy citizen complaints, written in English, Hindi or Hinglish, into routed, prioritised, SLA-tracked tickets.** Each decision comes with a reason, from routing to who may dispatch a crew.

Citizens report problems like *"Bijli ka taar toot kar school ke paas latak raha hai"*. CivicFlow:
- works out the department, ward, urgency and crew
- merges duplicate reports
- enforces who can approve a dispatch with **Cedar** policies
- escalates automatically when an SLA is about to be missed
- checks the repair photo before a ticket can close



> **Live demo:** `https://YOUR-APP.streamlit.app`

| Citizen reports an issue | Supervisor command centre |
|---|---|
| ![Report](docs/citizen-report.png) | ![Supervisor](docs/supervisor-dashboard.png) |
| **Cedar blocks an unsafe dispatch** | **Explainable escalation** |
| ![Cedar](docs/cedar-deny.png) | ![Escalations](docs/escalations.png) |

> Map tiles are loaded from the internet at runtime. They didn't load in the environment where these screenshots were taken, so the map areas look blank here.

---

## ✨ Features

### For citizens
- **Report in any style.** Free text in English, Hindi (Devanagari) or Hinglish, an optional photo, a location and a category. Sample complaints are one click away.
- **Instant AI routing result**, showing the department, ward, crew, priority and action, plus a **"Why was it routed this way?"** panel listing the exact reasons.
- **Duplicate detection.** A second report of the same problem in the same locality is merged into the existing ticket and can raise its urgency.
- **Track status** with a step-by-step lifecycle tracker. You can **confirm the fix** or **dispute it** (the dispute needs a reason, and it re-opens the ticket and escalates it to a Supervisor).
- Map and hotspots, feedback, community tips and help.

### For staff (Field Technician · Municipal Officer · Supervisor)
- **Ticket command centre**: an AI case summary (with translation), lifecycle, SLA timer, escalation chain, actions, and full history.
- **8-state lifecycle**: New → AI Triaged → Assigned → In Progress → Awaiting Approval → Resolved → Citizen Verified → Closed. Each step is restricted to specific roles. Urgent tickets (4–5) need officer sign-off.
- **Cedar authorization** for crew dispatch (`policies.cedar`). For example, a Field Technician **cannot** dispatch urgency ≥ 4 work, and may self-dispatch only low-urgency electrical work up to ₹25,000. Every ALLOW or DENY shows the policy and the reason, and there's a **policy simulator**.
- **SLA engine**: targets from 30 minutes (critical) to 3 days (low). Tickets turn *at risk* at 70% of the target. Escalation goes **Technician → Officer → Supervisor** automatically, with an explainable report (nearby school or hospital, hazard keywords, duplicate count, disputes).
- **Resolution evidence check**: the photo is checked for quality, a GPS distance to the reported location (from EXIF), and a description of the fix. A local vision model (`llava`) is used when available.
- **Geo intelligence**: heatmap, ward clusters, department markers, and drill-down by ward.
- **AI hotspot detection**: compares the last 24 hours with the previous 24 hours per ward and department, and says *why* a ward is flagged.
- **AI priority brief**: "what should I fix first?", ranked by ward.
- Analytics, team reassignment, broadcasts, a CSV report, an audit log, and a **time machine** to fast-forward the clock in demos.

### Engineering highlights
- **Works with zero setup.** Every external service is optional and fails over automatically:

  | Integration | When available | Fallback |
  |---|---|---|
  | LLM triage (AWS Strands Agents + Ollama `llama3.2`) | LLM reviews the rule engine's result; the result is validated | Deterministic, explainable rule engine |
  | Photo check (Ollama `llava`) | Vision model judges the photo | Image quality + GPS + notes heuristics |
  | Cedar (`cedarpy`) | Real Cedar engine | Python mirror of `policies.cedar` |
  | Dispatch alerts (SNS via LocalStack / AWS) | Event published | Recorded locally (2-second timeout, no UI freeze) |
  | Search (OpenSearch) | Fuzzy full-text search | In-memory search |

  The sidebar's **🔌 System status** panel shows which mode each integration is in.
- **Safety-first LLM use.** The LLM's answer is checked against known departments and ward formats. It may *raise* urgency but never lower a safety signal found by the rules.
- **82 automated tests** (pytest + Streamlit `AppTest`) covering triage, lifecycle, SLA, Cedar, hotspots, evidence, and end-to-end UI flows on every page. CI runs on GitHub Actions.

---

## 🚀 Quick start

**Requirements:** Python 3.10+

```bash
git clone https://github.com/Manshi332/civicflow.git
cd civicflow
python -m venv .venv
# Windows: .venv\Scripts\activate    macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
streamlit run app.py
```

Open **http://localhost:8501**. It runs fully offline in fallback mode, with no AWS account, LLM or database needed.

### Optional: turn on the local AI models
Install [Ollama](https://ollama.com), then:
```bash
ollama pull llama3.2     # complaint triage
ollama pull llava        # resolution-photo check
```
Restart the app. The **System status** panel will show *"online (llama3.2)"*.

### Optional: the full stack in containers
Runs the app with Ollama, LocalStack (SNS) and OpenSearch, using Docker or [Finch](https://github.com/runfinch/finch):
```bash
docker compose up -d
docker compose exec ollama ollama pull llama3.2
docker compose exec ollama ollama pull llava
docker compose exec localstack awslocal sns create-topic --name civictech-dispatch-events
```

---

## 🎬 2-minute demo tour

1. **Citizen → Report an Issue.** Open *Try a sample complaint*, pick **High voltage cable snapped**, click **Use**, then **Submit**. It merges into the existing ticket **CF-1042**. Open *Why was it routed this way?*.
2. Type your own complaint in Hinglish, e.g. `Naali block ho gayi hai, gandi paani sadak par aa raha hai, ward 15`. A new ticket is created and routed to **Sanitation**.
3. **Switch** (top right) → **Field Technician** → **Ticket Center**. Try **Dispatch crew** on CF-1042 and Cedar **denies** it. Open *Authorization Details*.
4. **Switch → Municipal Officer** and dispatch the same ticket. It's **allowed**, and the state moves to In Progress.
5. Upload any photo with notes like *"cable replaced"* to see the **evidence checks**, then submit the resolution.
6. **Switch → Supervisor.** Look at the dashboard, **Escalations**, **Policy & Authorization → Simulator**, and **Reports → Generate Priority Brief**.
7. Sidebar **⏱️ Time machine → +2h**: watch SLAs breach and tickets auto-escalate.

---

## 🧠 How triage works

`triage_rules.py` is a weighted-keyword engine with no network calls:

| Step | Logic |
|---|---|
| Department | Weighted keywords per department in English and Hinglish (e.g. *kachra*, *paani*, *bijli*, *gaddha*); a category picked by the citizen always wins |
| Ward | "ward 14" in the text → Ward 14; otherwise a known locality (Market → Ward 9, Sector 4 → Ward 4, Dayalpur → Ward 12) |
| Urgency | Hazard words (*live wire, snapped, gas leak, burst, pothole…*), **+1 near a school, hospital or children** |
| Title | A cleaned first sentence of the complaint |

If Ollama is running, `grievance_agent.py` also asks the LLM through **AWS Strands Agents**, then validates and merges its answer. Every ticket keeps the list of reasons behind its routing.

Language support (`ai_insights.py`) detects Hindi script and Hinglish vocabulary, and produces a **word-by-word English gloss** for officers. That's a transparent dictionary lookup, not full machine translation.

---

## 🗂️ Project structure

```
civicflow/
├── app.py                 # entry point: sidebar, role switch, SLA auto-escalation, routing
├── core.py                # session state, seed data, actions (ingest, dispatch, resolve, dispute)
├── triage_rules.py        # explainable rule-based triage (department, ward, urgency, title)
├── grievance_agent.py     # optional LLM agent (Strands + Ollama) + validation
├── prompts.py             # LLM system prompt
├── departments.py         # departments, crews, colours, known localities
├── lifecycle.py           # ticket state machine + role checks
├── sla_escalation.py      # SLA targets, auto-escalation, escalation reasoning
├── cedar_eval.py          # Cedar authorization + Python mirror
├── policies.cedar         # dispatch policies
├── evidence.py            # resolution-photo verification
├── hotspots.py            # 24h-vs-24h hotspot detection
├── ai_insights.py         # language detection, gloss, case summary, priority brief
├── geo_intel.py           # pydeck heatmap / clusters / ward drill-down
├── dispatch_notifier.py   # SNS alerts (LocalStack or AWS)
├── opensearch_search.py   # optional full-text search
├── views.py · staff_ui.py · layout.py · theme.py   # UI
├── tests/                 # 82 pytest tests (logic + Streamlit AppTest UI flows)
├── Dockerfile · docker-compose.yml
└── .github/workflows/tests.yml
```

---

## ⚙️ Configuration (environment variables)

| Variable | Default | Purpose |
|---|---|---|
| `CIVIC_USE_LLM` | `1` | Set `0` to skip the LLM and use rules only |
| `OLLAMA_HOST` | `http://localhost:11434` | Ollama server |
| `OLLAMA_MODEL_ID` | `llama3.2` | Triage model |
| `CIVIC_USE_VISION` / `CIVIC_VISION_MODEL` | `1` / `llava` | Photo-check model |
| `CIVICFLOW_USE_LOCALSTACK` | `1` | `1` = LocalStack, `0` = real AWS SNS (uses your IAM role) |
| `LOCALSTACK_ENDPOINT` | `http://localhost:4566` | LocalStack URL |
| `CIVICFLOW_SNS_TOPIC_ARN` | LocalStack demo topic | SNS topic for dispatch alerts |
| `AWS_REGION` | `us-east-1` | AWS region |
| `CIVIC_USE_OPENSEARCH` / `OPENSEARCH_HOST` | `1` / `http://localhost:9200` | Search backend |

Never commit real AWS keys. In "Ship It" mode the app uses the credentials already present in the environment.

---

## ✅ Tests

```bash
pip install -r requirements-dev.txt
pytest
```
The tests run offline (external services are disabled in `tests/conftest.py`) and take about 15 seconds.

---

