# Tasks

**Estimate:** Days - Medium

**Developer parallelism:** Yes, after the shared application and Docker
scaffold is complete, one developer can establish the REST/PostgreSQL
incident foundation while another establishes the GraphQL/MongoDB
postmortem foundation. Cross-database validation, integration tests, and
final browser flows require coordination.

## 1. Local Foundation

- [x] 1.1 Create the modular-monolith TypeScript application scaffold and
  verify it starts with the strict TypeScript build.
- [ ] 1.2 Add Docker Compose services and named volumes for PostgreSQL and
  MongoDB and verify both databases are reachable locally.
- [ ] 1.3 Add Prisma setup and migration tooling and verify a clean database
  can be migrated and reset with documented local commands.
- [ ] 1.4 Add the React/Vite client shell and verify the development build
  launches beside the backend.

## 2. REST and PostgreSQL Incident Foundation

- [ ] 2.1 Implement Prisma models and migrations for services and engineers
  and verify unit/integration tests cover create and lookup behavior.
- [ ] 2.2 Implement incident creation, assignment, severity, and status
  operations and verify REST integration tests cover valid and invalid data.
- [ ] 2.3 Add lifecycle history entries for incident status and severity
  changes and verify integration tests show both current state and history.
- [ ] 2.4 Add incident REST endpoints to the React workflow and verify
  Playwright covers the primary create, assign, and status-change flow.
- [ ] 2.5 Expose the narrow incident lookup used by the postmortem domain and
  verify it rejects unknown incident IDs in integration tests.

## 3. GraphQL and MongoDB Postmortems

- [ ] 3.1 Implement the postmortem MongoDB document model, incident ID index,
  and draft/published fields and verify document tests cover the canonical
  uniqueness rule.
- [ ] 3.2 Implement GraphQL create and update operations with PostgreSQL incident
  validation and verify integration tests cover existing and unknown incident
  IDs.
- [ ] 3.3 Implement publish behavior and last-write-wins updates and verify
  tests cover draft publication, timestamps, and repeated updates.
- [ ] 3.4 Implement observable best-effort retry state for MongoDB write failures
  and verify failure/retry tests return clear outcomes.
- [ ] 3.5 Add postmortem GraphQL workflows to the React client and verify
  Playwright covers draft creation, editing, and publication for existing
  incidents.

## 4. Integration Verification

- [ ] 4.1 Verify REST and GraphQL operations run together in Docker Compose
  and that incident state remains PostgreSQL-owned.
- [ ] 4.2 Run the focused unit, database integration, and Playwright suites
  and verify they pass for valid, invalid, and unavailable-database cases.
- [ ] 4.3 Document local startup, migration, reset, and backup/restore
  commands and verify the documented commands work on a clean local setup.
