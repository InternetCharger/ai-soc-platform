# AI SOC Platform

**A lightweight, self-built Security Operations Center prototype** — ingests security log events, runs rule-based threat detection, and surfaces alerts on a live dashboard.

Built as a hands-on project to apply cybersecurity fundamentals (log analysis, detection logic, incident triage) alongside backend and full-stack development.

---

## Overview

Real SOC teams monitor huge volumes of security logs, flag suspicious activity, and triage alerts by severity. This project simulates that pipeline end-to-end on a small scale:

1. **Log events** (logins, file access, network transfers) are generated or ingested
2. A **detection engine** scans each event against a set of rules
3. Matches become **alerts**, scored and categorized by severity
4. A **live dashboard** displays both the raw log stream and the resulting alerts

---

## How It Works

| Stage | What Happens |
|---|---|
| **1. Ingest** | Log events (real or synthetic) are POSTed to the API |
| **2. Store** | Events are persisted to a SQLite database via SQLAlchemy |
| **3. Detect** | Each new event is checked against active detection rules |
| **4. Alert** | Rule matches are saved as scored, severity-tagged alerts |
| **5. Visualize** | The dashboard polls the API and renders logs + alerts live |

---

##  Detection Rules Implemented

- **Brute-force login detection** — flags 5+ failed logins from the same source IP within a 5-minute window
- **Large data transfer detection** — flags outbound transfers over 500MB as potential exfiltration
- **Off-hours access detection** — flags successful logins occurring outside normal business hours (before 6am / after 10pm)

*(Designed to be extended — see Roadmap below.)*

---

## Project Structure

```
ai-soc-platform/
│
├── backend/
│   ├── main.py         → FastAPI app: /logs and /alerts endpoints
│   ├── database.py     → SQLAlchemy engine/session setup
│   ├── models.py       → LogEvent and Alert ORM models
│   └── detection.py    → Rule-based detection logic
│
├── frontend/
│   └── index.html      → Live dashboard (vanilla JS, polls the API)
│
├── generate_logs.py    → Synthetic log generator for demos/testing
├── requirements.txt
└── README.md
```

---

## Tech Stack

- **Backend:** Python, FastAPI, SQLAlchemy
- **Database:** SQLite
- **Frontend:** HTML/CSS/JavaScript (no framework — kept lightweight)
- **Testing/Demo data:** Faker (synthetic log generation)

---

## Getting Started

(After Everything is set up these are the steps)
```bash
# 1. Clone the repo
git clone https://github.com/InternetCharger/ai-soc-platform.git
cd ai-soc-platform

# 2. Set up a virtual environment
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Run the backend
cd backend
uvicorn main:app --reload
```

The API is now live at `http://localhost:8000`.

Open `frontend/index.html` in your browser to view the dashboard, then in a separate terminal generate some sample traffic:

```bash
python generate_logs.py --count 200
```

Watch alerts populate on the dashboard in real time.

---

## Roadmap

- [ ] Replace rule-based detection with an ML-based anomaly model (isolation forest / autoencoder)
- [ ] Add API authentication
- [ ] Real-time updates via WebSockets instead of polling
- [ ] Docker Compose setup for one-command deployment
- [ ] Alert acknowledgment/triage workflow in the dashboard UI
- [ ] Real-world breach simulations (see below)

---

##  Planned: Real-World Breach Simulations

A future phase of this project will recreate the **attack patterns** behind
publicly documented breaches (based on published post-incident reports,
CISA advisories, and vendor disclosures — never real credentials, live
targets, or proprietary exploit code) as synthetic log sequences fed
through this platform. The goal is to answer, for each case:

- What did the attack look like in the logs, step by step?
- Which of those steps *should* have triggered a detection rule?
- What control, rule, or process gap let it slip through?
- How would this platform's detections need to evolve to catch it?

This turns the project from a generic log simulator into a study tool for
translating real incident timelines into detection logic — the kind of
"what would have caught this" analysis that GRC, blue team, and audit
roles actually do. Write-ups for each simulated case will live in a
`case-studies/` folder alongside the log sequences used to reproduce them.
