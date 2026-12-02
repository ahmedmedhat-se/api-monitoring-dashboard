# API Monitoring Dashboard
Track endpoint availability, latency, and status codes from a single dashboard.

> Developed by Ahmed Medhat.

[![Build Status](https://img.shields.io/github/actions/workflow/status/ahmedmedhat-se/api-monitoring-dashboard/ci.yml?branch=main)](https://github.com/ahmedmedhat-se/api-monitoring-dashboard/actions)
[![Node Version](https://img.shields.io/badge/node-%3E%3D20-339933.svg)](https://nodejs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6.svg)](https://www.typescriptlang.org)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15%2B-4169E1.svg)](https://www.postgresql.org)

## Overview
API Monitoring Dashboard is a full-stack application for tracking the health of HTTP API endpoints. It runs scheduled checks against each registered endpoint and records availability, response time, and HTTP status code. Results are presented through a SaaS-style web interface with real-time health indicators and historical analytics.

The project addresses a common operational gap: teams often learn that an API is failing from their users rather than from their tooling. By storing every check result and surfacing failures as they occur, the dashboard shortens the time between an outage and its detection, and it provides the historical data needed to spot latency regressions.

It is aimed at individual developers, small teams, and students who need straightforward endpoint monitoring without operating a full observability stack. The codebase is also a reference for a modular monolith built with React, NestJS, Prisma, and PostgreSQL.

## Features
All features listed below are implemented in the MVP.

**Authentication**
- Email and password registration and login (MVP)
- JWT-based session authentication for protected API routes (MVP)

**Endpoint Management**
- Create, read, update, and delete monitored API endpoints (MVP)
- Search, filtering, and pagination on the endpoint list (MVP)

**Monitoring**
- Scheduled health checks measuring availability, latency, and HTTP status code (MVP)
- Paginated monitoring history for each endpoint (MVP)

**Analytics**
- Dashboard summary with uptime percentage and average latency (MVP)
- Up and down endpoint counts (MVP)
- Recent failures list for quick incident review (MVP)

## Tech Stack
| Layer | Technology |
|---|---|
| Frontend | React, TypeScript, Tailwind CSS |
| Build tool | Vite |
| Backend | Node.js, NestJS, TypeScript |
| ORM | Prisma |
| Database | PostgreSQL |
| Authentication | JSON Web Tokens (JWT) |
| Scheduling | In-process scheduler inside the NestJS application |

## Architecture
The system is a modular monolith made up of two applications. The `client/` directory contains a React single-page application that communicates with the `server/` directory over a REST API. The NestJS server organizes its logic into feature modules and accesses PostgreSQL through Prisma. A scheduled monitoring engine runs inside the same NestJS process, executes checks against registered endpoints, and writes the results to the database. The dashboard reads those results through the same API.

```mermaid
flowchart LR
    U["User"] --> C["React SPA<br/>client/"]
    C -->|"REST + JWT"| API["NestJS API<br/>server/"]

    subgraph S["NestJS process"]
        API --> AUTH["Auth module"]
        API --> EP["Endpoints module"]
        API --> AN["Analytics module"]
        SCH["Scheduler"] --> ENG["Monitoring engine"]
    end

    AUTH --> PR["Prisma"]
    EP --> PR
    AN --> PR
    ENG --> PR
    PR --> DB[("PostgreSQL")]
    ENG -->|"HTTP check"| T["Monitored APIs"]
```

## Getting Started
### Prerequisites
- Node.js LTS (v20 or later)
- npm (bundled with Node.js)
- PostgreSQL 15 or later, running locally or reachable over the network

### Clone
```bash
git clone https://github.com/ahmedmedhat-se/api-monitoring-dashboard.git
cd api-monitoring-dashboard
```

### Environment Setup
Copy the example file and edit the values for your machine.

```bash
cp .env.example .env
```

| Variable | Description | Example |
|---|---|---|
| `DATABASE_URL` | PostgreSQL connection string used by Prisma | `postgresql://user:password@localhost:5432/api_monitor` |
| `JWT_SECRET` | Secret used to sign access tokens | A long random string |
| `JWT_EXPIRES_IN` | Access token lifetime | `1h` |
| `PORT` | Port the NestJS server listens on | `3000` |
| `MONITOR_INTERVAL_SECONDS` | Interval between scheduled check cycles | `60` |
| `VITE_API_URL` | Base URL of the API, read by the client | `http://localhost:3000` |

```env
DATABASE_URL="postgresql://user:password@localhost:5432/api_monitor"
JWT_SECRET="replace-with-a-long-random-string"
JWT_EXPIRES_IN="1h"
PORT=3000
MONITOR_INTERVAL_SECONDS=60
VITE_API_URL="http://localhost:3000"
```

### Database Setup
Create the database, then apply the Prisma migrations from the `server/` directory.
```bash
createdb api_monitor
cd server
npx prisma migrate dev
```

To load sample data, run the seed script defined in `server/prisma/`.
```bash
npx prisma db seed
```

### Install Dependencies
```bash
cd server && npm install
cd ../client && npm install
```

### Run
Start the server and the client in separate terminals.

```bash
# Terminal 1: API server (http://localhost:3000)
cd server
npm run start:dev
```

```bash
# Terminal 2: React client (http://localhost:5173)
cd client
npm run dev
```

Open `http://localhost:5173` in a browser, register an account, and add your first endpoint.

## Project Structure
```bash
api-monitoring-dashboard/
├── client/          # React + TypeScript + Tailwind CSS single-page app (Vite)
│   ├── src/         # Components, pages, hooks, and API client code
│   └── public/      # Static assets served as-is
├── server/          # NestJS API and monitoring engine
│   ├── src/         # Feature modules: auth, endpoints, monitoring, analytics
│   └── prisma/      # Schema, migrations, and seed script
├── docs/            # System design, architecture, API contract, and ADRs
├── .env.example     # Template listing all required environment variables
├── .gitignore       # Files and directories excluded from version control
└── README.md        # Project overview and setup guide
```

## Documentation
Detailed design material lives in the [`docs/`](docs/) directory.
- [Requirements](docs/requirements.md): functional and non-functional requirements and MVP scope
- [Architecture](docs/architecture.md): system design, module boundaries, and the monitoring engine
- [Database Design](docs/database-design.md): entities, relationships, and indexing decisions
- [API Contract](docs/api-contract.md): routes, request and response shapes, and error format
- [Security](docs/security.md): authentication flow, password handling, and threat considerations
- [Decisions Log](docs/decisions.md): architecture decision records (ADRs) with context and rationale

## Roadmap
The following items are planned after the MVP and are not yet implemented.
- Per-endpoint check interval configuration
- Alerting through email, Slack, and webhooks
- Team and organization accounts with role-based access control (RBAC)
- Public status pages
- Refresh tokens, email verification, and password reset

## License
This project was developed as university coursework. All rights reserved by the authors. No part may be reproduced or distributed without their written permission.