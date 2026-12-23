# domas

A dormitory management system built for European University of Lefke. Staff use it to run the dormitories, and students use it to apply, book rooms and follow their requests.

## What it covers

- **Rooms and stays:** room plan, room types, bookings, pre-reservations, check-in and check-out, transfers, guest stays
- **Student portal:** applications, room booking, payments overview, support tickets, messages, dorm certificates
- **Operations:** work orders, damages, inventory, access cards, announcements
- **Administration:** role-based permissions, audit logs, document templates, bulk import, backups
- **Live updates** over server-sent events
- Interface text in Turkish and English

## Architecture

A TypeScript monorepo using npm workspaces and Turborepo.

| Path | What it is |
|---|---|
| `apps/server` | NestJS API, organised by domain |
| `apps/client` | React admin app |
| `apps/client-student` | React student app |
| `packages/database` | Hand-written PostgreSQL schema, roles and triggers |
| `packages/ts-types` | Types shared by the server and both apps |
| `packages/ui`, `packages/client-core`, `packages/api-client` | Shared components and client code |

**Stack:** TypeScript, NestJS, React, PostgreSQL 16, S3-compatible storage (MinIO in development), Docker Compose.

### Design choices

- **SQL instead of an ORM.** The schema is written by hand, so the database protects its own data: exclusion constraints reject overlapping bookings, and triggers record every audited change.
- **Server-side sessions** stored in PostgreSQL, with passwords hashed using Argon2.
- **Shared types** mean an API change that breaks a client shows up at compile time.

## Run it locally

You need Node.js and Docker.

```bash
npm install
cp apps/server/.env.example apps/server/.env   # then fill in the values

docker compose up -d db minio
npm run db:setup --workspace=server
npm run db:seed --workspace=server             # optional sample data

docker compose up server client client-student
```

| Service | Address |
|---|---|
| Admin app | http://localhost:5174 |
| Student app | http://localhost:5173 |
| API | http://localhost:3000 |

The credentials in `docker-compose.yml` are for local development only.
