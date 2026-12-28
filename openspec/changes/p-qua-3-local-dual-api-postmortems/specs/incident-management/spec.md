# Spec Delta

## Purpose

Manage operational incident data, including services, engineers, assignments,
severity, status, and lifecycle history through the REST/PostgreSQL stack.

## ADDED Requirements

### Requirement: Incident records are PostgreSQL-backed
The system SHALL manage incidents and their operational state in PostgreSQL
through REST endpoints.

#### Scenario: Incident is created
- **WHEN** a valid incident request is submitted
- **THEN** the system creates the incident in PostgreSQL
- **AND** records its initial status and lifecycle history

#### Scenario: Invalid incident data is submitted
- **WHEN** required incident fields are missing or invalid
- **THEN** the system rejects the request with a validation error
- **AND** does not create an incident record

### Requirement: Incident services and engineers are managed
The system SHALL support REST operations for registering services and managing
engineers who can be assigned to incidents.

#### Scenario: A service is registered
- **WHEN** a valid service request is submitted
- **THEN** the system creates the service record

#### Scenario: An engineer is assigned
- **WHEN** an existing engineer is assigned to an existing incident
- **THEN** the system associates the engineer with the incident

### Requirement: Incident lifecycle is traceable
The system SHALL preserve incident status, severity, and lifecycle changes.

#### Scenario: Status changes
- **WHEN** an incident status is changed
- **THEN** the system updates the current status
- **AND** adds a lifecycle history entry

#### Scenario: Severity changes
- **WHEN** an incident severity is changed
- **THEN** the system updates the incident's severity
- **AND** records the change in lifecycle history
