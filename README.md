# WorkflowSpot — Distributed Workflow & Saga Orchestration Engine

A full-stack, multi-tenant **Workflow & Saga Orchestration Platform** built with **React**, **Vite**, **Tailwind CSS**, and **React Flow** on the frontend, powered by a **Node.js / Express / TypeScript / MongoDB Atlas** backend with **BullMQ / Redis** async execution and reverse-order Saga compensation.

This repository focuses heavily on delivering a polished, SaaS-grade **frontend console** for designing DAG workflows visually, validating graphs in real time, switching tenants seamlessly, managing API keys, and monitoring live workflow & Saga executions.

---

## Table of Contents

- [Frontend Highlights](#frontend-highlights)
- [Backend, Engine & Integration Work](#backend-engine--integration-work)
- [Key Fixes & Improvements](#key-fixes--improvements)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [API Overview](#api-overview)
- [Environment Variables](#environment-variables)
- [Getting Started (Local Development)](#getting-started-local-development)
- [Deployment (Vercel + Render)](#deployment-vercel--render)
- [Testing & Builds](#testing--builds)

---

## Frontend Highlights

The frontend (`frontend/`) is a responsive, dark/light-themed SaaS console built for **real-time workflow design, execution telemetry, and multi-tenant operations**.

### 1. Visual DAG Workflow Builder (`/builder`)
Built with **React Flow (`@xyflow/react`)** and a custom graph engine (`frontend/src/utils/graphAlgorithms.js`), inspired by modern automation platforms like **n8n**, **Zapier**, **Make.com**, and **Linear**:
- **7 Custom Specialized Nodes** (`frontend/src/components/CustomNodes/`):
  - `StartNode.jsx` (Green) — Webhook, Schedule/Cron (`0 2 * * *`), System Event, or Manual trigger ingress.
  - `TaskNode.jsx` (Indigo) — Custom action handlers with retry thresholds and timeouts.
  - `ConditionNode.jsx` (Amber) — Expression evaluation (e.g., `payload.amount > 1000`) with dual **TRUE** (Emerald) and **FALSE** (Rose) branching ports.
  - `ApiNode.jsx` (Cyan) — Outbound REST HTTP calls (`GET`, `POST`, `PUT`, `DELETE`, `PATCH`), URLs, headers, payload body, and timeout.
  - `DelayNode.jsx` (Purple) — Configurable delay intervals (milliseconds, seconds, minutes, hours).
  - `LoopNode.jsx` (Orange) — Controlled repeated iterations with maximum iteration bounds and batch size.
  - `EndNode.jsx` (Slate/Red) — Terminal outcomes (`COMPLETED`, `FAILED`, `CANCELLED`) and event emission.
- **Node Palette & Slide-Over Config Panel** — Drag-and-drop or click-to-insert nodes directly onto the canvas and edit node attributes inline without leaving the builder.
- **Real-Time Topological Validation & Cycle Detection (`ValidationPanel.jsx`)**:
  - **3-Color DFS Cycle Detection** with glowing red pulse highlighting on illegal loop edges and exact cycle path reconstruction.
  - **One-Click "Break Loop Edge" Auto-Resolver** to fix detected cycles directly from the validation panel.
  - **Kahn's Algorithm Topological Sort** for DAG verification and execution ordering.
  - Validation checks for missing Start/End nodes, duplicate IDs, self-loops, disconnected nodes, missing/invalid API URLs, empty conditions, partial branches, invalid delays, and invalid loop limits.
- **Interactive Test Simulator & Builder Controls** — Step-by-step canvas simulation highlighting active nodes in real time, 25-step Undo/Redo stack, Zoom, Fit View, Minimap, Dot Grid, backend template loading, JSON Import/Export, and live execution triggering.

### 2. Orchestration Telemetry Dashboard (`/`)
- **Live KPI Stat Cards** — Total Workflows, Active Pipelines, Total Executions, Success Rate, and Failed/Compensated counts computed dynamically from real backend data.
- **Recharts Visualizations**:
  - Area chart for **24-hour** and **7-day** execution throughput (total, succeeded, failed).
  - Donut chart for **Node Execution Breakdown** across workflow definitions.
- **Live Execution Stream & Active Workflows** — Quick drill-down links into individual runs and the visual builder.
- **Smooth Initial Loading State** — Loading spinner prevents flashing zero metrics while backend requests settle (helpful on cold starts).

### 3. Workflow Repository (`/workflows`)
- **Grid & Table View Toggle** — Switch between rich `WorkflowCard` tiles and a dense sortable data table.
- **Search, Filter & Sort** — Filter by `ALL`, `ACTIVE`, `PAUSED`, `DRAFT`; search by name, description, or tag; sort by Last Modified, Name, or Total Runs.
- **Per-Workflow Live Metrics** — Displays real `totalExecutions`, `successRate` progress bar, and `lastExecutedAt` by joining workflow and execution data (with backend aggregation support).
- **One-Click Actions** — Trigger execution, edit on canvas, toggle active status, duplicate, or delete workflows, plus a clean loading spinner before data arrives.

### 4. Live Execution Monitoring & Saga Banner (`/executions/live`, `/executions/:id`)
- **Real-Time Polling Telemetry** — Automatically polls non-terminal executions (`PENDING`, `RUNNING`, `COMPENSATING`) until completion.
- **Saga Distributed Transaction Banner** — Dedicated status banner explaining Saga outcomes (`IN_PROGRESS`, `COMPLETED`, `COMPENSATING`, `COMPENSATED`, `COMPENSATION_FAILED`).
- **Step Timeline & Payload Inspector** — Expandable step-by-step execution timeline with per-step status, duration, timestamps, outputs, and error diagnostics, plus Input/Output payload tabs.
- **Accurate Progress & Elapsed Duration** — Computes real `durationMs` from `startedAt`/`completedAt` and handles completed terminal nodes cleanly.
- **Execution Controls** — Copy Execution ID, Cancel, Retry, Pause/Resume UI controls, and direct **Open Canvas** navigation.

### 5. Execution History (`/executions`)
- **Searchable, Sortable DataTable** with auto-refresh polling every 3 seconds.
- **Status Filtering** across `PENDING`, `RUNNING`, `COMPLETED`, `FAILED`, `COMPENSATING`, `COMPENSATED`, `COMPENSATION_FAILED`, and `CANCELLED`.
- **Quick Log Viewer Modal**, copyable execution IDs, Cancel, Retry, and click-through to Live Monitoring.

### 6. Multi-Tenant Workspace & API Key Management (`/tenants`, `/api-keys`, `/settings`)
- **Tenant Switcher (`Navbar.jsx`)** — Real-time organization switching (e.g., Acme Technologies, Beta Solutions) with ambient tenant context persisted in `AuthContext`.
- **Multi-Tenant Isolation Overview (`/tenants`)** — Visualizes logical partition boundaries, quota meters, storage metrics, SLA tracking, and team RBAC roles (Owner, Admin, Developer, Viewer).
- **API Key Management (`/api-keys`)** — Generate tenant-scoped API keys with permission scopes (`workflows:read`, `workflows:write`, `workflows:execute`, `keys:manage`), view masked keys in a sortable table, copy secrets once on creation, rotate keys, revoke, or delete records.
- **Auth & Console Pages** — Styled `Login`, `Register`, `ForgotPassword`, and `Settings` pages.

### 7. Frontend Architecture, UX & API Layer
- **Centralized Axios Client (`src/services/api.js`)**:
  - Reads `VITE_API_URL` (falls back to `http://localhost:3000/api`).
  - Request interceptor attaches the active `x-api-key` header automatically from `localStorage`.
  - Response interceptor unwraps `response.data` and normalizes API/offline errors cleanly.
- **Dedicated Service Layer (`src/services/`)** — `workflowService.js`, `executionService.js`, `apiKeyService.js`, and `socketService.js` (Socket.IO client with graceful fallback).
- **Theme & Navigation Polish**:
  - Persistent **Dark / Light Mode** via `ThemeContext` (Tailwind `dark` class).
  - **Collapsible Sidebar** (`Sidebar.jsx`) with smooth expand/collapse UX and click-to-expand when collapsed.
  - Global **Create Workflow Modal** accessible from the Navbar and pages.
- **Mock Data Removal** — Replaced all frontend mock data with live backend API integrations.
- **SPA Routing on Vercel (`frontend/vercel.json`)** — Rewrite rule routes all client-side paths to `/index.html` so refreshing deep links (like `/workflows` or `/builder`) works properly.
- **WorkflowSpot Rebranding** — Renamed all UI titles, fallback emails, and docs from FlowForge to **WorkflowSpot**.

---

## Backend, Engine & Integration Work

The backend (`backend/`) provides the REST API, persistence, security, and execution runtime integrated with the frontend:

- **Express 5 + TypeScript + Mongoose (MongoDB Atlas)** with modular domain folders (`auth`, `tenants`, `api-keys`, `workflows`, `executions`, `queues`, `saga`).
- **API Key Authentication & Multi-Tenant Isolation** — Keys are generated with `crypto.randomBytes`, stored as **SHA-256 hashes** only, and validated via `apiKeyAuth` middleware (`x-api-key` header) to scope all tenant queries.
- **Workflow Execution Engine** — Traverses DAG nodes (`start`/`trigger`, `task`, `condition`, `http`/`api`, `end`/`terminal`) with cycle guards, condition branch routing, idempotency keys, and per-step MongoDB persistence.
- **Saga Orchestrator** — Registers compensating actions during forward steps and executes **reverse-order (LIFO) compensations** on forward failures, tracking `COMPENSATED` and `COMPENSATION_FAILED` outcomes.
- **Async Queue & Resilience** — Enqueues jobs to **BullMQ + Redis** when available, with an automatic in-process asynchronous fallback when Redis is not configured, plus worker startup recovery (`worker.ts`).
- **Workflow Templates & Seeding** — Built-in workflow templates (`/api/workflows/templates`) and idempotent demo seed script (`backend/src/seed-demo-saga.ts`) for Acme Technologies, Beta Solutions, and the E-Commerce Order Processing Saga.
- **Health Endpoints** — `/health` and `/healthz` for cloud hosting liveness/readiness probes (e.g., Render).

---

## Key Fixes & Improvements

- **Fixed Executions Stuck in `RUNNING` (0.0% Success Rate Bug)**:
  - Root cause: `end.node.ts` returned `context.previousNodeOutputs` by reference and `execution.engine.ts` assigned it back onto `previousNodeOutputs[endNodeId]`, creating a circular object that broke Mongoose `save()` during final status persistence.
  - Fix: Shallow-copied `previousNodeOutputs` in `end.node.ts`, excluded terminal nodes from being stored back into `previousNodeOutputs`, replaced final `save()` with atomic `ExecutionModel.updateOne()`, and added a `try/catch` fallback to mark unexpected errors as `FAILED`.
  - Auto-healing: Added `reconcileStuckExecutions()` on server startup and read-time healing in `execution.service.ts` so previously completed runs stuck in `RUNNING` automatically transition to `COMPLETED` with accurate `completedAt` and `durationMs`.
- **Fixed `0` Total Runs on Workflows Page**:
  - Added MongoDB `$group` aggregation in `workflow.service.ts` (`getWorkflows` and `getWorkflowById`) to return `totalExecutions`, `successRate`, and `lastExecutedAt`.
  - Updated `Workflows.jsx` to merge execution metrics cleanly in both Grid and Table views and display a loading indicator.
- **Fixed Sidebar Collapse/Expand & Dashboard Flash**:
  - Fixed sidebar toggle visibility and added auto-expand behavior when clicking collapsed items.
  - Added initial loading spinners on `Dashboard.jsx` and `Workflows.jsx` to prevent flashing zero values.
- **Pre-Deployment Cleanup**:
  - Removed temporary/demo backend files and all frontend mock data.
  - Added `/health` and `/healthz` endpoints and `frontend/vercel.json` SPA rewrites.
  - Rebranded from FlowForge to **WorkflowSpot**.

---

## Tech Stack

| Layer | Technologies |
| --- | --- |
| **Frontend** | React 18, Vite 6, React Router DOM 6, Tailwind CSS 3, React Flow (`@xyflow/react`), Recharts, Lucide React, Axios, Socket.IO Client |
| **Backend** | Node.js, TypeScript, Express 5, Mongoose 9, MongoDB Atlas |
| **Queue / Async** | BullMQ, ioredis (with in-process execution fallback) |
| **Hosting** | Vercel (Frontend SPA), Render (Backend API) |

---

## Project Structure

```text
workflow-orchestration-engine/
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── CustomNodes/
│   │   │   │   ├── ApiNode.jsx
│   │   │   │   ├── ConditionNode.jsx
│   │   │   │   ├── DelayNode.jsx
│   │   │   │   ├── EndNode.jsx
│   │   │   │   ├── LoopNode.jsx
│   │   │   │   ├── StartNode.jsx
│   │   │   │   └── TaskNode.jsx
│   │   │   ├── CreateWorkflowModal.jsx
│   │   │   ├── DataTable.jsx
│   │   │   ├── ExecutionTimeline.jsx
│   │   │   ├── Modal.jsx
│   │   │   ├── Navbar.jsx            # Tenant switcher, theme toggle, quick actions
│   │   │   ├── NodeConfigPanel.jsx
│   │   │   ├── NodePalette.jsx
│   │   │   ├── Sidebar.jsx           # Collapsible navigation sidebar
│   │   │   ├── StatCard.jsx
│   │   │   ├── ValidationPanel.jsx
│   │   │   ├── WorkflowCanvas.jsx
│   │   │   └── WorkflowCard.jsx
│   │   ├── context/
│   │   │   ├── AuthContext.jsx       # Active tenant, API key & auth state
│   │   │   └── ThemeContext.jsx      # Dark / Light mode persistence
│   │   ├── pages/
│   │   │   ├── Dashboard.jsx         # Telemetry KPIs & Recharts visualizations
│   │   │   ├── Workflows.jsx         # Grid/Table repository with live run metrics
│   │   │   ├── WorkflowBuilder.jsx   # React Flow DAG editor
│   │   │   ├── Executions.jsx        # Live monitoring & Saga status view
│   │   │   ├── ExecutionHistory.jsx  # Filterable execution audit table
│   │   │   ├── ApiKeys.jsx           # API key lifecycle management
│   │   │   ├── Tenants.jsx           # Tenant isolation & workspace overview
│   │   │   ├── Settings.jsx
│   │   │   ├── Login.jsx
│   │   │   ├── Register.jsx
│   │   │   └── ForgotPassword.jsx
│   │   ├── services/
│   │   │   ├── api.js                # Axios instance & x-api-key interceptors
│   │   │   ├── apiKeyService.js
│   │   │   ├── executionService.js   # Formatting, durationMs & status resolution
│   │   │   ├── socketService.js      # Socket.IO client with graceful fallback
│   │   │   └── workflowService.js
│   │   ├── utils/
│   │   │   └── graphAlgorithms.js    # 3-Color DFS cycle detection & Kahn's sort
│   │   ├── App.jsx
│   │   ├── index.css
│   │   └── main.jsx
│   ├── index.html
│   ├── vercel.json                   # SPA rewrite rules
│   ├── package.json
│   └── README.md
├── backend/
│   ├── src/
│   │   ├── config/redis.config.ts
│   │   ├── middleware/api-key-auth.middleware.ts
│   │   ├── modules/
│   │   │   ├── api-keys/             # SHA-256 hashed key CRUD
│   │   │   ├── auth/                 # /me, /tenants, /register-tenant
│   │   │   ├── executions/           # Routes, engine & node handlers
│   │   │   ├── queues/               # BullMQ queue + in-process fallback
│   │   │   ├── saga/                 # Reverse-order Saga orchestrator
│   │   │   ├── tenants/              # Tenant Mongoose model
│   │   │   └── workflows/            # CRUD, templates, validator & stats aggregation
│   │   ├── tests/                    # Sprint 1–4 verification & E2E suites
│   │   ├── app.ts                    # Express app, CORS, /health & /healthz
│   │   ├── server.ts                 # MongoDB connect + stuck execution reconciliation
│   │   ├── worker.ts                 # BullMQ worker + startup recovery
│   │   └── seed-demo-saga.ts         # Demo tenants, keys & Saga workflow seed
│   └── package.json
├── .env.example
└── README.md
```

---

## API Overview

| Method | Endpoint | Auth | Description |
| --- | --- | --- | --- |
| `GET` | `/health`, `/healthz` | Public | Health check for uptime/deployment probes |
| `GET` | `/api/auth/me` | `x-api-key` | Current authenticated tenant info |
| `GET` | `/api/auth/tenants` | Public | List active tenants for switching |
| `POST` | `/api/auth/register-tenant` | Public | Register tenant and issue root API key |
| `GET` | `/api/api-keys` | `x-api-key` | List tenant API keys |
| `POST` | `/api/api-keys` | `x-api-key` | Generate new API key (secret returned once) |
| `DELETE` | `/api/api-keys/:id` | `x-api-key` | Revoke API key |
| `GET` | `/api/workflows/templates` | `x-api-key` | List workflow templates |
| `GET` | `/api/workflows/templates/:id` | `x-api-key` | Fetch single template |
| `GET` | `/api/workflows` | `x-api-key` | List workflows with aggregated run metrics |
| `GET` | `/api/workflows/:id` | `x-api-key` | Get workflow by ID with run metrics |
| `POST` | `/api/workflows` | `x-api-key` | Create workflow |
| `POST` | `/api/workflows/:id/execute` | `x-api-key` | Trigger async workflow execution (`202`) |
| `PATCH` | `/api/workflows/:id` | `x-api-key` | Update workflow |
| `PATCH` | `/api/workflows/:id/activate` | `x-api-key` | Activate workflow |
| `PATCH` | `/api/workflows/:id/deactivate` | `x-api-key` | Deactivate workflow |
| `DELETE` | `/api/workflows/:id` | `x-api-key` | Delete workflow |
| `GET` | `/api/executions` | `x-api-key` | List executions for tenant |
| `GET` | `/api/executions/:id` | `x-api-key` | Get execution details and node timeline |
| `POST` | `/api/executions/:id/cancel` | `x-api-key` | Cancel running execution |
| `POST` | `/api/executions/:id/retry` | `x-api-key` | Retry execution |

---

## Environment Variables

See [`.env.example`](./.env.example) for the full template.

### Backend
| Variable | Required | Description |
| --- | --- | --- |
| `MONGODB_URI` | Yes | MongoDB Atlas connection string |
| `PORT` | No | Server port (defaults to `3000`; set by Render automatically) |
| `REDIS_HOST` | No | Redis host for BullMQ (falls back to in-process execution if unset) |
| `REDIS_PORT` | No | Redis port (defaults to `6379`) |
| `REDIS_PASSWORD` | No | Redis password |

### Frontend
| Variable | Required | Description |
| --- | --- | --- |
| `VITE_API_URL` | For prod | Backend API base URL **including `/api`**, e.g. `https://<your-backend>.onrender.com/api` (defaults to `http://localhost:3000/api`) |
| `VITE_SOCKET_URL` | Optional | Backend Socket.IO origin URL (defaults to `http://localhost:3000`) |

---

## Getting Started (Local Development)

### 1. Backend
```bash
cd backend
npm install
# Create backend/.env with MONGODB_URI (and optional Redis vars)
npm run seed      # Seeds demo tenants, API keys & Order Processing Saga
npm run dev       # Starts API server on http://localhost:3000
```

*(Optional)* Start the dedicated BullMQ worker if Redis is running:
```bash
cd backend
npm run worker
```

### 2. Frontend
```bash
cd frontend
npm install
npm run dev       # Starts Vite dev server on http://localhost:5173
```

---

## Deployment (Vercel + Render)

- **Backend (Render)**:
  - Root Directory: `backend`
  - Build Command: `npm install`
  - Start Command: `npm run seed && npm start`
  - Environment Variable: `MONGODB_URI`
  - Health Check Path: `/health` (or `/healthz`)
- **Frontend (Vercel)**:
  - Root Directory: `frontend`
  - Framework Preset: `Vite` (Output Directory: `dist`)
  - Environment Variable: `VITE_API_URL=https://<your-backend>.onrender.com/api`
  - SPA Routing handled automatically by `frontend/vercel.json`.

---

## Testing & Builds

```bash
# Backend TypeScript check & test suite (Sprints 1–4)
npm run build --prefix backend
npm test --prefix backend

# Frontend production build
npm run build --prefix frontend
```
