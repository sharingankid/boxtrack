<div align="center">

# BoxTrack

**Prépare. Publie. Affiche.**

Web application for **CrossFit LAB** (Toulouse): coaches build the day's session in a few minutes, and the gym TV shows it on its own.

[![Live app](https://img.shields.io/badge/live-boxtrack--ten.vercel.app-FF792F?style=for-the-badge&logo=vercel&logoColor=white)](https://boxtrack-ten.vercel.app)

![NodeJS](https://img.shields.io/badge/node.js-%236DA55F.svg?style=for-the-badge&logo=node.js&logoColor=white)
![Express.js](https://img.shields.io/badge/express.js-%23404d59.svg?style=for-the-badge&logo=express&logoColor=%2361DAFB)
![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB)
![Vite](https://img.shields.io/badge/vite-%23646CFF.svg?style=for-the-badge&logo=vite&logoColor=white)
![Postgres](https://img.shields.io/badge/postgres-%23316192.svg?style=for-the-badge&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-%233ECF8E.svg?style=for-the-badge&logo=supabase&logoColor=white)
![Vercel](https://img.shields.io/badge/vercel-%23000000.svg?style=for-the-badge&logo=vercel&logoColor=white)
![Jest](https://img.shields.io/badge/jest-%23C21325.svg?style=for-the-badge&logo=jest&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/github%20actions-%232671E5.svg?style=for-the-badge&logo=githubactions&logoColor=white)

Holberton School Toulouse portfolio project, cohort C29<br>
**Kevin Rigal** (back-end) · **Panaki Gillot** (front-end)

</div>

---

## Table of contents

- [Features](#features)
- [Tech stack](#tech-stack)
- [Architecture](#architecture)
- [Repository layout](#repository-layout)
- [Getting started](#getting-started)
- [API overview](#api-overview)
- [Security](#security)
- [Testing and CI](#testing-and-ci)
- [Deployment](#deployment)
- [Documentation](#documentation)
- [Project status](#project-status)
- [Team and workflow](#team-and-workflow)

## Features

**Core (delivered)**

- **Coach area** behind a login (`owner`, `coach` and `staff` roles): weekly planning, current and next session, past sessions with search.
- **Session editor**: create, edit, duplicate and delete a session with its three phases. Warm-Up (general and specific), Skill or Strength block, and the WOD in one of 6 formats: AMRAP, For Time, EMOM, Tabata, Chipper, Strength.
- **Live TV preview** in the editor, with a full-screen check at the exact 1920 x 1080 layout of the gym TV.
- **Real schedules**: several sessions per day are allowed, each with a `start_time` and an `end_time`.
- **`/screen` TV view**: large type, no navigation, no scrolling, clock, current or next session of the day and slot progress. It refreshes every 30 seconds and keeps the last data on screen during a network outage.
- **`/home` landing page** presenting the project.
- Mobile-friendly coach area, plus loading, empty and error states.

**Optional tier (API built and tested, no interface yet)**

Athletes, scores (RX / Scaled / Modified) and leaderboard per WOD, announcements, QR codes.

## Tech stack

<p align="center">
  <img src="https://raw.githubusercontent.com/LelouchFR/skill-icons/HEAD/assets/javascript.svg" width="48" alt="JavaScript" title="JavaScript">
  <img src="https://raw.githubusercontent.com/LelouchFR/skill-icons/HEAD/assets/nodejs-dark.svg" width="48" alt="Node.js" title="Node.js">
  <img src="https://raw.githubusercontent.com/LelouchFR/skill-icons/HEAD/assets/expressjs-dark.svg" width="48" alt="Express" title="Express">
  <img src="https://raw.githubusercontent.com/LelouchFR/skill-icons/HEAD/assets/react-dark.svg" width="48" alt="React" title="React">
  <img src="https://raw.githubusercontent.com/LelouchFR/skill-icons/HEAD/assets/reactrouter-dark.svg" width="48" alt="React Router" title="React Router">
  <img src="https://raw.githubusercontent.com/LelouchFR/skill-icons/HEAD/assets/vite-dark.svg" width="48" alt="Vite" title="Vite">
  <img src="https://raw.githubusercontent.com/LelouchFR/skill-icons/HEAD/assets/postgresql-dark.svg" width="48" alt="PostgreSQL" title="PostgreSQL">
  <img src="https://raw.githubusercontent.com/LelouchFR/skill-icons/HEAD/assets/supabase-dark.svg" width="48" alt="Supabase" title="Supabase">
  <img src="https://raw.githubusercontent.com/LelouchFR/skill-icons/HEAD/assets/vercel-dark.svg" width="48" alt="Vercel" title="Vercel">
  <br>
  <img src="https://raw.githubusercontent.com/LelouchFR/skill-icons/HEAD/assets/jest.svg" width="48" alt="Jest" title="Jest">
  <img src="https://raw.githubusercontent.com/LelouchFR/skill-icons/HEAD/assets/playwright-dark.svg" width="48" alt="Playwright" title="Playwright">
  <img src="https://raw.githubusercontent.com/LelouchFR/skill-icons/HEAD/assets/postman.svg" width="48" alt="Postman" title="Postman">
  <img src="https://raw.githubusercontent.com/LelouchFR/skill-icons/HEAD/assets/eslint-dark.svg" width="48" alt="ESLint" title="ESLint">
  <img src="https://raw.githubusercontent.com/LelouchFR/skill-icons/HEAD/assets/prettier-dark.svg" width="48" alt="Prettier" title="Prettier">
  <img src="https://raw.githubusercontent.com/LelouchFR/skill-icons/HEAD/assets/githubactions-dark.svg" width="48" alt="GitHub Actions" title="GitHub Actions">
  <img src="https://raw.githubusercontent.com/LelouchFR/skill-icons/HEAD/assets/docker-dark.svg" width="48" alt="Docker" title="Docker">
  <img src="https://raw.githubusercontent.com/LelouchFR/skill-icons/HEAD/assets/git-dark.svg" width="48" alt="Git" title="Git">
</p>

| | Layer | Technology | Why |
|:-:|---|---|---|
| <img height="28" src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/refs/heads/main/icons/react.png" alt="React" title="React"> | Front-end | React 19, Vite 7, React Router 7 | Single-page app decoupled from the API, so `/screen` can poll a light endpoint without reloading |
| <img height="28" src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/refs/heads/main/icons/node_js.png" alt="Node.js" title="Node.js"> | API | Node.js 18+, Express 4 | Same language as the front-end, small and well documented framework |
| <img height="28" src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/refs/heads/main/icons/postgresql.png" alt="PostgreSQL" title="PostgreSQL"> | Database | PostgreSQL, `pg` driver, parameterized SQL (no ORM) | The data is relational (session, phases, ordered movements); native SQL keeps queries and transactions explicit |
| <img height="28" src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/refs/heads/main/icons/rest.png" alt="REST" title="REST"> | Security | bcrypt, random session tokens hashed with SHA-256, helmet, CORS, express-rate-limit | Sessions stored in the database can be revoked at once, unlike JWTs |
| <img height="28" src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/refs/heads/main/icons/jest.png" alt="Jest" title="Jest"> | Quality | Jest, Supertest, Postman / Newman, Playwright, ESLint, Prettier | Unit, integration, API contract and browser tests |
| <img height="28" src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/refs/heads/main/icons/docker.png" alt="Docker" title="Docker"> | Local dev | Docker (optional) | One command for a local PostgreSQL 16 |
| <img height="28" src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/refs/heads/main/icons/vercel.png" alt="Vercel" title="Vercel"> | Hosting | Vercel (Services mode) + <img height="28" src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/refs/heads/main/icons/supabase.png" alt="Supabase" title="Supabase"> Supabase PostgreSQL | One project and one URL for the front-end and the API, CI on GitHub Actions |

## Architecture

Three tiers: a React single-page app, a REST API, and a PostgreSQL database.

```mermaid
flowchart LR
    subgraph Client["Browser / gym TV"]
        SPA["React SPA<br/>/home, /login, /coach, /screen"]
    end
    subgraph Vercel["Vercel"]
        FE["Frontend service<br/>(static Vite build)"]
        API["Backend service<br/>Express REST API"]
    end
    DB[("Supabase<br/>PostgreSQL")]

    SPA -->|"/*"| FE
    SPA -->|"/api/*"| API
    API -->|"pg, SQL"| DB
```

The API follows a layered structure so that each layer can be tested on its own:

```
routes  ->  controllers  ->  services  ->  models  ->  PostgreSQL
              (HTTP)        (business rules)  (SQL)
middlewares: auth, rate limiter, central error handler
```

- Writing a session touches several tables (`wods`, `skill_strength_blocks`, `wod_blocks`, `movements`), so it runs in a single transaction (`BEGIN` / `COMMIT` / `ROLLBACK`): a session is never half written.
- "Today" and "now" are computed in the **Europe/Paris** timezone, not UTC, so the TV never shows the previous day's session at night.
- Every error uses the same JSON shape: `{ "error": { "code": "...", "message": "..." } }`.

## Repository layout

```
boxtrack/
├── backend/          Express REST API
│   ├── src/          routes, controllers, services, models, middlewares
│   ├── db/           schema.sql, seed.sql, migrations/
│   ├── scripts/      dbSetup.js, createUser.js
│   ├── tests/        unit tests and tests/integration/
│   └── API_CONTRACT.md
├── frontend/         React + Vite single-page app
│   ├── src/
│   └── tests/        node:test units and Playwright end-to-end tests
├── docs/             idea, charter, technical documentation, sprints, testing, Postman
├── .github/workflows/backend.yml
└── vercel.json       deployment config (two services, one URL)
```

## Getting started

**Requirements:** Node.js 18+ for the API (Node.js 22+ for the front-end) and PostgreSQL 14+, or Docker.

### 1. Database

No local PostgreSQL? Start one with Docker:

```bash
docker run -d --name boxtrack-pg \
  -e POSTGRES_USER=boxtrack -e POSTGRES_PASSWORD=boxtrack -e POSTGRES_DB=boxtrack \
  -p 5432:5432 postgres:16-alpine
```

### 2. API

```bash
cd backend
npm install
cp .env.example .env          # set DATABASE_URL
npm run db:setup -- --seed    # schema + demo coach + sample sessions
npm run dev                   # http://localhost:3000/api
```

`npm run db:setup` without `--seed` creates the schema only, which is what production uses. The demo coach credentials are in [backend/README.md](backend/README.md). Never load the seed on a production database. To create a real account:

```bash
npm run user:create -- --email coach@example.com --role coach
```

### 3. Front-end

```bash
cd frontend
npm ci
cp .env.example .env          # VITE_DATA_MODE=api, VITE_API_BASE_URL=http://localhost:3000/api
npm run dev                   # http://localhost:5173
```

Set `VITE_DATA_MODE=demo` to preview the interface without the API. This mode uses sample data and is clearly labelled; it is not real authentication.

> The root `dev.sh` script still targets an older folder layout. Use the commands above.

### Environment variables

| Variable | Where | Purpose |
|---|---|---|
| `DATABASE_URL` | backend | PostgreSQL connection string |
| `PORT` | backend | API port (default 3000) |
| `DATABASE_SSL` | backend | `true` for a hosted database that requires TLS |
| `FRONTEND_URL` | backend | Allowed front-end origin(s) for CORS. Unset means any origin (development only) |
| `TRUST_PROXY` | backend | Proxy hops in front of the API (`1` on Vercel), so the rate limiter sees real client IPs |
| `VITE_DATA_MODE` | frontend | `api` (default) or `demo` |
| `VITE_API_BASE_URL` | frontend | API base URL (`/api` in production) |

## API overview

All routes are prefixed with `/api`. Full request and response shapes are in [backend/API_CONTRACT.md](backend/API_CONTRACT.md).

| Method | Route | Access | Description |
|---|---|---|---|
| POST | `/auth/login` | public, rate limited | Log in, returns a Bearer token |
| POST | `/auth/logout` | coach | Revoke the current token |
| GET | `/wods/today` | public | Sessions of the day (Europe/Paris) |
| GET | `/wods/tv-now` | public | Current, next and remaining session for the TV |
| GET | `/wods` | public | Session list, filterable by date |
| GET | `/wods/:id` | public | Session detail |
| POST | `/admin/wods` | coach | Create a session |
| PUT | `/admin/wods/:id` | coach | Update a session |
| DELETE | `/admin/wods/:id` | coach | Delete a session |
| POST | `/admin/wods/:id/duplicate` | coach | Duplicate a session |

Optional tier: `GET /wods/:id/leaderboard`, `POST /admin/wods/:id/scores`, `DELETE /admin/scores/:id`, `/admin/athletes`, `/announcements` and `/admin/announcements`, `/qrcodes` and `/admin/qrcodes`.

## Security

- Passwords hashed with **bcrypt**; a dummy bcrypt comparison runs for unknown emails, so response time does not reveal which accounts exist.
- Login tokens are 32 random bytes, stored **only as SHA-256 hashes**, valid 7 days and revoked on logout.
- Every `/api/admin/*` route requires a valid Bearer token (`401 UNAUTHENTICATED` otherwise).
- Login limited to **10 attempts per 15 minutes** per IP (`429`).
- `helmet` security headers, CORS restricted through `FRONTEND_URL`, JSON bodies limited to 100 KB.
- Parameterized SQL everywhere, plus database constraints: allowed roles and WOD formats, `end_time > start_time`, unique `(session_date, start_time)`, cascading foreign keys.
- No secrets in the repository: `.env` files are ignored and `.env.example` files are provided.

## Testing and CI

| Suite | Tools | Result |
|---|---|---|
| Unit | Jest | 56 / 56 |
| Integration | Jest + Supertest on a real PostgreSQL 16 | 58 / 58 |
| API contract | Postman collection run with Newman | 60 / 60 assertions |
| Front-end | `node:test` and Playwright (login, planning, editor, TV at 1920 x 1080) | see `frontend/tests` |

Results and logs are in [docs/testing/](docs/testing/README.md).

```bash
# back-end
cd backend
npm run lint && npm run format:check
npm test                    # unit tests
npm run test:integration    # needs a test database in .env.test

# front-end
cd frontend
npm run lint && npm test && npm run build
npx playwright install chromium && npm run test:e2e
```

GitHub Actions ([backend.yml](.github/workflows/backend.yml)) runs lint, format check, unit tests and integration tests against a PostgreSQL 16 service on every push to `backend/`.

## Deployment

Production runs on **Vercel** in Services mode, with the database on **Supabase**. The root [vercel.json](vercel.json) declares two services behind one URL:

- `/api/*` goes to the Express back-end;
- everything else goes to the Vite front-end, with a rewrite to `index.html` so that `/screen` and `/coach` open directly (without it, Vercel answers 404).

Production settings: `DATABASE_URL` points to the Supabase **transaction pooler** (port 6543), with `DATABASE_SSL=true`, `TRUST_PROXY=1`, `VITE_DATA_MODE=api` and `VITE_API_BASE_URL=/api`. Only the root `vercel.json` is read.

## Documentation

- [01 - Idea development](docs/01-idea-development.md): team, roles, stakeholders, brainstorming, MVP decision
- [02 - Project charter](docs/02-project-charter.md): objectives, scope, MoSCoW, plan and timeline
- [03 - Technical documentation](docs/03-technical-documentation.md): architecture, data model, API, design decisions, SCM and QA
- [Sprint reviews](docs/sprints/sprint-reviews.md), [retrospectives](docs/sprints/retrospectives.md), [bug tracking](docs/sprints/bug-tracking.md)
- [Testing evidence](docs/testing/README.md) and [Postman collection](docs/postman/BoxTrack.postman_collection.json)
- [Back-end guide](backend/README.md) and [front-end guide](frontend/README.md)

## Project status

| Sprint | Period | Outcome |
|---|---|---|
| 1 | September | Scoping: charter, MoSCoW, technical documentation, data model |
| 2 | Early October | First end-to-end Core: authentication, session CRUD, first front-end, Postman |
| 3 | Mid-October | Teacher review fixes (Paris timezone, 400 instead of 500), optional tier API, coach area and TV on the API |
| 4 | Late October | Quality: CI, unit and integration tests, Postman |
| Release | 1 November 2026 | Production on Vercel + Supabase |

**Known limitations**

- No public session page for athletes yet: it is built on a separate branch and still to be validated.
- The optional tier has an API but no interface.
- Only the exact same `(session_date, start_time)` is rejected; partially overlapping slots are not detected.
- CI covers the back-end only.

**Next steps:** public session page for athletes, interfaces for the optional tier, WebSockets instead of 30-second polling.

## Team and workflow

| Member | Role |
|---|---|
| Kevin Rigal | Back-end: API, database, authentication, tests, CI, deployment |
| Panaki Gillot | Front-end: coach area, `/screen` TV view, Playwright tests, Postman collection |

Work happens on feature branches and reaches `main` through a reviewed Pull Request. Never push directly to `main`.
