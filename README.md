# Hi, I'm Naiara 👋

**Senior Engineering Manager at [unico IDtech](https://unico.io)**, where I lead engineering for
**IDlive**: real-time liveness detection that checks a real person is in front of the camera
during an identity verification. My work sits where digital identity, anti-fraud and
engineering leadership meet.

I spent most of my career writing backend code, mostly in **Go**, and I still do. This profile
is where I keep that side sharp: these days that means **Python, Go and AI agents built on
LLMs**, with evals to show whether they actually work.

📍 Goiânia, Brazil · remote · she/her

---

### 🔭 What I work on

- **Leading engineering for identity verification.** I lead the teams behind liveness
  detection at unico. I take part in technical and architecture decisions, with a focus on
  reliability and scale, and I balance engineering quality against delivery speed.
- **Growing engineers.** I build teams that own their work end to end and keep each other
  accountable. I've mentored engineers on every team I've been on, and I also taught
  programming (Java, OOP, data structures) at Pronatec.
- **Building AI agents, hands on.** I'm interested in agents that do real engineering work,
  and in measuring them honestly instead of judging them by eye.

### 🛠️ Featured project

**[prd-to-tickets](https://github.com/Nnayara7/prd-to-tickets)**: an agent that reads a
product requirements document and writes the backlog: epics, right-sized stories with testable
acceptance criteria, and the open questions the PRD forgot to answer. Every ticket cites the
PRD lines it came from.

- A hand-written agent loop on the **Claude API**, with strict tool schemas. The ticket rules
  live in code, so they can be unit-tested.
- An **eval suite** with deterministic checks (coverage, recall of planted ambiguities, scope
  leaks), an LLM judge, repeated runs to measure variance, and cost per run.
- I iterated on the prompt from v1 to v3 and found that the **judge's rubric was ambiguous**:
  one version looked better only because the rubric was vague. With a shared definition and the
  old backlogs re-graded, prioritisation went from 3.56 to 4.00 out of 5. The README tells the
  whole story.

`Python` · `Claude API` · `pytest` · `GitHub Actions`

### 🧰 Tech I've shipped with

| | |
|---|---|
| **Languages** | Go · Python · PHP (Laravel, Zend) · Ruby on Rails · Java · SQL |
| **Cloud** | GCP (Pub/Sub, Datastore, BigQuery) · AWS (Lambda, SQS, DynamoDB, API Gateway) |
| **Data** | PostgreSQL · MySQL · Redis · DynamoDB · SQL Server |
| **Platform** | Docker · Kubernetes · GitLab CI · Jenkins · GitHub Actions |
| **AI** | Claude API · tool use / agent loops · LLM-as-judge evals · prompt caching |

### 🧭 Path

| When | Where | Role |
|---|---|---|
| 2024 – now | unico IDtech | Senior Software Engineering Manager: digital identity and liveness |
| 2023 – 2024 | unico IDtech | Tech Lead Manager: liveness team |
| 2022 – 2024 | unico IDtech | Senior Software Engineer (GCP) |
| 2021 – 2022 | Facily | Senior Developer: high-availability Go microservices on AWS + GCP, heavy concurrency |
| 2021 | B2W Digital | Backend Developer: e-commerce in Go on AWS / Kubernetes |
| 2020 – 2022 | Benefício Fácil | Senior Developer: Go microservices, crawlers, data pipelines on GCP |
| 2015 – 2021 | AGRODEFESA | Systems Analyst: a statewide system in PHP / PostgreSQL, integrated with other government agencies |
| 2014 – 2021 | Freelance | Monoliths, microservices and REST APIs in Go, PHP and Rails |

### 🌱 Up next

- A webhook delivery service in **Go**: retries with backoff, per-endpoint ordering, replay
- An **MCP server** that exposes prd-to-tickets to any MCP client

### 📫 Find me

[![LinkedIn](https://img.shields.io/badge/LinkedIn-naiarapedrozo-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/naiarapedrozo/)
