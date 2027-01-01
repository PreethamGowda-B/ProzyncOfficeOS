# Prozync OfficeOS

**Internal operations workspace for Prozync Innovations.**

[Hosted frontend](https://prozync-office-os.vercel.app/)

OfficeOS brings employee administration, project tracking and day-to-day company operations into a single web interface. It separates the Next.js frontend from a modular NestJS API backed by PostgreSQL through Prisma.

> **Project status:** Working application code and a hosted web entry point are present. This is an early internal-platform implementation, not a verified enterprise ERP release. Integrations, security boundaries and production acceptance remain to be validated.

## Features in the repository

| Domain | Implementation |
| --- | --- |
| People and access | Employees, departments, teams, invitation-based onboarding, roles and permission overrides |
| Engineering delivery | Projects, milestones, tasks, sprints, risks, daily updates and points |
| Business operations | Client records, CRM, finance, approval requests and recruitment |
| Communication | Announcements, notifications, meetings, chat API and Socket.IO gateway |
| Knowledge management | Knowledge-base articles and an assistant that summarizes stored work, matches policy text and formats project risk summaries |
| Development activity | GitHub repository records and webhook handling |
| Administration | Audit-log interceptor, role and permission guards |

The user interface includes dashboard, employee, project, task, CRM, finance, HR, recruitment, GitHub, knowledge-base and assistant pages. Presence of a page or module does not establish that every workflow or record type has complete production behavior.

## Architecture

```mermaid
flowchart LR
    U["Employee / Administrator"] --> W["Next.js App Router"]
    W -->|"HTTPS / REST"| A["NestJS API"]
    A --> G["JWT and role / permission guards"]
    G --> M["Domain controllers and services"]
    M --> P["Prisma ORM"]
    P --> D[("PostgreSQL")]
    A --> S["Socket.IO chat gateway"]
    E["GitHub webhook events"] --> A
```

- `backend/src/main.ts` configures validation, CORS and the global `/api` prefix.
- Domain modules combine controllers, services and authorization decorators/guards.
- Prisma models cover company, people, work, business, communication and audit records.
- The frontend API client sends bearer access tokens and supports refresh on unauthorized responses.

See [the backend architecture design notes](backend/ARCHITECTURE.md) for the broader roadmap. Those notes describe intended components and are not evidence that all planned integrations are delivered.

| Layer | Technologies |
| --- | --- |
| Frontend | Next.js 14, React 18, TypeScript, Tailwind CSS, Recharts, Framer Motion |
| API | NestJS 10, TypeScript, Express adapter, class-validator |
| Persistence | PostgreSQL, Prisma 5 |
| Authentication | Passport JWT, bcrypt, cookie-based refresh session |
| Real-time | Socket.IO |
| Dependency management | npm with separate frontend/backend lockfiles |

### Repository layout

```text
ProzyncOfficeOS/
  backend/
    prisma/          Database schema and development seed
    src/             NestJS domain modules, guards and API bootstrap
    ARCHITECTURE.md  Broader design and roadmap
    package.json
  frontend/
    app/             Next.js App Router pages
    components/      Shared layout and navigation
    lib/api.ts       HTTP client and token handling
    package.json
```

This is a two-application repository, not an npm workspace. Install and run each application from its own directory.

## Local development

### 1. Backend

Install Node.js compatible with NestJS 10 and Next.js 14 (Node.js 20 is a practical choice), npm and a local or disposable PostgreSQL database. Do not use the live business database for development.

```bash
git clone https://github.com/PreethamGowda-B/ProzyncOfficeOS.git
cd ProzyncOfficeOS/backend
npm ci
cp .env.example .env
```

Set the environment variables listed below, choosing your own development database and new, strong values for JWT and seed credentials. Ensure the backend process receives those environment variables; the Prisma CLI also reads the local environment file.

```bash
npm run db:generate
npm run db:migrate -- --name init
```

No migrations are currently tracked, so on a **new development database** the migration command can generate the initial migration. Review generated SQL; do not use the development migration command against production.

Optional seed for a **disposable database only**:

```bash
npm run seed
```

The seed populates a company, role, department, user and sample business records. Set an explicit seed administrator password; do not use repository defaults or expose test accounts on a reachable deployment.

With the environment loaded for the API process:

```bash
npm run dev
```

The backend defaults to [http://localhost:4000/api](http://localhost:4000/api). That URL is the API prefix, not necessarily a standalone health or documentation route.

### 2. Frontend

In a separate terminal from the repository root:

```bash
cd frontend
npm ci
cp .env.local.example .env.local
npm run dev
```

Set `NEXT_PUBLIC_API_URL` to the local API base URL including `/api`, and open [http://localhost:3000](http://localhost:3000). Use development-only credentials from your own seeded or provisioned account.

### Configuration

| Application | Environment variable | Purpose |
| --- | --- | --- |
| Backend | `DATABASE_URL` | PostgreSQL connection |
| Backend | `JWT_ACCESS_SECRET` | Token signing; use a strong generated secret |
| Backend | `WEB_APP_URL` | Frontend origin |
| Backend | `PORT` | API listener (defaults to 4000) |
| Backend | `SEED_SUPER_ADMIN_EMAIL`, `SEED_SUPER_ADMIN_PASSWORD` | Explicit local seed administrator values |
| Backend | `GITHUB_WEBHOOK_SECRET` | Configure and verify webhook authentication before enabling integration |
| Frontend | `NEXT_PUBLIC_API_URL` | Browser-accessible API base URL |

The webhook variable is referenced in the backend source; the existing example file does not list it. Never commit actual credentials or use development values in production.

## API and authentication

The API implements route families under `/api/auth`, `/api/employees`, `/api/projects`, `/api/tasks`, `/api/crm`, `/api/finance`, `/api/hr`, `/api/chat`, `/api/ai` and other domain controllers. The controller files are the current route contracts; no generated OpenAPI specification is checked in.

The authentication controller implements login, refresh, logout and invitations. Access tokens are carried as bearer tokens; the refresh token uses an HTTP-only cookie, and the frontend stores the access token in session storage. JWT strategy and guards load role-based permissions from Prisma, alongside per-user overrides. Authorization and company-record access must be tested at the server boundary; the existence of roles or a company ID in the schema alone is not proof of tenant isolation.

The invitation flow currently writes the generated link to the development API console instead of sending it through an email provider.

## Build and verification

```bash
# In backend/
npm run build

# In frontend/
npm run build
```

The backend provides `npm run start:prod` and the frontend provides `npm start` after their respective builds. Verify the generated build path and process environment before deployment.

No automated test scripts, tracked test files or GitHub Actions workflow were found in the current source tree. Builds and live authenticated workflows were not executed as part of this documentation-only review. Recommended acceptance coverage includes:

1. Login, session refresh, logout and permission enforcement.
2. Company- and role-scoped access to a project, employee and finance record.
3. Project/task creation, daily update and approval workflows.
4. Webhook identity verification, chat membership checks and file access restrictions.
5. Backup, restore and migration rehearsal on a disposable database.

## Deployment and remaining work

The hosted frontend is reachable; the repository does not contain a complete infrastructure deployment definition. Configure the public frontend's API URL, backend CORS and cookie behavior, database access, secrets and monitoring for the chosen environment. Review the documented build commands and add repeatable migrations before a release.

Current scope limitations:

- The assistant is a database-backed summary and matching implementation; an external LLM integration described by the broader design document is not established by the current service.
- Storage uses local file handling; verify persistent storage and authorization before relying on it for business documents.
- The email provider and several roadmap integrations are not completed or verified.
- Production security, backup/restore and end-to-end acceptance require a dedicated review.

## Related projects

- [SmartERP frontend](https://github.com/PreethamGowda-B/SmartERP-FrontEnd)
- [SmartERP backend](https://github.com/PreethamGowda-B/SmartERP-BackendEnd)
- [Prozync Innovations](https://prozync.in/)

No repository-wide license file is present. Public source visibility does not establish redistribution rights.
