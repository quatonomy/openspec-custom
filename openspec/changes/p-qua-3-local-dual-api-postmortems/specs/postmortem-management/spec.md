# Spec Delta

## Purpose

Manage one canonical, document-oriented postmortem per incident through GraphQL
and MongoDB while preserving PostgreSQL as the source of truth for incidents.

## ADDED Requirements

### Requirement: One canonical postmortem per incident
The system SHALL allow at most one postmortem document for an incident.

#### Scenario: First postmortem is created
- **WHEN** a draft postmortem is created for an incident with no postmortem
- **THEN** the system creates the canonical postmortem document

#### Scenario: Duplicate postmortem is created
- **WHEN** a draft postmortem is created for an incident that already has one
- **THEN** the system rejects the request
- **AND** directs the caller to update the existing document

### Requirement: Postmortem incident references are validated
The system SHALL validate a postmortem's incident ID against PostgreSQL before
creating or updating the MongoDB document.

#### Scenario: Existing incident is referenced
- **WHEN** a postmortem is created or updated with an incident ID that exists
- **THEN** the system accepts the operation

#### Scenario: Unknown incident is referenced
- **WHEN** a postmortem is created or updated with an incident ID that does not
  exist
- **THEN** the system rejects the operation
- **AND** does not create or update a postmortem document

### Requirement: Draft postmortems are available for active incidents
The system SHALL allow creating a draft for any existing incident regardless of
the incident's current operational status.

#### Scenario: Draft is created for an active incident
- **WHEN** a team member creates a draft for an existing active incident
- **THEN** the system creates the postmortem in draft state
- **AND** does not change the incident status or severity

### Requirement: Postmortems have draft and published states
The system SHALL support publishing a canonical postmortem draft.

#### Scenario: Draft is published
- **WHEN** a draft postmortem is published
- **THEN** the document becomes published
- **AND** records a publication timestamp

#### Scenario: Published postmortem is edited
- **WHEN** a published postmortem is updated
- **THEN** the system applies the update using last-write-wins behavior

### Requirement: Cross-database write failures are observable
The system SHALL record retry state when a validated postmortem write cannot
complete or complete synchronously.

#### Scenario: MongoDB write fails after validation
- **WHEN** a postmortem write passes incident validation but MongoDB is unavailable
- **THEN** the system reports the failure
- **AND** records or exposes retry state for a later attempt
