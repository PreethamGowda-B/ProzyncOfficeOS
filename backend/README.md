# OfficeOS backend

NestJS 10 API backed by PostgreSQL via Prisma. It contains domain modules for employee administration, project work, finance, CRM, approvals, communication and account management.

See the [project README](../README.md#local-development) for prerequisites, isolated database setup, environment variables and development instructions. Install from this directory with `npm ci`; the scripts in [`package.json`](package.json) include:

| Command | Purpose |
| --- | --- |
| `npm run db:generate` | Generate the Prisma client |
| `npm run db:migrate` | Generate/apply development migrations on a disposable database only |
| `npm run seed` | Populate an isolated development database using sample records |
| `npm run dev` | Start NestJS in watch mode |
| `npm run build` | Compile backend source |
| `npm run start:prod` | Start compiled application |

The actual schema lives at [`prisma/schema.prisma`](prisma/schema.prisma), and the API bootstrap is [`src/main.ts`](src/main.ts). Keep credentials in the environment, never in source or documentation. Provision explicit test credentials before using the seed; the seed is not a production bootstrap procedure.

The [architecture notes](ARCHITECTURE.md) are a broader design roadmap. Current implemented behavior and known limitations are distinguished in the root README. The invitation link is logged for development; email delivery has not been wired into that flow.

No automated backend test script is currently defined in the manifest.
