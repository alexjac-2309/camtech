# CamTech — CNC Production Tracking System

A tablet-based production tracking application for a manufacturing facility with 12 CNC machines. Workers log part production data on tablets mounted at each machine; engineers manage part definitions and assign work; management gets real-time visibility into production.

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | Next.js 15 (App Router) |
| UI | Tailwind CSS + shadcn/ui |
| API | tRPC |
| Database | PostgreSQL 16 |
| ORM | Prisma |
| Auth | Session-based (cookies + Redis) |
| File Storage | MinIO (on-prem S3-compatible) |
| Real-time | Server-Sent Events |
| Deployment | Docker Compose (on-premise) |

## User Roles

- **Admin/CEO** — Real-time dashboard, reports, alerts, user/machine management
- **Engineer** — Part definitions, work order assignment, analytics
- **Operator** — PIN-based tablet login, log report form with timers, QC, waste/tool tracking

## Project Structure

```
camtech/
├── ui-mockups/           # Interactive HTML prototypes (open in browser)
│   ├── 02-tablet-login.html
│   ├── 05-part-form.html
│   ├── 07-work-order-form.html
│   ├── 09-assigned-parts.html
│   ├── 10-log-report-form.html
│   └── 12-admin-dashboard.html
├── docs/
│   ├── flowcharts/       # Mermaid.js process flowcharts
│   │   ├── main-process-flow.md
│   │   ├── worker-log-report-flow.md
│   │   └── data-flow-diagram.md
│   └── development-plan.md
└── README.md
```

## UI Mockups

Open any HTML file in `ui-mockups/` directly in a browser. They are self-contained with inline CSS/JS. The industrial dark theme is optimized for:

- **Tablet screens** (1024x768): Login, assigned parts, log report form
- **Desktop screens** (1440px+): Part form, work order form, admin dashboard

Features: EN/SR language toggle, working timers, form validation, simulated workflows.

## Development Phases

1. **Foundation** — Scaffolding, DB schema, auth, RBAC, layout shells
2. **Engineer Workflow** — Part CRUD, drawing upload, work order creation
3. **Operator Tablet Interface** — PIN login, work queue, log report form with timers
4. **Dashboard & Analytics** — Real-time machine grid, KPIs, reports, PDF export
5. **i18n & Polish** — Serbian + English, PWA manifest, accessibility
6. **Testing & Deployment** — Unit/integration/E2E tests, Docker Compose, go-live

See [docs/development-plan.md](docs/development-plan.md) for the full plan.

## Deployment

On-premise Docker Compose stack:
- Next.js app, PostgreSQL, Redis, MinIO, Caddy (reverse proxy)
- Tablets run as PWA in kiosk mode
- Each tablet URL encodes its machine: `https://camtech.local/tablet-login?machine=cnc-01`
