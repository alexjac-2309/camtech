# CamTech Development Plan

## Context

A manufacturing company with 12 CNC machines needs a tablet-based production tracking system. Currently there is no digital tracking — the CEO wants workers to log part production data on tablets mounted at each machine. Engineers prepare part definitions and assign work to machines; workers fill out log reports as they produce parts; management gets real-time visibility into production.

---

## Tech Stack

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| Frontend | **Next.js 15 (App Router)** | Full-stack React framework, SSR for fast tablet loads |
| UI Components | **Tailwind CSS + shadcn/ui** | Industrial-grade, customizable, touch-friendly components |
| Backend API | **tRPC** | End-to-end type safety, no API schema drift |
| Database | **PostgreSQL 16** | Robust relational DB for manufacturing data |
| ORM | **Prisma** | Type-safe queries, easy migrations |
| Auth | **Session-based (cookies + Redis)** | Secure, simple, supports PIN login for tablets |
| File Storage | **MinIO** (on-prem S3-compatible) | Part drawing storage on local network |
| Real-time | **Server-Sent Events** | Live dashboard updates (lighter than WebSockets) |
| Offline | **Service Workers + IndexedDB** | Tablet reliability on spotty shop-floor WiFi |
| Deployment | **Docker Compose on-premise** | Data stays on-site, low latency for tablets |

---

## Database Schema (Key Entities)

```
User (id, name, email, pin, role[ADMIN|ENGINEER|OPERATOR], isActive)
  |
Machine (id, name, code[CNC-01..CNC-12], status[IDLE|ACTIVE|MAINTENANCE|OFFLINE])
  |
MachineSession (id, userId, machineId, startedAt, endedAt)
  |
Part (id, partNumber, drawingNumber, description, plannedExecutionMin, drawings[])
  |
WorkOrder (id, partId, machineId, assignedById, status[PENDING|IN_PROGRESS|COMPLETED|CANCELLED], priority, quantity)
  |
LogReport (id, workOrderId[1:1], operatorId)
  ├── Auto-populated: partNumber, drawingNumber, date, machineId, operatorName
  ├── Mandatory worker fields: machinePreparationMin, realExecutionMin,
  │   controlDoneById, notes, wasteCount, toolWear[GOOD|WORN|REPLACE_SOON|REPLACE_NOW]
  └── Status: DRAFT → IN_PROGRESS → SUBMITTED → REVIEWED
```

**Key design: 1:1 WorkOrder-to-LogReport.** When an engineer assigns a part to a machine, both records are created atomically. Log reports are historical documents — `partNumber` and `drawingNumber` are denormalized so they survive future part edits.

---

## Development Phases

### Phase 1: Foundation (Weeks 1-3)

- Project scaffolding (Next.js, Prisma, tRPC, Tailwind, Docker)
- Database schema + initial migration + seed data (12 machines, test users)
- Auth system: password login (engineer/admin) + PIN pad login (operators)
- Role-based access control middleware
- User & Machine management CRUD (admin views)
- Layout shells for all three role interfaces

### Phase 2: Engineer Workflow (Weeks 4-6)

- Part definition CRUD (create, edit, list, archive, search)
- File upload for part drawings (MinIO presigned URLs)
- Drawing viewer component (PDF/image preview)
- Work order creation with machine assignment + auto LogReport generation
- Work order list with filtering and status management

### Phase 3: Operator Tablet Interface (Weeks 7-10)

- Tablet-optimized layout (64px touch targets, minimal scrolling)
- PIN-based login with machine association
- "My Assigned Work" queue per machine
- Log report form: sectioned layout, auto-populated fields, drawing viewer
- Built-in timer widget (start/stop for prep and execution time)
- Tool wear visual selector, waste +/- stepper, QC pass/fail selector
- Form auto-save (draft persistence every 30 seconds)
- Submission flow with validation + confirmation

### Phase 4: Dashboard & Analytics (Weeks 11-13)

- Admin dashboard: 12-machine status grid with real-time updates (SSE)
- KPIs: parts/day, waste rate, machine utilization, planned vs actual time
- Log report review list with filtering
- PDF export of log reports
- Per-machine and per-worker analytics

### Phase 5: i18n & Polish (Weeks 14-15)

- Internationalization (Serbian + English) built into all UI from Phase 1 onward
- Language switcher on login screen and in-app
- PWA manifest + install prompt for tablets (kiosk mode setup)
- Accessibility audit (touch targets, contrast ratios)
- Basic offline form auto-save (localStorage fallback, not full offline-first)

### Phase 6: Testing & Deployment (Weeks 16-18)

- Unit tests (services), integration tests (tRPC), E2E tests (Playwright)
- Docker Compose production setup + automated backups
- User training documentation
- **Week 19: Go-live** with on-site support

---

## Deployment Architecture

```
[Shop Floor WiFi]
  ├── Tablet 1 (CNC-01)  ──┐
  ├── Tablet 2 (CNC-02)  ──┤
  ├── ...                   ├──→ [On-Premise Server]
  ├── Tablet 12 (CNC-12) ──┤       ├── Docker: Next.js App
  ├── Engineer Workstation ─┤       ├── Docker: PostgreSQL
  └── Admin Workstation ────┘       ├── Docker: Redis
                                    ├── Docker: MinIO
                                    └── Docker: Caddy (reverse proxy)
```

Tablets run as PWA in kiosk mode. Each tablet URL encodes its machine: `https://camtech.local/tablet-login?machine=cnc-01`

---

## Key Risks & Mitigations

| Risk | Mitigation |
|------|-----------|
| WiFi drops on shop floor | WiFi is solid; basic localStorage auto-save as fallback |
| Gloved/dirty hands on tablets | 64px touch targets, large PIN pad, stepper buttons, no keyboard typing |
| Data loss | Auto-save drafts, PostgreSQL backups every 6h, audit logging |
| PIN brute-force | Rate limit (5 attempts = 15min lockout), bcrypt hashing |
| Large CAD files | Engineers export to PDF for operator viewing; 50MB upload limit |

---

## UI Screen Inventory

| ID | Screen | Role | HTML Mockup |
|----|--------|------|-------------|
| UI-001 | Login Screen | All | `ui-mockups/01-login.html` (future) |
| UI-002 | Tablet PIN Login | Worker | `ui-mockups/02-tablet-login.html` |
| UI-003 | Engineer Dashboard | Engineer | (future) |
| UI-004 | Part List | Engineer | (future) |
| UI-005 | Part Form | Engineer | `ui-mockups/05-part-form.html` |
| UI-006 | Machine List | Engineer | (future) |
| UI-007 | Work Order Form | Engineer | `ui-mockups/07-work-order-form.html` |
| UI-008 | Engineer Reports | Engineer | (future) |
| UI-009 | Assigned Parts Queue | Worker | `ui-mockups/09-assigned-parts.html` |
| UI-010 | Log Report Form | Worker | `ui-mockups/10-log-report-form.html` |
| UI-011 | Log Submission Success | Worker | (included in 10-log-report-form.html) |
| UI-012 | Admin Dashboard | Admin | `ui-mockups/12-admin-dashboard.html` |
| UI-013 | Live Machine Grid | Admin | (included in 12-admin-dashboard.html) |
| UI-014 | Reports & Analytics | Admin | (future) |
| UI-015 | Alert Queue | Admin | (included in 12-admin-dashboard.html) |
| UI-016 | User/Machine Management | Admin | (future) |

---

## Design System

### Aesthetic: Industrial Utilitarian

**Colors:**
- Background: `#0F1419` (near-black)
- Surface: `#1A2332` (card backgrounds)
- Border: `#2D3F50` (subtle edges)
- Text Primary: `#E8EAED` (high contrast white)
- Text Secondary: `#8B9DAF`
- Accent Blue: `#3B82F6` (active states, links)
- Success Green: `#10B981` (machine active, QC pass)
- Warning Amber: `#F59E0B` (tool wear, deviations)
- Danger Red: `#EF4444` (errors, high waste, replace tool)
- Idle Gray: `#6B7280` (machine idle)

**Typography:**
- Headers: JetBrains Mono (monospace, industrial feel)
- Body: IBM Plex Sans (clean, engineered readability)
- Numbers/Data: JetBrains Mono (aligned digits for data tables)

**Touch Targets:**
- Minimum: 48px (secondary actions)
- Primary actions: 64px (PIN pad, START/STOP, SUBMIT)
- Designed for gloved/dirty hands in shop floor environment
