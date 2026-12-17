# REITUMETSE SETHABELA (ALLEN REILEY)
**Backend & Systems Engineer · Distributed APIs, Data Integrity & DevOps**

📍 Brakpan, Gauteng, South Africa (Hybrid / Remote Ready)  
📞 +27 79 537 9835  
✉️ [rsethabela@auraworks.co.za](mailto:rsethabela@auraworks.co.za) | [allenreiley7@gmail.com](mailto:allenreiley7@gmail.com)  
🌐 [reitumetse.dev](https://reitumetse.dev)  
🐙 [github.com/Allen-Reiley](https://github.com/Allen-Reiley)  

---

## PROFESSIONAL SUMMARY

Commercial, systems-focused Backend Engineer specializing in high-throughput APIs, transactional data integrity, and automated operational pipelines. Expert in **Python (AsyncIO), FastAPI, and PostgreSQL**, with deep production experience architecting normalized relational databases, safe multi-phase migrations on live tables, Redis caching and queue systems, and containerized Docker microservices.

Works **AI-first**: directing autonomous coding agents to implement high-throughput backend services while taking personal architectural ownership over specs, static type verification (Mypy), deterministic test suites (pytest), and production safeguards. Grounded by frontline commercial experience in high-ticket physical asset transactions (EBK Auto Dealers, US acquisitions at Fusion Growth Partners), technical foundation in Electrical Engineering (N3/N4), and entrepreneurial leadership (Founder of AuraWorks). Driven by a defensive engineering philosophy: treating software as a transactional instrument where data accuracy, row-level locking, and zero-loss operations are non-negotiable.

---

## CORE TECHNICAL COMPETENCIES

* **Backend Services & Distributed APIs**: Python 3.12 (Async/Await), FastAPI, Pydantic v2, SQLAlchemy 2.0 (Async ORM), RESTful API Design, Idempotent Endpoints, Webhook Engines.
* **Databases & Data Integrity**: PostgreSQL (Normalized Schema Architecture, Indexing Strategies, Row-Level Locking, ACID Compliance), Safe Multi-Phase Migrations, Zero-Loss Backfills.
* **Caching, Queues & State**: Redis (In-Memory Caching, Rate Limiting, Pub/Sub, Background Worker Queues), Distributed Session Management, Fault-Tolerant Retries.
* **DevOps, Linux & Cloud**: Linux Systems Administration, Docker, Docker Compose, CI/CD (GitHub Actions), Railway Cloud, Cloudflare WAF, Sentry Distributed Tracing, Automated Backups.
* **AI-First Quality & Guardrails**: Spec-First & Test-First (pytest, TDD), Static Type Checking (Mypy Strict), Automated CI/CD Gates, Codified Agent Rules, Regression Prevention.
* **Data Pipelines & Security**: JWT/OAuth2 Authentication, RBAC, Data Ingestion & Scraping Pipelines, Logic-Gate Workflows, Standard Operating Procedures (SOPs).

---

## BACKEND ARCHITECTURE & PRODUCTION GUARDRAILS

Rather than treating AI as an autocomplete toy, I operate a codified **5-Phase AI Backend Pipeline** built on human architectural control:

1. **Data Contracts & Boundaries First**: Normalized PostgreSQL tables, foreign key constraints, transaction boundaries, and Pydantic v2 data models are locked before writing service code.
2. **Agent-Directed Scaffolding**: Autonomous coding agents generate typed endpoints, ORM layers, and data validation against explicit boundary constraints.
3. **Deterministic Debugging & Profiling**: Query latency and edge anomalies are isolated using deterministic pytest reproduction scripts and execution plan analysis (`EXPLAIN ANALYZE`).
4. **Automated Verification & CI Gates**: Every pull request must pass strict Mypy type-checking, pytest suites with high branch coverage, and migration idempotency checks.
5. **Systemic Error Immunity**: Production anomalies are converted into permanent lint rules, pre-commit hooks, or codified agent instructions—guaranteeing no agent repeats a failure.

---

## PROFESSIONAL EXPERIENCE

### Lead Backend Systems Engineer (Contract) | Nubifurn South Africa
*Johannesburg, South Africa | 2026 – Present*

* **Decoupled Backend Architecture**: Engineered dedicated operational API services ([nubifurn.vercel.app](https://nubifurn.vercel.app/)) separated from the public digital storefront ([nubifurn.co.za](https://nubifurn.co.za/)), isolating transactional admin workloads from edge-cached client browsing.
* **PostgreSQL Schema & Complex SKU Modeling**: Designed normalized relational schemas handling over **430 dynamic SKU variations** per product model across dimension tiers, fabric grades, and wood finishes without database lock contention.
* **High-Speed FastAPI Microservices**: Built asynchronous Python/FastAPI REST services on Railway delivering sub-25ms query response times for inventory state changes, price calculations, and quotation workflows.
* **Safe Migrations & Zero Data Loss**: Executed multi-phase schema migrations on production data using batched non-blocking transactions, preserving customer quote histories without table locks or data loss.
* **Automated Event Workflows**: Built asynchronous webhook handlers and automated status triggers transitioning quotes to active workshop orders without manual intervention.

### Founder & Systems Architect | AuraWorks (Pty) Ltd
*Johannesburg, South Africa | Dec 2025 – Present*

* Founded a bespoke software systems studio engineering custom digital platforms, internal tools, and automated pipelines.
* Architected containerized **FastAPI** and **PostgreSQL** backend microservices on Railway Cloud with **Docker**, maintaining sub-30ms p95 API response times.
* Engineered asynchronous lead-scraping and data-enrichment pipelines with intelligent rate-limiting and automated retry logic feeding sales workflows.
* Configured comprehensive production monitoring with Sentry error telemetry, automated health-check endpoints, and daily automated database backup snapshots (99.9% uptime).
* Established strict CI/CD delivery pipelines with automated testing gates, preventing unverified code from hitting staging or production.

### Acquisitions Associate (Contract / Remote) | Fusion Growth Partners
*Stuart, FL, USA (Remote) | Jul 2026 – Present*

* Executed high-volume cold telephone outreach and email prospecting to qualify high-value business accounts during US business hours.
* Maintained rigorous CRM pipeline hygiene, deal-stage progressions, and scheduled decision-maker discovery appointments.

### Sales Executive | EBK Auto Dealers
*Johannesburg, Gauteng | May 2026 – Jul 2026*

* Managed consultative sales consultations, vehicle financing evaluations, and objection handling for high-value physical vehicle assets.
* **Engineering Impact**: Direct exposure to high-value capital transactions shaped my core backend philosophy: strict transaction idempotency, immutable audit trails, and deterministic rollback mechanisms to ensure system resilience when funds move.

### Sales Consultant & Retail Marketing | Smollan & Adcreative AI
*Gauteng, South Africa | Jan 2020 – Dec 2025*

* Engaged retail buyers, managed floor inventory inquiries, coordinated stock with logistics teams, and closed direct retail sales.

---

## FEATURED PRODUCTION SYSTEMS

### 1. Nubifurn Operations Engine & Transaction Service (2026)
* **Stack**: FastAPI · Python Async · PostgreSQL · SQLAlchemy · Docker · Railway
* **Role**: Lead Systems Architect & Developer
* **Overview**: Operational single source of truth for bespoke furniture manufacturing. Controls multi-tier SKU pricing matrices, inventory states, and quotation pipelines with sub-25ms query latency and zero-lock migrations. [nubifurn.vercel.app](https://nubifurn.vercel.app/)

### 2. AuraWorks Autonomous Data Pipeline & Backend Engine (2026)
* **Stack**: FastAPI · PostgreSQL · Redis · Docker · Railway · Sentry
* **Role**: Systems Architect & Backend Developer
* **Overview**: Distributed backend engine handling background data scraping, automated enrichment, deduplication, and lead qualification with structured Sentry telemetry and sub-30ms p95 latency.

### 3. Personal Platform API Edge & Systems Telemetry (`reitumetse.dev`)
* **Stack**: Next.js Server Actions · TypeScript · Edge Runtime · Cloudflare
* **Role**: Designer & Systems Architect
* **Overview**: Serverless backend edge handling telemetry logging, dynamic asset delivery, and production documentation of the codified 5-Phase AI Engineering Pipeline. [reitumetse.dev](https://reitumetse.dev/)

---

## EDUCATION, CREDENTIALS & AUTHORSHIP

* **Electrical Engineering Studies (N3 & N4 Certificates)** — Ekurhuleni Computer Campus (2025)  
  *Focus*: Analytical systems, circuit analysis, and quantitative technical problem-solving.
* **Credentials, Licences & Languages**: Code 14 Driver's License · Basics of Digital Marketing Certificate · English (Fluent / Native Professional), Sesotho, Afrikaans, isiZulu.
* **Author, *"The Ecommerce Startup That Sells: Proven Strategies for Online Sales Success"* (2023)**:  
  75-page systems operating manual written at 19. Codified governance of **Policy → Process → System → SOP** with logic gates (*"If Action A ≠ Output 1, execute Action B"*). Available free at [reitumetse.dev/book](https://reitumetse.dev/book).

---

## BACKEND RELIABILITY & PRODUCTION OWNERSHIP

* **Deep Commitment to Data Correctness & Resilient Architecture**: Experienced in managing live production databases, preventing deadlocks, and eliminating single points of failure. Combines rigorous automated testing (pytest) with AI-assisted development to ship bulletproof backend services with rapid turnaround. Available for on-site (Gauteng), hybrid, or remote backend engineering roles.
