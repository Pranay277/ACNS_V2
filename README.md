<div align="center">

# 🛰️ ACNS — Autonomous Campus Navigation System

**Zero-trust smart campus issue reporting, campus-aware deduplication, localized SMS alerting, gamified resolution tracking, and A\* accessible navigation.**

<!-- Dynamic GitHub & CI Badges -->
[![CI](https://github.com/Pranay277/ACNS_V2/actions/workflows/ci.yml/badge.svg)](https://github.com/Pranay277/ACNS_V2/actions/workflows/ci.yml)
[![Last Commit](https://img.shields.io/github/last-commit/Pranay277/ACNS_V2?style=flat-square&logo=github&color=0f172a)](https://github.com/Pranay277/ACNS_V2/commits/main)
[![Repo Size](https://img.shields.io/github/repo-size/Pranay277/ACNS_V2?style=flat-square&color=1e293b)](https://github.com/Pranay277/ACNS_V2)
[![GitHub Stars](https://img.shields.io/github/stars/Pranay277/ACNS_V2?style=flat-square&color=f59e0b)](https://github.com/Pranay277/ACNS_V2/stargazers)
[![Open Issues](https://img.shields.io/github/issues/Pranay277/ACNS_V2?style=flat-square&color=ef4444)](https://github.com/Pranay277/ACNS_V2/issues)

<!-- Verified Tech Stack Badges -->
![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.141.1-009688?style=flat-square&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-18.2-61DAFB?style=flat-square&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-8.2-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4-38BDF8?style=flat-square&logo=tailwindcss&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Auth_%26_Firestore-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![Leaflet](https://img.shields.io/badge/Leaflet-1.9.4-199900?style=flat-square&logo=leaflet&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose_%26_Nginx-2496ED?style=flat-square&logo=docker&logoColor=white)
![Tests](https://img.shields.io/badge/Pytest-210_Passed-22c55e?style=flat-square&logo=pytest&logoColor=white)

<br />

[Overview](#-overview) •
[Architecture](#-system-architecture) •
[Flowcharts](#-core-engineering-flowcharts) •
[Tech Stack](#-tech-stack-matrix) •
[Security](#-zero-trust-security-model) •
[API Surface](#-api-surface) •
[Quick Start](#-quick-start) •
[CI & Testing](#-ci-testing--supply-chain)

</div>

---

## 📌 Overview

**ACNS** (*Autonomous Campus Navigation System*, codebase `SCIARS / ACNS_v2`) is a production-hardened, full-stack campus operations platform uniting **geolocated civic issue tracking** with **accessibility-first A\* campus wayfinding**.

| Persona | Core Capabilities |
|---|---|
| **Students** | File geolocated complaints across 8 categories, confirm nearby issues automatically, navigate campus via accessible A\* routes, track live statuses, and compete on the gamified leaderboard. |
| **Supervisors** | Receive department-routed issues + localized SMS alerts (`en` / `te` / `hi`), transition workflow states with mandatory photo proof, and manage self-service profile preferences. |
| **Administrators** | Provision & manage supervisor lifecycles (with fresh-auth re-verification), verify/reopen resolved issues, audit resolution analytics, and monitor campus-wide SLA health. |

### Why This Architecture Stands Out

- **Vertical-Slice Backend (`features/*`)**: Every domain (`auth`, `issues`, `navigation`, `gamification`, `notifications`, `supervisors`, `profile`, `sms`) owns its HTTP router, business service, and Pydantic schemas. Cross-cutting infrastructure (`auth`, `permissions`, `ownership`, `ratelimit`, `config`) is strictly isolated in `core/`.
- **Deny-by-Default Data Plane**: `firestore.rules` blocks **100% of direct browser reads/writes**. FastAPI (via the Firebase Admin SDK) is the single authoritative gateway enforcing RBAC, token revocation checks, and resource ownership.
- **Atomic & Idempotent State**: Issue creation, duplicate merges, admin verification, and point awards execute inside **Firestore transactions** with deterministic `points_history/{reason}:{issue_id}` keys so retries can never double-award points.
- **Campus-Aware Deduplication (≤ 25 m)**: Unlike naive radius checks that falsely merge adjacent buildings, duplicates require **all 5 signals**: same campus, same nearest landmark node, same category, Haversine distance ≤ 25 m, and active status (`Open` or `In Progress`).
- **Fail-Open Cost Guardrails & Fail-Closed Security**: TextBee SMS abuse caps fail open so a counter outage never blocks a legitimate student report, whereas production CORS and admin fresh-auth guards fail closed.

---

## 🏗 System Architecture

```mermaid
flowchart TB
    subgraph Client["Client Tier (Browser SPA)"]
        UI["React 18 + Vite 8 + Tailwind 3.4"]
        Map["React Leaflet 4.2 + Recharts 2.10"]
        FBClient["Firebase JS SDK v11\n(Email/Password Auth)"]
    end

    subgraph Edge["Edge / Reverse Proxy"]
        Nginx["Nginx 1.27 Alpine\nStatic SPA + /api/* Proxy"]
    end

    subgraph API["FastAPI Backend (Python 3.11 + Uvicorn)"]
        CORS["CORS Allow-List\n(Fail-Closed in Production)"]
        Guards["Security Middleware & Deps\ncore/auth.py · permissions.py\nownership.py · ratelimit.py"]

        subgraph Slices["Vertical Feature Slices"]
            FAuth["auth & profile"]
            FIssues["issues & duplicate_check"]
            FNav["navigation & A* graph"]
            FGam["gamification"]
            FNotif["notifications"]
            FSup["supervisors"]
            FSMS["sms + i18n templates"]
        end
    end

    subgraph Data["Data & External Providers"]
        FBAuth["Firebase Authentication\n(ID Token + Revocation)"]
        Firestore["Cloud Firestore\n(Deny-by-Default Client Rules)"]
        TextBee["TextBee Android Gateway\n(en / te / hi SMS)"]
    end

    UI -->|"Static Assets & /api/*"| Nginx
    Map --- UI
    UI -->|"Sign In / Mint ID Token"| FBClient
    FBClient --> FBAuth
    Nginx -->|"HTTP Proxy :8000"| CORS
    CORS --> Guards
    Guards --> Slices
    FAuth --> FBAuth
    Slices -->|"Firebase Admin SDK v7.2"| Firestore
    FNotif --> FSMS
    FSMS -->|"Best-Effort HTTPS"| TextBee
```

---

## 🔀 Core Engineering Flowcharts

### 1. Issue Reporting, Campus-Aware Deduplication & Alert Pipeline

Every `POST /api/issues/` request passes through IP rate limiting, daily per-user quota checks, landmark snapping, and a 5-condition deduplication engine before triggering atomic transactions and localized notifications.

```mermaid
flowchart TD
    Start(["POST /api/issues/\nBearer ID Token"]) --> RL["IP Rate Limit Check\n(30 req / 3600s)"]
    RL --> Cap["Daily User Issue Cap\n(usage_counters: 10/day, Fail-Open)"]
    Cap --> Resolve["Resolve campusId & Nearest Landmark\n(building_id from Navigation Graph)"]
    Resolve --> DupQuery{"Duplicate Match?\nSame campus + building + category\nStatus Open/In Progress + Dist <= 25m"}

    DupQuery -- "No Match (New Issue)" --> TxNew["Atomic Firestore Transaction\n1. Create issues/{id} (smsSent=false)\n2. Award +10 pts (report_issue)"]
    TxNew --> Route["Route Category -> Department\n-> Active Supervisor UID"]
    Route --> Notif["Create In-App Notification\n(notifications/)"]
    Notif --> SmsGuard{"smsSent == false AND\nSupervisor Cap < 30/day AND\nCooldown >= 60s?"}
    SmsGuard -- "Yes" --> SendSMS["Load Template (en/te/hi)\nDispatch via TextBee\nMark smsSent=true"]
    SmsGuard -- "No (Skipped / Guarded)" --> DoneNew(["Return 200: Created +10 pts"])
    SendSMS --> DoneNew

    DupQuery -- "Match Found" --> CheckSelf{"UID or Legacy Email\nin reportedBy[]?"}
    CheckSelf -- "Already Reported" --> NoWrite["No Firestore Writes\nAward 0 pts"]
    NoWrite --> DoneDupSelf(["Return 200: alreadyReported=true"])

    CheckSelf -- "New Unique Reporter" --> TxMerge["Atomic Merge Transaction\n1. reportCount + 1 & ArrayUnion(uid)\n2. Escalate Priority: >=5 High, >=10 Critical\n3. Award +5 pts (confirm_issue)"]
    TxMerge --> DoneMerge(["Return 200: Merged +5 pts"])
```

---

### 2. Issue Resolution & Admin Verification Lifecycle

Status transitions are strictly enforced by `STATUS_TRANSITIONS` in `core/config.py`. Moving to `Resolved` mandates proof-of-work imagery (validated safe HTTP/HTTPS URL or raster base64 data URL `<= 512 KB`), and closing awards verification points idempotently.

```mermaid
stateDiagram-v2
    [*] --> Open : Student reports issue (+10 pts)
    Open --> InProgress : Assigned supervisor starts work via PUT /api/issues/{id}/status
    InProgress --> Resolved : Supervisor attaches proof image (URL or raster data URL <= 512 KB)
    Resolved --> Closed : Admin approves via POST /api/issues/{id}/verify (+20 pts atomic)
    Resolved --> InProgress : Admin rejects and reopens (notifies supervisor)
    Closed --> [*]
```

---

### 3. A\* Accessible Campus Navigation Engine

`features/navigation/graph.py` constructs an in-memory adjacency list from `campuses/{campus_id}/nodes` and `edges`. When `accessibility_mode=True`, non-accessible edges (such as stairs) are pruned before running A\* with a Haversine great-circle heuristic.

```mermaid
flowchart LR
    Req(["POST /api/navigation/route\nstart_node, end_node, accessibility_mode"]) --> RL["Rate Limit\n(60 req / 60s)"]
    RL --> Fetch["Load Graph from Firestore\ncampuses/{id}/nodes & edges"]
    Fetch --> Mode{"accessibility_mode\n== True?"}
    Mode -- "Yes" --> Prune["Filter Out Edges Where\nis_accessible == False (e.g. Stairs)"]
    Mode -- "No" --> Full["Include All Valid\nCampus Edges"]
    Prune --> AStar["Run A* Search\nf(n) = g(n) + haversine(n, goal)"]
    Full --> AStar
    AStar --> PathFound{"Path Exists?"}
    PathFound -- "Yes" --> Resp(["Return Ordered Coordinates,\nNode Names & Distance (m)"])
    PathFound -- "No" --> Err404(["Return 404: No Accessible Route"])
```

---

### 4. Zero-Trust Auth, Token Revocation & Fresh-Auth Flow

Role claims are **never trusted from the client**. Every request resolves `CurrentUser` from Firestore role collections, checks Firebase token revocation, and enforces a 5-minute `auth_time` freshness window on destructive admin actions.

```mermaid
sequenceDiagram
    autonumber
    actor Admin as Admin Browser
    participant FB as Firebase Auth
    participant API as FastAPI (core/auth & permissions)
    participant DB as Firestore (admins/{uid})

    Admin->>FB: Sign in (Email/Password)
    FB-->>Admin: JWT ID Token (uid, auth_time)
    Admin->>API: POST /api/supervisors/{uid}/deactivate\nAuthorization: Bearer <token>
    API->>FB: verify_id_token(token, check_revoked=True)
    FB-->>API: Valid Claims (uid, auth_time)
    API->>DB: Lookup Role Profile (admins/{uid})
    DB-->>API: role="admin", isActive=true

    alt auth_time older than 300s (FRESH_AUTH_MAX_AGE_SECONDS)
        API-->>Admin: 403 Forbidden (code REAUTH_REQUIRED)
        Admin->>FB: ReauthModal Prompts Password Re-entry
        FB-->>Admin: Fresh ID Token
        Admin->>API: Retry Request with Fresh Token
    end

    API->>FB: revoke_refresh_tokens(target_uid)
    API->>DB: Update target isActive=false
    API-->>Admin: 200 OK (Target Session Terminated)
```

---

## 🛠 Tech Stack Matrix

<details open>
<summary><strong>Click to collapse/expand full verified dependency & architecture breakdown</strong></summary>

### Frontend (`ACNS_v2/frontend`)
| Layer | Technology | Version | Purpose |
|---|---|---|---|
| **UI Framework** | React | `^18.2.0` | Component-driven SPA across Student, Supervisor, and Admin views |
| **Build Tool** | Vite (`@vitejs/plugin-react`) | `^8.2.0` | Fast HMR dev server & optimized production bundle (`dist/`) |
| **Routing** | React Router DOM | `^7.18.2` | Role-guarded routes (`RequireStudent`, `RequireSupervisor`, `RequireAdmin`) |
| **Styling** | Tailwind CSS + PostCSS + Autoprefixer | `^3.4.0` | Utility-first responsive UI system |
| **Geospatial UI** | Leaflet + React Leaflet | `^1.9.4` / `^4.2.1` | Interactive campus maps, pin-drop reporting, and A\* polyline rendering |
| **Analytics** | Recharts | `^2.10.0` | Admin/Supervisor resolution & category analytics charts |
| **HTTP & Auth** | Axios + Firebase JS SDK | `^1.19.0` / `^11.10.0` | Bearer token injection, 401/403 interceptors, & client auth |

### Backend (`ACNS_v2/backend`)
| Layer | Technology | Version | Purpose |
|---|---|---|---|
| **Runtime** | Python | `3.11` | Production runtime (slim Docker image & GitHub Actions CI) |
| **API Framework** | FastAPI | `==0.141.1` | Typed REST routers, OpenAPI docs (`/docs`), & dependency-injected guards |
| **ASGI Server** | Uvicorn | `==0.34.0` | Multi-worker ASGI serving with `--proxy-headers` support |
| **Validation** | Pydantic | `==2.13.4` | Strict request/response schemas & URL/image MIME boundary checks |
| **Data & Auth SDK** | Firebase Admin SDK | `==7.2.0` | ID token verification (`check_revoked=True`), Auth management, & Firestore transactions |
| **HTTP & Config** | Requests + python-dotenv | `==2.33.0` / `==1.2.2` | TextBee gateway dispatch & environment configuration |

### Infrastructure, Security & Messaging
| Domain | Technology / Mechanism | Details |
|---|---|---|
| **Database** | Cloud Firestore (NoSQL) | UID-first role collections, transactional counters, & campus graph subcollections |
| **SMS Gateway** | TextBee (`api.textbee.dev`) | Android SMS Gateway integration with localized `en` / `te` / `hi` templates |
| **Containerization** | Docker Compose + Nginx `1.27-alpine` | Same-origin `/api` proxy eliminating production CORS preflight overhead |
| **Supply Chain & CI** | GitHub Actions | `pytest` + `pip-audit --no-deps` + `vite build` + `npm audit --omit=dev` |

</details>

---

## 🔐 Zero-Trust Security Model

| Control | Implementation | Location |
|---|---|---|
| **Deny-by-Default Firestore** | Browser/mobile SDKs cannot read or write any collection directly; FastAPI Admin SDK is the sole data plane. | [`ACNS_v2/firestore.rules`](ACNS_v2/firestore.rules) |
| **Server-Side Identity & Revocation** | `verify_id_token(..., check_revoked=True)` + live Firestore lookup; deactivated accounts lose access immediately. | [`core/auth.py`](ACNS_v2/backend/core/auth.py) |
| **Role & Resource Ownership** | Endpoint guards (`require_student`, `require_supervisor`, `require_admin`) + per-document ownership checks. | [`core/permissions.py`](ACNS_v2/backend/core/permissions.py), [`core/ownership.py`](ACNS_v2/backend/core/ownership.py) |
| **Fresh-Auth Re-verification** | Sensitive admin actions (deactivate, activate, change email, reset password, delete) require `auth_time <= 300s` (`REAUTH_REQUIRED`). | [`core/permissions.py`](ACNS_v2/backend/core/permissions.py#L80-L97) |
| **In-Memory Rate Limiting** | Thread-safe O(1) fixed-window per-IP limiter across login, signup, reporting, verification, routing, & password resets. | [`core/ratelimit.py`](ACNS_v2/backend/core/ratelimit.py) |
| **SMS Cost & Abuse Guards** | Transactional Firestore `usage_counters`: max 10 new issues/user/day, max 30 SMS/supervisor/day, 60s SMS cooldown, plus persistent `smsSent` flag. | [`features/sms/counters.py`](ACNS_v2/backend/features/sms/counters.py) |
| **XSS & Payload Hygiene** | Only `http`/`https` URLs or raster `data:image/*` (`jpeg`, `png`, `gif`, `webp`, `bmp`) `<= 512 KB` accepted; SVG/JS schemes rejected. | [`core/config.py`](ACNS_v2/backend/core/config.py#L230-L253) |
| **PII Masking & Generic 500s** | Phone numbers masked in logs (`mask_phone`); SMS bodies, tokens, & tracebacks never leak to API responses (`LOG_FORMAT=json` supported). | [`features/sms/provider.py`](ACNS_v2/backend/features/sms/provider.py), [`core/logging.py`](ACNS_v2/backend/core/logging.py) |
| **Fail-Closed Production CORS** | Refuses to boot in `ENVIRONMENT=production` if `CORS_ALLOWED_ORIGINS` is unset; wildcard `*` is never used with credentials. | [`backend/main.py`](ACNS_v2/backend/main.py#L26-L44) |

---

## 📂 Repository Topology

```text
ACNS/
├── .github/workflows/ci.yml        # Automated CI: pytest + pip-audit + vite build + npm audit
└── ACNS_v2/
    ├── docker-compose.yml          # Single-host prod stack (Nginx SPA + FastAPI backend)
    ├── DEPLOYMENT.md               # Production TLS, Compose, VM & security ops runbook
    ├── firestore.rules             # Deny-by-default Firestore security rules
    ├── firebase.json               # Firebase project configuration
    │
    ├── frontend/                   # React 18 + Vite 8 + Tailwind 3.4 SPA
    │   ├── Dockerfile              # Multi-stage Node 20 -> Nginx 1.27 Alpine build
    │   ├── nginx.conf              # Static asset caching, /api proxy & SPA fallback
    │   ├── package.json
    │   └── src/
    │       ├── App.jsx             # Role-protected routes & ReauthModal
    │       ├── components/         # MapView, IssueCard, CameraCapture, Charts, Guards, Bells
    │       ├── constants/          # Departments, languages, status styles
    │       ├── hooks/              # useAdminNotifications
    │       ├── pages/              # Landing, Auth, Dashboards (3 roles), Report, Navigate, Leaderboard
    │       ├── services/           # api.js (Axios), firebase.js, session.js
    │       └── utils/              # imageDataUrl.js, passwordPolicy.js, safeUrl.js
    │
    └── backend/                    # FastAPI 0.141 + Python 3.11 (Vertical-Slice Architecture)
        ├── Dockerfile              # python:3.11-slim, exact pins, 2 Uvicorn workers
        ├── main.py                 # App entrypoint, CORS guard & router mounting
        ├── requirements.txt        # Exact-pinned dependencies for reproducible builds
        ├── core/                   # config, firebase, auth, permissions, ownership, ratelimit, logging
        ├── features/               # Vertical slices (router.py + service.py + schemas.py)
        │   ├── auth/               # Token verification, signup/login, user lifecycle
        │   ├── profile/            # UID-keyed profile lookup & legacy users/ fallback
        │   ├── issues/             # Workflow, 25m duplicate_check, priority escalation
        │   ├── navigation/         # Campus graph loader & A* pathfinder
        │   ├── gamification/       # Idempotent points engine & leaderboard
        │   ├── notifications/      # In-app notifications & SMS orchestration
        │   ├── supervisors/        # Admin CRUD & supervisor self-profile
        │   └── sms/                # TextBee provider, counters & templates (en/te/hi)
        ├── shared/utils/           # geo.py (Haversine), validators.py
        ├── scripts/                # Idempotent dev seeders (seed_users.py, seed_graph.py)
        ├── migrations/             # One-time idempotent backfills (incl. UID migration)
        └── tests/                  # 16-module Pytest regression & security test suite
```

---

## 🗄 Firestore Data Model

All primary identity documents are keyed by **Firebase Auth UID**. Email addresses are mutable profile attributes, never primary keys.

| Collection / Path | Key | Purpose & Key Fields |
|---|---|---|
| `students/{uid}` | Firebase UID | Student profile (`displayName`, `email`, `campusId`, `role`, `phoneNumber`, `isActive`, timestamps) |
| `supervisors/{uid}` | Firebase UID | Supervisor profile + `department` (auto-routing key) & `preferredLanguage` (`en` / `te` / `hi`) |
| `admins/{uid}` | Firebase UID | Administrator profile |
| `issues/{issueId}` | Auto ID | Reporter `uid`, `category`, `campusId`, `buildingId`, `lat`/`lng`, `status`, `priority`, `reportCount`, `reportedBy[]`, `proofImageUrl`, `smsSent` |
| `notifications/{id}` | Auto ID | In-app notifications (`userId`, `title`, `message`, `issueId`, `read`, `createdAt`) |
| `campuses/{campusId}` | Campus ID | Campus metadata (`name`, `center_lat`, `center_lng`, `zoom`, `boundary_coords[]`) |
| `campuses/{id}/nodes/{nodeId}` | Node ID | Landmarks, gates, junctions (`name`, `lat`, `lng`, `node_type`, `is_landmark`) |
| `campuses/{id}/edges/{edgeId}` | Edge ID | Walkable graph links (`node_a`, `node_b`, `distance_meters`, `is_accessible`, `is_bidirectional`, `surface_type`) |
| `gamification_users/{uid}` | Firebase UID | `totalPoints`, `issuesReported`, `issuesResolved`, `displayName` |
| `.../points_history/{event_key}` | `{reason}:{issueId}` | Append-only idempotency & audit ledger preventing duplicate awards |
| `usage_counters/{kind}:{date}:{uid}` | Composite Key | Transactional UTC-daily counters & cooldown timestamps for SMS abuse protection |

> **Legacy note:** `users/{email}` is retained strictly as a read-only fallback during UID migration; new writes never target it.

---

## 📡 API Surface

All routes are mounted under `/api` in [`ACNS_v2/backend/main.py`](ACNS_v2/backend/main.py). Interactive Swagger/OpenAPI documentation is available at `/docs`.

<details>
<summary><strong>View all 31 REST endpoints across 6 feature routers (with auth guards & rate limits)</strong></summary>

### Auth & Users (`/api/auth`)
| Method | Endpoint | Auth / Guard | Rate Limit | Description |
|---|---|---|---|---|
| `POST` | `/api/auth/login` | Public (ID Token) | `20 / 60s` | Verify Firebase ID token, self-heal profile, record `lastLogin` |
| `POST` | `/api/auth/signup` | Public (ID Token) | `10 / 3600s` | Register default `user` role profile atomically |
| `GET` | `/api/auth/profile/{userId}` | Self or Admin | — | Fetch profile by email |
| `GET` | `/api/auth/uid/{uid}` | Self or Admin | — | Fetch profile by Firebase UID |
| `GET` | `/api/auth/users` | Admin | — | List user profiles (`?includeInactive=false`) |
| `PATCH` | `/api/auth/users/{userId}` | Admin | — | Update user fields / role (`ADMIN_UPDATABLE_FIELDS`) |
| `POST` | `/api/auth/users/{userId}/deactivate` | Admin + **Fresh Auth** | — | Disable user + revoke Firebase refresh tokens |
| `POST` | `/api/auth/users/{userId}/activate` | Admin + **Fresh Auth** | — | Re-enable disabled user account |
| `GET` | `/api/auth/valid-roles` | Public | — | Return supported roles & default role |
| `GET` | `/api/auth/valid-languages` | Public | — | Return supported SMS ISO 639-1 language codes |

### Issues (`/api/issues`)
| Method | Endpoint | Auth / Guard | Rate Limit | Description |
|---|---|---|---|---|
| `POST` | `/api/issues/` | Student | `30 / 3600s` | Create issue or merge duplicate (`<= 25m`), award points, dispatch SMS |
| `GET` | `/api/issues/` | Authenticated | — | Role-scoped listing (admin: all, supervisor: assigned, student: own) |
| `GET` | `/api/issues/{id}` | Ownership Guard | — | Issue details enriched with campus & building display names |
| `PUT` | `/api/issues/{id}/status` | Assigned Supervisor / Admin | — | Transition status (`Open -> In Progress -> Resolved` with proof) |
| `POST` | `/api/issues/{id}/verify` | Admin | `30 / 60s` | Close (`+20 pts` atomic) or reopen resolved issue |

### Navigation (`/api/navigation`)
| Method | Endpoint | Auth / Guard | Rate Limit | Description |
|---|---|---|---|---|
| `POST` | `/api/navigation/route` | Authenticated | `60 / 60s` | Compute shortest A\* campus route (with optional `accessibility_mode`) |
| `GET` | `/api/navigation/campuses/{campus_id}/nodes` | Authenticated | — | List landmark nodes for frontend route selectors |

### Gamification (`/api/gamification`)
| Method | Endpoint | Auth / Guard | Rate Limit | Description |
|---|---|---|---|---|
| `GET` | `/api/gamification/leaderboard` | Authenticated | — | Top contributors ranked by `totalPoints` (default 10, max 100) |
| `GET` | `/api/gamification/user/{userId}` | Self or Admin | — | User points profile, stats, and live rank |
| `POST` | `/api/gamification/award` | Admin | `30 / 60s` | Idempotent manual/hook point award |

### Notifications (`/api/notifications`)
| Method | Endpoint | Auth / Guard | Rate Limit | Description |
|---|---|---|---|---|
| `GET` | `/api/notifications/{userId}` | Self or Admin | — | Fetch in-app notifications for UID (with email resolution) |

### Supervisors (`/api/supervisors`)
| Method | Endpoint | Auth / Guard | Rate Limit | Description |
|---|---|---|---|---|
| `GET` | `/api/supervisors/` | Admin | — | List supervisor accounts (`?includeInactive=false`) |
| `POST` | `/api/supervisors/` | Admin | `20 / 3600s` | Provision Firebase Auth account + supervisor profile |
| `GET` | `/api/supervisors/{uid}` | Self or Admin | — | Fetch single supervisor profile |
| `PATCH` | `/api/supervisors/{uid}` | Admin | — | Update supervisor department, phone, language, display name |
| `PATCH` | `/api/supervisors/{uid}/profile` | Self Supervisor / Admin | — | Whitelisted self-service update (name, phone, language) |
| `POST` | `/api/supervisors/{uid}/change-email` | Admin + **Fresh Auth** | — | Update Firebase Auth + Firestore email & revoke tokens |
| `POST` | `/api/supervisors/{uid}/deactivate` | Admin + **Fresh Auth** | — | Soft-delete supervisor & block login |
| `POST` | `/api/supervisors/{uid}/activate` | Admin + **Fresh Auth** | — | Re-enable supervisor account |
| `DELETE` | `/api/supervisors/{uid}` | Admin + **Fresh Auth** | — | Permanently delete (blocked while open issues remain assigned) |
| `POST` | `/api/supervisors/{uid}/reset-password` | Admin + **Fresh Auth** | `10 / 3600s` | Reset supervisor password & revoke active sessions |

</details>

---

## 🚀 Quick Start

### Option A — Docker Compose (Production Single-Host)

> Recommended for staging or single-VM deployments. Nginx serves the SPA on port `80` and proxies `/api` to FastAPI on port `8000` (same-origin, zero CORS overhead). See [`ACNS_v2/DEPLOYMENT.md`](ACNS_v2/DEPLOYMENT.md) for TLS termination with Caddy/Certbot.

```bash
cd ACNS_v2
cp backend/.env.example backend/.env
# Set ENVIRONMENT=production, CORS_ALLOWED_ORIGINS, FRONTEND_BASE_URL, and TEXTBEE_*
# Place your Firebase Admin credentials at ACNS_v2/backend/serviceAccountKey.json
docker compose up --build -d
```

### Option B — Local Development

**Prerequisites:** Node.js `>= 18` (`20` in CI), Python `>= 3.10` (`3.11` in CI), a Firebase project with **Firestore** + **Email/Password Auth**, and optionally **TextBee** on Android for real SMS dispatch.

1. **Firebase Credentials:** Download your service account JSON from Firebase Console → *Project Settings → Service accounts* and save it as `ACNS_v2/backend/serviceAccountKey.json` (gitignored).
2. **Backend Setup:**
   ```bash
   cd ACNS_v2/backend
   python -m venv .venv
   # Windows: .venv\Scripts\activate  |  macOS/Linux: source .venv/bin/activate
   pip install -r requirements.txt
   cp .env.example .env
   uvicorn main:app --reload
   ```
   Backend runs at `http://localhost:8000` (Swagger UI at `http://localhost:8000/docs`).
3. **Frontend Setup:**
   ```bash
   cd ACNS_v2/frontend
   npm install
   cp .env.example .env
   npm run dev
   ```
   Frontend runs at `http://localhost:5173`.
4. **Optional Dev Seeding (Development/Local only):**
   ```bash
   cd ACNS_v2/backend
   python -m scripts.seed_graph    # Seeds Methodist campus landmarks & accessible edges
   python -m scripts.seed_users    # Requires SEED_ACCOUNT_PASSWORD in backend/.env
   ```

<details>
<summary><strong>Environment Variables Reference (Frontend & Backend)</strong></summary>

#### Frontend (`ACNS_v2/frontend/.env`)
| Variable | Required | Default / Example | Description |
|---|---|---|---|
| `VITE_API_URL` | ✅ | `http://localhost:8000/api` | Backend base URL including `/api` (use `/api` behind Nginx) |
| `VITE_FIREBASE_API_KEY` | ✅ | — | Firebase web app API key |
| `VITE_FIREBASE_AUTH_DOMAIN` | ✅ | — | Firebase auth domain |
| `VITE_FIREBASE_PROJECT_ID` | ✅ | — | Firebase project ID |
| `VITE_FIREBASE_MESSAGING_SENDER_ID` | ✅ | — | Firebase messaging sender ID |
| `VITE_FIREBASE_APP_ID` | ✅ | — | Firebase web app ID |

#### Backend (`ACNS_v2/backend/.env`)
| Variable | Required | Default | Description |
|---|---|---|---|
| `ENVIRONMENT` | ⬜ | `development` | `development`, `local`, or `production` |
| `CORS_ALLOWED_ORIGINS` | Prod ✅ | `http://localhost:5173,...` | Comma-separated allowed origins (fail-closed in `production`) |
| `FRONTEND_BASE_URL` | ✅ | `http://localhost:5173` | Origin used in SMS issue deep-links (no trailing slash) |
| `TEXTBEE_API_KEY` | ✅ (SMS) | — | TextBee Android Gateway API key |
| `TEXTBEE_DEVICE_ID` | ✅ (SMS) | — | TextBee connected Android device ID |
| `TEXTBEE_BASE_URL` | ⬜ | `https://api.textbee.dev` | TextBee API base URL |
| `FRESH_AUTH_MAX_AGE_SECONDS` | ⬜ | `300` | Max ID token age for sensitive admin actions |
| `RATE_LIMIT_ENABLED` | ⬜ | `true` | Toggle in-memory per-IP rate limiting (`RATE_LIMIT_*` overrides supported) |
| `SMS_ABUSE_ENABLED` | ⬜ | `true` | Toggle Firestore transactional SMS abuse guards |
| `SMS_ABUSE_MAX_NEW_ISSUES_PER_USER_PER_DAY` | ⬜ | `10` | Daily new-issue cap per student |
| `SMS_ABUSE_MAX_SMS_PER_SUPERVISOR_PER_DAY` | ⬜ | `30` | Daily outbound SMS cap per supervisor |
| `SMS_ABUSE_SMS_COOLDOWN_SECONDS` | ⬜ | `60` | Minimum interval between SMS dispatches per supervisor |
| `MAX_IMAGE_DATA_BYTES` | ⬜ | `524288` (512 KB) | Max decoded raster base64 image size (mirrored in frontend) |
| `LOG_LEVEL` / `LOG_FORMAT` | ⬜ | `WARNING` / `text` | Logging verbosity & optional `json` structured logs |
| `SEED_ACCOUNT_PASSWORD` | Dev Seed | — | Required only when running `scripts/seed_users.py` |

</details>

---

## 🧪 CI, Testing & Supply Chain

Every push to `main` and every pull request triggers [`.github/workflows/ci.yml`](.github/workflows/ci.yml):

| Job | Runner | Pipeline Steps |
|---|---|---|
| **Backend** | `ubuntu-latest` (Python `3.11`) | Install exact-pinned `requirements.txt` → `python -m pytest tests -q` → `pip-audit --no-deps -r requirements.txt` |
| **Frontend** | `ubuntu-latest` (Node `20`) | `npm ci` → `npm run build` (Vite bundle verification) → `npm audit --omit=dev` |

### Running Locally

```bash
# Backend regression & security suite (16 test modules — 210 tests passing)
cd ACNS_v2/backend
python -m pytest tests -q

# Frontend production build check
cd ACNS_v2/frontend
npm run build
```

> **Note:** Pure-logic, geo, A\* navigation graph, rate-limit, SMS abuse, template, and validator tests run with zero external credentials. API-contract tests requiring `serviceAccountKey.json` skip automatically when the key is absent.

---

## 📸 Screenshots

> Replace the placeholders below with live captures from your running instance.

| Student Dashboard | Supervisor Dashboard | Admin Analytics Panel |
|---|---|---|
| ![Student Dashboard](screenshots/student-dashboard.png) | ![Supervisor Dashboard](screenshots/supervisor-dashboard.png) | ![Admin Panel](screenshots/admin-panel.png) |

| Issue Reporting & Map | A\* Campus Navigation | Gamification Leaderboard |
|---|---|---|
| ![Issue Reporting](screenshots/report-issue.png) | ![Campus Map](screenshots/campus-map.png) | ![Leaderboard](screenshots/leaderboard.png) |

---

## 🗺 Roadmap

- [x] Vertical-slice FastAPI backend with UID-first role collections
- [x] Campus-aware duplicate detection (≤ 25 m) & priority escalation
- [x] A\* accessible campus navigation engine + Leaflet integration
- [x] Localized TextBee SMS alerts (`en` / `te` / `hi`) + transactional abuse guards
- [x] Zero-trust auth (`check_revoked=True`), fresh-auth checks, rate limits, & deny-by-default Firestore rules
- [x] Docker Compose + Nginx production stack & GitHub Actions CI (`pytest` + `pip-audit` + `npm audit`)
- [ ] Real-time issue streaming via WebSockets or Firestore snapshot listeners
- [ ] Cursor-based pagination & server-side filtering on list endpoints
- [ ] Cloud object storage (Firebase Storage / S3) for proof-of-work images beyond base64 payloads
- [ ] Full frontend UI localization (`en` / `te` / `hi`) matching SMS templates
