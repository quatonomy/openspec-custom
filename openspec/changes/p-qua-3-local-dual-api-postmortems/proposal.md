# Proposal

## Why

Signal needs a small, understandable local foundation that demonstrates both
REST/PostgreSQL and GraphQL/MongoDB without duplicating incident state. The
MVP should also give the Mongo side a clear purpose: canonical postmortem
documents associated with PostgreSQL-owned incidents.

## What Changes

- Establish a modular-monolith foundation for the Signal application.
- Add REST operations backed by Prisma and PostgreSQL for services,
  engineers, incidents, assignments, severity, status, and lifecycle history.
- Add GraphQL operations backed by MongoDB for one canonical postmortem per
  incident.
- Allow drafts for incidents in any existing state.
- Publish drafts without changing the incident's operational state.
- Validate postmortem incident references against PostgreSQL before MongoDB
  writes.
- Run PostgreSQL and MongoDB locally with Docker Compose, with REST
  implemented before GraphQL/MongoDB in the phased rollout.
- Record a best-effort retry state for writes that cannot complete after
  incident validation.
- Use last-write-wins concurrency for postmortem updates.

## Capabilities

### New Capabilities

- `incident-management`: REST-managed services, engineers, incidents,
  assignments, severity, status, and lifecycle history.
- `postmortem-management`: GraphQL-managed canonical postmortem documents,
  drafts, publishing, and validation of their PostgreSQL incident references.

### Modified Capabilities

- None.

## Impact

- Target project: `src/signal`.
- Frontend: React with Vite, gaining incident and postmortem workflows.
- Backend: modular TypeScript/Node.js application exposing Express REST and
  GraphQL surfaces while keeping business logic separate from HTTP concerns.
- Data: Prisma/PostgreSQL remains authoritative for operational incident data;
  MongoDB owns postmortem documents and references incidents only by ID.
- Local infrastructure: Docker Compose provides PostgreSQL and MongoDB.
- Testing: focused unit and integration tests cover both database/API stacks,
  with Playwright covering key end-to-end workflows.
- Security: the local MVP assumes no authentication and trusted team access.
- Operations: Docker volumes provide the initial backup/recovery posture;
  incident lifecycle timestamps and postmortem draft/published timestamps
  provide basic audit context.
