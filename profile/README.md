# LogPilot — Project Organization & Repository Distribution

> **AI-Powered Observability & Incident Intelligence Platform**
> This document defines the complete repository structure, service breakdown, and development organization.

---

## 📊 Repository Count Summary

| Category | Count | Technology |
|----------|-------|------------|
| Backend Microservices (Spring Boot / Java) | **6** | Spring Boot 3.x, Java 21 |
| AI / ML Engine | **1** | Spring Boot + Python FastAPI sidecar |
| Frontend Application | **1** | Angular 17, TypeScript |
| Infrastructure & DevOps | **1** | Terraform, Kubernetes, GitHub Actions |
| **TOTAL REPOSITORIES** | **9** | |

---

## 🏗️ Repository Distribution Strategy

### Recommended: **Monorepo with Service Folders**

The blueprint explicitly specifies *"Initialize GitHub monorepo with all 8 service folders"*. This is the recommended approach for an MVP/startup with a small team (6 people).

```
LogPilot/                              ← Single GitHub Repository (Monorepo)
│
├── logpilot-collector/                ← Spring Boot — Log Collection Agent
├── logpilot-ingest-service/           ← Spring Boot — Log Ingestion API
├── logpilot-processor-service/        ← Spring Boot — Stream Processing
├── logpilot-ai-engine/                ← Spring Boot + Python — AI/ML Services
├── logpilot-alerting-service/         ← Spring Boot — Alert Management
├── logpilot-gateway/                  ← Spring Boot — API Gateway
├── logpilot-query-service/            ← Spring Boot — Query Engine
├── logpilot-frontend/                 ← Angular — Dashboard SPA
├── logpilot-infra/                    ← Terraform, K8s Manifests, CI/CD
├── docs/                             ← Shared documentation
├── PROJECT_OVERVIEW.md                ← This file
└── LogPilot_Startup_Blueprint.md      ← Original blueprint
```

### Why Monorepo over Polyrepo?

| Factor | Monorepo ✅ | Polyrepo ❌ |
|--------|------------|------------|
| Team size (6 people) | Easier to manage | Overhead of 9 repos |
| Cross-service refactoring | Atomic commits | Coordinated PRs needed |
| Shared libraries (DTOs, utils) | Direct imports | Publish to artifact registry |
| CI/CD | Path-based triggers | Separate pipelines |
| Onboarding new devs | Clone once, see everything | Clone 9 repos, find context |

> **TIP:** Transition to polyrepo when team grows beyond 15–20 engineers or when services have very different release cadences.

---

## 📁 Complete Folder-by-Folder Breakdown

### 1. `logpilot-collector/` — Log Collection Agent
| Property | Value |
|----------|-------|
| **Technology** | Spring Boot 3.x, Java 21 |
| **Type** | Lightweight agent deployed on customer infrastructure |
| **Responsibility** | Reads logs from Docker containers, K8s pods, cloud services; ships to ingest-service |
| **Team Owner** | Backend Engineer #1 |
| **Priority** | Month 1 (Week 3–4) |

---

### 2. `logpilot-ingest-service/` — Log Ingestion API
| Property | Value |
|----------|-------|
| **Technology** | Spring Boot 3.x, Java 21, Redis Streams |
| **Type** | Backend microservice |
| **Responsibility** | REST endpoint receiving log streams; validates payload; pushes to Redis Streams buffer |
| **Key API** | `POST /api/v1/logs/ingest` |
| **Team Owner** | Backend Engineer #1 |
| **Priority** | Month 1 (Week 3–4) |

---

### 3. `logpilot-processor-service/` — Stream Processing
| Property | Value |
|----------|-------|
| **Technology** | Spring Boot 3.x, Java 21, Redis Streams Consumer, Apache Druid Client, PostgreSQL |
| **Type** | Backend microservice |
| **Responsibility** | Consumes Redis Streams; normalizes & enriches logs; writes to Druid (time-series) + PostgreSQL (metadata) |
| **Team Owner** | Backend Engineer #2 |
| **Priority** | Month 1 (Week 3–4) |

---

### 4. `logpilot-ai-engine/` — AI Intelligence Layer
| Property | Value |
|----------|-------|
| **Technology** | Spring Boot 3.x (orchestrator) + Python FastAPI (sidecar) via gRPC |
| **Type** | AI/ML microservice |
| **Responsibility** | Anomaly detection (Isolation Forest), RCA Agent (LLM reasoning), NL query translation |
| **Key APIs** | `GET /api/v1/incidents/{id}/rca`, internal gRPC to Python sidecar |
| **Team Owner** | AI/ML Engineer |
| **Priority** | Month 2 (Week 5–6) |

---

### 5. `logpilot-alerting-service/` — Alert Management
| Property | Value |
|----------|-------|
| **Technology** | Spring Boot 3.x, Java 21, Redis Pub/Sub |
| **Type** | Backend microservice |
| **Responsibility** | Alert rule CRUD, deduplication, grouping, Slack/webhook notification dispatch |
| **Key APIs** | `POST /api/v1/alerts/rules`, `WebSocket /ws/incidents/live` |
| **Team Owner** | Backend Engineer #2 |
| **Priority** | Month 2 (Week 7–8) |

---

### 6. `logpilot-gateway/` — API Gateway
| Property | Value |
|----------|-------|
| **Technology** | Spring Boot 3.x, Spring Cloud Gateway, Spring Security |
| **Type** | API Gateway |
| **Responsibility** | JWT authentication, rate limiting (100 req/min/tenant), routing to all internal services, CORS |
| **Team Owner** | Backend Engineer #1 |
| **Priority** | Month 1 (Week 1–2) |

---

### 7. `logpilot-query-service/` — Query Engine
| Property | Value |
|----------|-------|
| **Technology** | Spring Boot 3.x, Apache Druid SQL Client, LLM Integration |
| **Type** | Backend microservice |
| **Responsibility** | Execute structured & NL queries against Druid; return formatted results |
| **Key APIs** | `POST /api/v1/query/natural`, `GET /api/v1/incidents`, `GET /api/v1/services/health`, `GET /api/v1/analytics/trends` |
| **Team Owner** | Backend Engineer #2 + AI/ML Engineer |
| **Priority** | Month 2 (Week 7–8) |

---

### 8. `logpilot-frontend/` — Angular Dashboard
| Property | Value |
|----------|-------|
| **Technology** | Angular 17, TypeScript, RxJS, Angular Material / custom components |
| **Type** | Single Page Application (SPA) |
| **Responsibility** | Real-time incident feed, service health map, log explorer, AI chat interface, settings, billing |
| **Team Owner** | Frontend Engineer |
| **Priority** | Month 1 scaffold → Month 2–3 features |

---

### 9. `logpilot-infra/` — Infrastructure & DevOps
| Property | Value |
|----------|-------|
| **Technology** | Terraform, Kubernetes (EKS), Docker, GitHub Actions, Helm |
| **Type** | Infrastructure as Code |
| **Responsibility** | AWS setup, K8s manifests, CI/CD pipelines, monitoring (Prometheus/Grafana) |
| **Team Owner** | DevOps/Cloud Engineer |
| **Priority** | Month 1 (Week 1–2) — foundation for everything |

---

## 🔄 Inter-Service Communication Map

```
┌──────────────┐
│   Customer    │
│   Systems     │
└──────┬───────┘
       │ logs
       ▼
┌──────────────┐     ┌──────────────────┐     ┌─────────────┐
│  collector   │────▶│  ingest-service   │────▶│   Redis     │
│  (agent)     │     │  (REST API)       │     │   Streams   │
└──────────────┘     └──────────────────┘     └──────┬──────┘
                                                     │
                                                     ▼
                                              ┌──────────────────┐
                                              │ processor-service │
                                              │ (stream consumer) │
                                              └───────┬──┬───────┘
                                                      │  │
                                         ┌────────────┘  └────────────┐
                                         ▼                            ▼
                                  ┌─────────────┐            ┌──────────────┐
                                  │ PostgreSQL   │            │ Apache Druid │
                                  │ (metadata)   │            │ (analytics)  │
                                  └──────┬──────┘            └──────┬───────┘
                                         │                          │
                                         ▼                          ▼
┌──────────────┐     ┌──────────────┐   ┌──────────────┐   ┌──────────────┐
│  frontend    │◀───▶│   gateway    │──▶│  ai-engine   │   │query-service │
│  (Angular)   │     │  (API GW)    │──▶│  (AI/ML)     │   │  (Druid SQL) │
└──────────────┘     │              │──▶└──────────────┘   └──────────────┘
                     │              │──▶┌──────────────┐
                     └──────────────┘   │  alerting    │──▶ Slack / WebSocket
                                        │  service     │
                                        └──────────────┘
```

---

## 🗄️ Database Ownership

| Database | Type | Owned By | Purpose |
|----------|------|----------|---------|
| PostgreSQL — `organizations` | Relational | gateway | Tenants, users, roles |
| PostgreSQL — `services` | Relational | ingest-service | Registered customer services |
| PostgreSQL — `incidents` | Relational | ai-engine | Incident records, RCA reports |
| PostgreSQL — `alert_rules` | Relational | alerting-service | User-defined alert configurations |
| PostgreSQL — `subscriptions` | Relational | gateway | Billing & plan management |
| Apache Druid — `log_events` | Time-Series | processor-service (write) / query-service (read) | All raw log data for analytics |
| Redis Streams | Buffer | ingest-service (produce) / processor-service (consume) | Real-time log ingestion pipeline |
| Redis Pub/Sub | Messaging | alerting-service | Real-time alert notifications |
| Redis Cache | Cache | gateway, query-service | Query result caching, session cache |

---

## 👥 Team Assignment Matrix

| Engineer | Primary Services | Secondary |
|----------|-----------------|-----------|
| **Backend #1** | collector, ingest-service, gateway | query-service |
| **Backend #2** | processor-service, alerting-service | query-service |
| **AI/ML** | ai-engine (Spring Boot + Python) | query-service (NL translation) |
| **Frontend** | frontend (Angular) | — |
| **DevOps** | infra (Terraform, K8s, CI/CD) | All Dockerfiles |
| **Product/QA** | Documentation, testing | All services (integration tests) |

---

## 📅 Development Priority Order

| Priority | Service | Month | Dependency |
|----------|---------|-------|------------|
| 1 | `logpilot-infra` | Month 1, Week 1–2 | None — foundation for everything |
| 2 | `logpilot-gateway` | Month 1, Week 1–2 | infra |
| 3 | `logpilot-ingest-service` | Month 1, Week 3–4 | infra, Redis |
| 4 | `logpilot-collector` | Month 1, Week 3–4 | ingest-service |
| 5 | `logpilot-processor-service` | Month 1, Week 3–4 | ingest-service, Redis, Druid, Postgres |
| 6 | `logpilot-frontend` (scaffold) | Month 1, Week 3–4 | gateway |
| 7 | `logpilot-ai-engine` | Month 2, Week 5–6 | processor-service, Druid, Postgres |
| 8 | `logpilot-alerting-service` | Month 2, Week 7–8 | ai-engine, Redis |
| 9 | `logpilot-query-service` | Month 2, Week 7–8 | Druid, ai-engine (NL) |
| 10 | `logpilot-frontend` (full) | Month 2–3 | All backend services |

---

## 🛠️ Shared Configuration (Root Level)

| File | Purpose |
|------|---------|
| `docker-compose.yml` | Local development: spin up all services + Redis + Postgres + Druid |
| `docker-compose.dev.yml` | Override for hot-reload during development |
| `.github/workflows/` | CI/CD pipeline definitions (path-filtered per service) |
| `pom.xml` (parent) | Maven parent POM with shared dependency versions |
| `.env.example` | Template for required environment variables |
| `.gitignore` | Root-level ignore rules |
| `Makefile` | Convenience targets: `make build`, `make test`, `make up` |

---

## 📌 Estimated AWS Infrastructure Cost (MVP)

| AWS Service | Purpose | Monthly Cost |
|-------------|---------|-------------|
| EKS (2× t3.medium) | Run all microservices | ~$150 |
| RDS PostgreSQL (db.t3.micro) | Production database | ~$50 |
| ElastiCache Redis (cache.t3.micro) | Stream buffer, cache | ~$30 |
| S3 | Druid deep storage, log archival | ~$20 |
| ALB | Load balancer | ~$20 |
| CloudWatch | Infra monitoring | ~$15 |
| ECR | Docker image registry | ~$5 |
| Route 53 + ACM | DNS + SSL | ~$5 |
| **TOTAL** | | **~$295/month** |

---

*This document serves as the single source of truth for LogPilot's project organization. Each service folder contains its own README.md with specific implementation details.*
