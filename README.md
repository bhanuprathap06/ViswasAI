# GovIntel — AI-Powered Public Grievance Intelligence Platform

> Enterprise SaaS platform for government organizations to manage, analyze,
> and act on citizen complaints at national scale.

[![CI/CD](https://github.com/your-org/govintel/workflows/GovIntel%20CI%2FCD/badge.svg)](https://github.com/your-org/govintel/actions)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Docker](https://img.shields.io/badge/docker-ready-blue)](docker-compose.yml)

---

## Table of Contents

1. [System Overview](#1-system-overview)
2. [Architecture](#2-architecture)
3. [Tech Stack](#3-tech-stack)
4. [Core Features](#4-core-features)
5. [AI / NLP Engine](#5-ai--nlp-engine)
6. [Multi-Tenancy Design](#6-multi-tenancy-design)
7. [Database Schema](#7-database-schema)
8. [API Reference](#8-api-reference)
9. [Quick Start](#9-quick-start)
10. [Environment Variables](#10-environment-variables)
11. [Project Structure](#11-project-structure)
12. [Production Deployment](#12-production-deployment)
13. [Monitoring & Observability](#13-monitoring--observability)

---

## 1. System Overview

GovIntel transforms how governments handle citizen grievances — moving from
fragmented spreadsheets and siloed departments to a unified intelligence platform
that automatically classifies, routes, prioritizes, and tracks every complaint
from submission to resolution.

**Who uses it?**

| Role               | What they do                                             |
|--------------------|----------------------------------------------------------|
| **Super Admin**    | Manage tenants, departments, users, system config        |
| **Govt Officer**   | View assigned complaints, update status, resolve tickets |
| **Analyst**        | Monitor trends, fraud alerts, SLA reports, heatmaps      |
| **Citizen**        | Submit complaints, track status via ticket number        |

---

## 2. Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           CITIZEN / OFFICER BROWSER                         │
│                    Next.js 14 (App Router) · TailwindCSS                    │
│                    Recharts · Framer Motion · ShadCN UI                     │
└───────────────────────────────┬─────────────────────────────────────────────┘
                                │ HTTPS / WSS
                                ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                           NGINX REVERSE PROXY                               │
│              Rate limiting · SSL termination · WebSocket upgrade             │
└──────┬─────────────────────────────┬────────────────────────────────────────┘
       │ /api/v1/*                   │ / (frontend)
       ▼                             ▼
┌──────────────────┐       ┌─────────────────────┐
│  COMPLAINT       │       │   NEXT.JS SERVER     │
│  SERVICE         │       │   (SSR / API Routes) │
│  FastAPI 0.111   │       └─────────────────────┘
│  Async SQLAlchemy│
│  Multi-tenant    │──────► POSTGRESQL (PostGIS)
│  WebSocket push  │          Tenants, Users,
│                  │──────► REDIS (Cache + Queues)
│                  │
│                  │──────► AI SERVICE (async HTTP)
└──────────────────┘
       │
       ▼
┌──────────────────┐       ┌─────────────────────┐
│  AI / NLP        │       │  NOTIFICATION        │
│  SERVICE         │       │  SERVICE             │
│  FastAPI 0.111   │       │  Email / SMS / Push  │
│                  │       └─────────────────────┘
│  Complaint       │
│  Classification  │──────► FAISS Vector Store
│  Sentiment       │          Duplicate detection
│  Fraud Detection │
│  Priority Score  │
│  Auto-Routing    │
└──────────────────┘
```

### Request Lifecycle (complaint ingestion)

```
Citizen submits → Nginx → Complaint Service → Persist to PostgreSQL
                                             → Publish to Redis queue
                                             → HTTP call to AI Service
                                                    │
                                                    ├── NLP Classifier → category
                                                    ├── Sentiment → urgency
                                                    ├── FAISS search → duplicates
                                                    ├── Priority scorer
                                                    ├── Auto-router → department
                                                    └── Fraud detector
                                             ← AI results written back
                                             → WebSocket push → all dashboards
                                             → Notification Service → officer email
```

---

## 3. Tech Stack

### Frontend
| Layer          | Technology                         |
|----------------|------------------------------------|
| Framework      | Next.js 14 (App Router, RSC)       |
| Styling        | TailwindCSS 3 + ShadCN UI          |
| Animation      | Framer Motion 11                   |
| Charts         | Recharts 2                         |
| State          | Zustand 4                          |
| Forms          | React Hook Form + Zod              |
| Data fetching  | SWR + Axios                        |
| Real-time      | Socket.IO Client (WebSockets)      |
| Maps           | Mapbox GL / react-map-gl           |
| Tables         | TanStack Table v8                  |
| Themes         | next-themes (dark / light)         |

### Backend
| Layer          | Technology                         |
|----------------|------------------------------------|
| API Framework  | FastAPI 0.111 (async)              |
| ORM            | SQLAlchemy 2.0 (asyncpg)           |
| Migrations     | Alembic                            |
| Auth           | JWT (python-jose) + bcrypt         |
| Caching        | Redis (asyncio)                    |
| File Storage   | S3-compatible (MinIO / AWS S3)     |
| Logging        | Structlog (JSON)                   |

### AI / ML
| Capability         | Technology                         |
|--------------------|------------------------------------|
| Classification     | Transformers (BART zero-shot)      |
| Sentiment          | VADER + transformer backup         |
| Duplicate detect   | Sentence-Transformers + FAISS      |
| Keyword extraction | TF-IDF heuristic                   |
| Auto-summarization | Extractive (regex / spaCy)         |
| Fraud detection    | Statistical + rule-based engine    |

### Infrastructure
| Component      | Technology                         |
|----------------|------------------------------------|
| Container      | Docker + Docker Compose            |
| Proxy          | Nginx 1.25                         |
| Database       | PostgreSQL 16 + PostGIS            |
| CI/CD          | GitHub Actions                     |
| Cloud          | AWS (ECS Fargate / EKS ready)      |
| CDN            | CloudFront                         |

---

## 4. Core Features

### Complaint Ingestion
- Multi-channel: web form, REST API, mobile (PWA-ready)
- Image upload (up to 5 per complaint, S3-backed)
- Geo-tagging with district/state normalization
- Anonymous or authenticated submissions
- Ticket number generation (GRV-YYYY-NNNNN format)

### AI-Powered Analysis (async, < 2s)
- **Category**: 11 categories (roads, electricity, water, etc.)
- **Sentiment**: VADER compound score −1 → +1
- **Urgency**: 0–100 composite score
- **Priority**: critical / high / medium / low
- **Duplicate detection**: FAISS cosine similarity > 0.88
- **Auto-routing**: rule-based → ML-backed department assignment
- **Summarization**: extractive 2-sentence summary

### Intelligent Routing
- Category → Department mapping (configurable per tenant)
- Round-robin or workload-balanced officer assignment
- Escalation workflows with configurable rules
- SLA deadline auto-computation (per priority, per tenant config)

### Real-time Dashboard
- 7 KPI cards with period-over-period delta
- Trend chart (7d / 30d / 90d / 1y)
- Category breakdown donut chart
- Geo heatmap of complaint density
- Department performance table
- SLA compliance radial chart
- Live WebSocket updates (< 1s latency)

### Fraud & Anomaly Detection
- **Location clusters**: ≥15 complaints within 1km in 2h
- **Abnormal spikes**: > 3× hourly rolling average
- **Coordinated campaigns**: ≥10 submissions from same email domain / hour
- **Duplicate campaigns**: near-identical text in batch

### Multi-Tenancy
- Row-level isolation via `tenant_id` on every table
- Tenant-aware JWT (tenant_id embedded in claims)
- Per-tenant SLA configuration
- Per-tenant feature flags

---

## 5. AI / NLP Engine

### Classification Pipeline
```python
text = f"{title}. {description}"
# 1. Zero-shot with BART-large-MNLI
category, confidence = classifier.predict(text)
# candidate_labels = list of category descriptions
# Falls back to keyword heuristic if transformers unavailable

# 2. Sentiment
sentiment_score = vader.polarity_scores(text)["compound"]

# 3. Urgency
urgency_score = compute_urgency(text)   # 0–100

# 4. Priority
priority_score = urgency + max(0, -sentiment * 10)
priority = "critical" if score >= 80 else ...

# 5. Duplicate detection
embedding = sentence_transformer.encode(text)  # 384-dim
duplicates = faiss_index.search(embedding, k=5)
is_dup = any(score >= 0.88 for score in similarities)

# 6. Routing
dept_id = CATEGORY_DEPT_MAP[category]

# 7. Fraud
flags = fraud_detector.detect(new_complaint, recent_100)
```

### Vector Database
- FAISS `IndexFlatIP` (inner product on normalized vectors = cosine)
- 384-dimensional sentence embeddings (all-MiniLM-L6-v2)
- Persisted to disk every 100 inserts
- Easily swappable with Pinecone for production scale

---

## 6. Multi-Tenancy Design

```
tenants table
    └── departments (tenant_id FK)
    └── users       (tenant_id FK)
    └── complaints  (tenant_id FK)
         └── complaint_events

Every API endpoint:
  1. Extracts tenant_id from JWT claim
  2. Applies WHERE tenant_id = $tenant_id to all queries
  3. No cross-tenant data leakage possible at query level
```

**JWT payload example:**
```json
{
  "sub": "user-uuid",
  "tenant_id": "tenant-uuid",
  "role": "government_officer",
  "department_id": "dept-uuid",
  "exp": 1735689600
}
```

---

## 7. Database Schema

Key tables:

```
tenants          – Organisation/government body
departments      – Departments within a tenant
users            – Officers, analysts, admins (scoped to tenant)
complaints       – Core complaint records with AI analysis columns
complaint_events – Immutable audit timeline per complaint
refresh_tokens   – JWT refresh token store
analytics_snapshots – Pre-aggregated daily metrics
```

See [`docs/schema/govintel_schema.sql`](docs/schema/govintel_schema.sql) for
the complete DDL including indexes, triggers, and views.

**Performance highlights:**
- Composite index on `(tenant_id, status)` for fast filtered lists
- PostGIS spatial index for heatmap geo queries
- GIN full-text search index on `title || description`
- SLA breach trigger fires automatically on UPDATE
- `v_complaint_summary` view for dashboard aggregations

---

## 8. API Reference

Interactive Swagger docs: `http://localhost:8000/docs`
ReDoc: `http://localhost:8000/redoc`

### Key Endpoints

#### Auth
| Method | Path                    | Description            |
|--------|-------------------------|------------------------|
| POST   | `/api/v1/auth/login`    | Login → tokens         |
| POST   | `/api/v1/auth/register` | Register new user      |
| POST   | `/api/v1/auth/refresh`  | Refresh access token   |
| GET    | `/api/v1/auth/me`       | Current user profile   |

#### Complaints
| Method | Path                              | Description                |
|--------|-----------------------------------|----------------------------|
| GET    | `/api/v1/complaints`              | List (filtered, paginated) |
| POST   | `/api/v1/complaints`              | Create complaint           |
| GET    | `/api/v1/complaints/{id}`         | Get single complaint       |
| PATCH  | `/api/v1/complaints/{id}`         | Update complaint           |
| POST   | `/api/v1/complaints/{id}/assign`  | Assign to officer          |
| POST   | `/api/v1/complaints/{id}/escalate`| Escalate                   |
| POST   | `/api/v1/complaints/{id}/resolve` | Resolve                    |
| POST   | `/api/v1/complaints/{id}/upvote`  | Citizen upvote             |

#### Public (no auth required)
| Method | Path                                      | Description            |
|--------|-------------------------------------------|------------------------|
| POST   | `/api/v1/public/complaints`               | Submit complaint       |
| GET    | `/api/v1/public/complaints/track/{ticket}`| Track by ticket number |

#### Analytics
| Method | Path                            | Description               |
|--------|---------------------------------|---------------------------|
| GET    | `/api/v1/analytics/metrics`     | Dashboard KPIs            |
| GET    | `/api/v1/analytics/trends`      | Time series trend data    |
| GET    | `/api/v1/analytics/categories`  | Category breakdown        |
| GET    | `/api/v1/analytics/heatmap`     | Geo heatmap data          |
| GET    | `/api/v1/analytics/departments` | Department performance    |
| GET    | `/api/v1/analytics/fraud`       | Active fraud alerts       |

#### AI Service
| Method | Path                         | Description               |
|--------|------------------------------|---------------------------|
| POST   | `/api/v1/analyze/complaint`  | Analyse single complaint  |
| POST   | `/api/v1/fraud/detect`       | Run fraud detection       |

---

## 9. Quick Start

### Prerequisites
- Docker 24+ & Docker Compose v2
- Node 20+ (for frontend local dev)
- Python 3.12+ (for backend local dev)

### 1. Clone & configure
```bash
git clone https://github.com/your-org/govintel.git
cd govintel
cp frontend/.env.example frontend/.env.local
# Edit NEXT_PUBLIC_MAPBOX_TOKEN if you want map tiles
```

### 2. Start with Docker Compose
```bash
docker compose up --build
```

This starts:
- **Frontend**: http://localhost:3000
- **API / Swagger**: http://localhost:8000/docs
- **AI Service**: http://localhost:8001/docs
- **Postgres**: localhost:5432
- **Redis**: localhost:6379
- **MinIO Console**: http://localhost:9001 (admin/govadmin123)

### 3. Login with demo credentials
| Role             | Email                         | Password    | Org ID    |
|------------------|-------------------------------|-------------|-----------|
| Super Admin      | admin@demo.govintel.gov       | Demo@1234   | demo-gov  |
| Govt Officer     | officer@demo.govintel.gov     | Demo@1234   | demo-gov  |
| Analyst          | analyst@demo.govintel.gov     | Demo@1234   | demo-gov  |

### 4. Submit a test complaint (citizen portal)
Open http://localhost:3000/submit — no login required.

### 5. Frontend development (local, hot-reload)
```bash
cd frontend
npm install
npm run dev
# → http://localhost:3000
```

### 6. Backend development (local)
```bash
cd backend/services/complaint_service
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

---

## 10. Environment Variables

### Frontend (`frontend/.env.local`)
```env
NEXT_PUBLIC_API_GATEWAY_URL=http://localhost:8000
NEXT_PUBLIC_WS_URL=ws://localhost:8000
NEXT_PUBLIC_MAPBOX_TOKEN=<your_mapbox_token>
NEXTAUTH_SECRET=<32-char random string>
NEXTAUTH_URL=http://localhost:3000
```

### Complaint Service (`.env`)
```env
DATABASE_URL=postgresql+asyncpg://govuser:govpass@localhost:5432/govintel
REDIS_URL=redis://localhost:6379/0
JWT_SECRET_KEY=<openssl rand -hex 32>
AI_SERVICE_URL=http://localhost:8001
S3_BUCKET=govintel-attachments
S3_ACCESS_KEY=<aws-access-key>
S3_SECRET_KEY=<aws-secret-key>
CORS_ORIGINS=["https://app.govintel.gov"]
ENVIRONMENT=production
```

---

## 11. Project Structure

```
govintel/
├── frontend/                        # Next.js 14 App Router
│   ├── app/
│   │   ├── (auth)/                  # login, register (unprotected)
│   │   ├── (dashboard)/             # all officer/admin pages
│   │   │   ├── page.tsx             # Dashboard home
│   │   │   ├── complaints/          # List + detail + new
│   │   │   ├── analytics/           # Advanced analytics
│   │   │   ├── heatmap/             # Geo heatmap
│   │   │   ├── departments/         # Department management
│   │   │   ├── users/               # User management
│   │   │   └── fraud/               # Fraud alerts
│   │   └── (public)/submit          # Citizen complaint form
│   ├── components/
│   │   ├── dashboard/               # KPI, charts, sidebar, topbar
│   │   ├── complaints/              # Complaint table, detail, form
│   │   ├── analytics/               # Advanced chart components
│   │   ├── shared/                  # Theme, WS provider, etc.
│   │   └── ui/                      # Base shadcn components
│   ├── lib/                         # API client, utils, constants
│   ├── store/                       # Zustand stores
│   └── types/                       # TypeScript domain types
│
├── backend/
│   └── services/
│       ├── complaint_service/       # Core FastAPI service (port 8000)
│       │   ├── api/routes/          # complaints, auth, departments, users
│       │   ├── api/schemas/         # Pydantic v2 schemas
│       │   ├── core/                # config, db, security, logging
│       │   ├── db/models.py         # SQLAlchemy ORM
│       │   └── services/            # ticket gen, SLA, AI client, storage
│       ├── ai_service/              # NLP microservice (port 8001)
│       │   ├── api/routes/          # analysis, fraud, health
│       │   └── core/
│       │       ├── nlp/             # classifier, sentiment
│       │       ├── similarity/      # duplicate_detector (FAISS)
│       │       └── fraud/           # fraud_detector
│       └── notification_service/    # Email/SMS (port 8002)
│
├── infrastructure/
│   ├── docker/                      # Per-service Dockerfiles
│   ├── nginx/nginx.conf             # Reverse proxy config
│   └── github/workflows/ci.yml     # GitHub Actions CI/CD
│
├── docs/
│   ├── schema/govintel_schema.sql   # Full PostgreSQL DDL
│   └── sample_data/seed_data.json  # Demo dataset
│
├── docker-compose.yml               # Full local stack
└── README.md                        # This file
```

---

## 12. Production Deployment

### AWS ECS Fargate (recommended)

```
Route 53 → CloudFront → ALB → ECS Services
                               ├── frontend-task    (2 vCPU, 4GB)
                               ├── complaint-task   (4 vCPU, 8GB, 4 workers)
                               ├── ai-task          (8 vCPU, 16GB, PyTorch)
                               └── notification-task(1 vCPU, 2GB)
```

Supporting infrastructure:
- **RDS PostgreSQL** with PostGIS extension, Multi-AZ
- **ElastiCache Redis** cluster mode
- **S3** for attachments + CloudFront for image CDN
- **ECR** for container images
- **Secrets Manager** for credentials
- **CloudWatch** for logs and alarms

### Scaling notes
- Complaint Service: stateless, scale horizontally via ALB
- AI Service: GPU instances (g4dn.xlarge) for transformers in prod
- PostgreSQL: read replicas for analytics queries
- Redis: cluster mode for session and queue scaling

---

## 13. Monitoring & Observability

| Signal   | Tool                   | Key Metrics                          |
|----------|------------------------|--------------------------------------|
| Logs     | CloudWatch / ELK       | Error rate, slow queries, auth fails |
| Metrics  | Prometheus + Grafana   | RPS, p95 latency, DB pool usage      |
| Tracing  | OpenTelemetry + Jaeger | Cross-service request traces         |
| Alerts   | PagerDuty              | SLA breach rate, error spike, fraud  |
| Uptime   | Better Uptime          | External health check every 30s      |

Health endpoints:
- `GET /health` — liveness check
- `GET /health/ready` — readiness (DB + Redis reachable)
- `GET /metrics` — Prometheus scrape endpoint

---

## License

MIT © GovIntel contributors

---

> Built for the engineers who believe government services can be as good as
> the best consumer software — one resolved complaint at a time.
