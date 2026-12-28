# Design

## Context

Signal is a greenfield learning project. See `proposal.md` for the scope:
REST/PostgreSQL owns incident operations, while GraphQL/MongoDB owns
postmortems. The repository is currently a scaffold and has no implementation
patterns to preserve.

## Goals / Non-Goals

**Goals:**

- Separate operational incident behavior from document-oriented postmortems.
- Keep PostgreSQL authoritative for incident existence and lifecycle state.
- Demonstrate REST, GraphQL, Prisma, MongoDB, Docker Compose, and Playwright.
- Make cross-database write failures visible and retryable.
- Start simply enough to explain each layer to a TypeScript learner.

**Non-Goals:**

- Authentication or authorization beyond trusted local team access.
- Cloud deployment, Terraform, or managed database configuration.
- Incident deletion or automated cleanup of postmortems.
- GraphQL ownership of incident state.
- MongoDB ownership of incident status, severity, assignments, or history.

## Decisions

### Modular-monolith domain boundaries

Use separate incident and postmortem domain modules inside one application
process. The incident module owns PostgreSQL/Prisma models and application
operations. The postmortem module owns MongoDB documents and GraphQL resolvers.

Alternative: separate REST and GraphQL services. Rejected for the MVP because
it adds deployment, network, and operational complexity without a functional
requirement.

### PostgreSQL remains authoritative

PostgreSQL owns incident identity and lifecycle state. MongoDB postmortems
store an incident ID only and never duplicate operational fields.

Alternative: store a snapshot of incident state in each postmortem. Rejected
because it can drift and creates a second source of truth.

### Incident validation at the application boundary

Before a postmortem create or update reaches MongoDB, the postmortem module
calls a narrow incident lookup interface implemented through Prisma.
The lookup confirms that the incident exists. This coupling is intentionally
small and testable.

Alternative: store opaque incident IDs. Rejected because it permits orphaned
postmortem documents.

### One canonical postmortem document

Use a unique incident ID in MongoDB and treat one document as the canonical
postmortem. A create operation rejects when a document already exists; updates
target the existing document.

Alternative: allow multiple documents. Rejected for MVP simplicity and
because no multiple-review workflow is in scope.

### Draft and publish lifecycle

The document has `draft` and `published` states. Draft creation is independent
of incident status. Publishing changes only the postmortem state and timestamp;
it does not change incident status or severity.

Alternative: require resolved incidents before creating drafts. Rejected
because it prevents useful draft work during the incident lifecycle.

### Local persistence

Use PostgreSQL and MongoDB containers in Docker Compose. PostgreSQL uses Prisma
migrations and MongoDB uses a small document index strategy. Docker named
volumes preserve local data across restarts.

Alternative: SQLite for persistence. Rejected for the proposal because it
would not demonstrate PostgreSQL explicitly and would diverge from the intended
Cloud SQL target.

### Phased API rollout

Implement and test REST/PostgreSQL first. After that foundation is stable,
add GraphQL/MongoDB and the cross-database incident lookup. Docker Compose
brings both databases up together for the combined local application.

Alternative: implement both surfaces in parallel. Rejected because it makes
failures harder to isolate and weakens the learning sequence.

### Concurrency and write failures

Postmortem updates use last-write-wins behavior; the MVP does not require
optimistic version checks or single-editor locking.

For a MongoDB write that fails after PostgreSQL validation, the application
returns the failure and records retry state in an application-owned outbox or
retry record. A later attempt may retry the failed write. This is best-effort,
not transactional two-database consistency.

Alternative: transactional coordination across PostgreSQL and MongoDB.
Rejected as unnecessary infrastructure for the local MVP.

## Risks / Trade-offs

- [Cross-database consistency] -> Validate incident IDs synchronously and keep
  retry state visible for MongoDB write failures.
- [Orphaned documents after incident removal] -> Incident deletion is excluded
  from the MVP, and future deletion work must define an explicit cleanup policy.
- [Last-write-wins loss] -> Acceptable for the local MVP; document updates
  may overwrite concurrent edits.
- [Docker dependency] -> Docker Compose provides reproducible local setup at
  the cost of a Docker installation requirement.
- [Dual persistence complexity] -> Keep domain boundaries explicit and test
  cross-boundary behavior at integration level.
- [No authentication] -> Local-only trusted-team use is an MVP constraint, not
  a production security model.

## Migration Plan

1. Create the modular-monolith application scaffold and local Docker Compose
   services.
2. Add PostgreSQL/Prisma migrations and REST incident operations.
3. Add integration and browser tests for the REST workflow.
4. Add MongoDB and GraphQL postmortem operations.
5. Add incident validation, retry state, and cross-stack integration tests.
6. Run migrations and seed data only through repeatable local development
   commands.

Rollback the local MVP by stopping containers, restoring Docker volumes, or
recreating local databases from migrations and seeds. No cloud migration or
blue/green rollout is included.
