# RSS Feed Reader Constitution
<!-- Sync Impact Report
- Version change: 0.0.0 -> 1.0.0
- Modified principles: none (initial constitution)
- Added sections: Security and Safe Feed Handling; Development and Quality Workflow
- Removed sections: none
- Deferred: RATIFICATION_DATE is unknown; TODO(RATIFICATION_DATE): Record the original adoption date.
-->

## Core Principles

### I. MVP Scope and Incremental Delivery (NON-NEGOTIABLE)

The MVP MUST implement only subscription URL entry and in-memory subscription list display.
Feed fetching, persistence, removal, polling, richer content rendering, and organization features
MUST remain deferred until a later approved phase. Every implementation MUST preserve the separation
between the ASP.NET Core Web API and Blazor WebAssembly, while avoiding architecture and dependencies
that are unnecessary for the active scope.

This keeps development fast and prevents speculative complexity from obscuring the demonstrable
subscription-management behavior.

### II. Secure-by-Default Handling (NON-NEGOTIABLE)

Before any network operation is introduced, the application MUST validate feed URLs, constrain outbound
requests, and define timeouts and error handling. Once feed fetching is implemented, it MUST use
allowlisted HTTP client configuration where appropriate, reject unsafe redirect targets, limit response
sizes and redirects, and prevent server-side request forgery. Fetched HTML and feed content MUST be
sanitized before rendering; plain title and link text MUST be escaped. CORS MUST allow only explicitly
configured frontend origins, secrets MUST never be committed or sent to the browser, and logs MUST not
contain tokens or sensitive user input.

These controls reduce risk even as the proof-of-concept grows into persistence and background processing.

### III. Maintainable, Modular Design

Backend subscription operations and frontend subscription UI MUST have clear responsibilities and stable
interfaces. Services, models, configuration, and API contracts MUST be organized so persistence,
feed fetching, and polling can be added without broad rewrites. Configuration MUST come from application
settings or environment configuration, including API base URLs and allowed CORS origins; it MUST NOT be
hard-coded. Public behavior MUST be documented close to its implementation, and unused template demo
pages and navigation links MUST be removed before feature work begins.

### IV. Verifiable Code Quality

Every user-facing change MUST include appropriate automated verification. New subscription behavior MUST
be covered by focused backend and frontend tests where feasible, and API contract changes MUST have
integration coverage. Feed parsing and security-sensitive behavior MUST have tests for valid, malformed,
and unsafe inputs. Builds and tests MUST run cleanly before review; known-good feed tests MUST not become
required external dependencies unless the test suite isolates or mocks network behavior.

### V. Reliable Local Operation and Observability

The application MUST be runnable on Windows, macOS, and Linux using documented ports and configuration.
The backend and frontend MUST fail clearly when configuration is invalid or the API is unreachable.
Operations-sensitive failures MUST produce actionable logs without exposing sensitive request data.
For cross-project changes, developers MUST verify backend startup, frontend startup, API base URL,
CORS, browser console, and routing cleanliness before merge.

## Security and Safe Feed Handling

The MVP is intentionally in-memory and performs no network fetches, but security requirements MUST be
applied at the point each capability is introduced. In particular:

- Feed URLs MUST be syntactically validated and normalized before storage when validation is enabled.
- HTTP clients MUST use explicit timeouts, bounded responses, redirects, and cancellation.
- RSS/Atom parsing MUST isolate malformed XML and preserve application availability.
- HTML rendering MUST require approved sanitization and MUST NOT execute scripts or unsafe resource loads.
- Database, polling, notifications, and multi-device features MUST be designed to prevent cross-user and
  cross-source data leakage.

## Development and Quality Workflow

Implementation MUST follow the active scope in this constitution and the project documents. Changes MUST:

1. Start from a feature specification or task set that identifies MVP, Extended-MVP, or post-MVP scope.
2. Add or update tests before declaring behavior complete.
3. Run relevant unit and integration tests plus clean builds for affected projects.
4. Preserve public API and UI route clarity; routing ambiguity and template demo remnants are blocking defects.
5. Justify every new dependency or architectural layer against the active requirement.
6. Obtain review that records security, maintainability, testing, and scope compliance.

Complexity MUST be kept as low as practical. Deviations require explicit rationale in the affected
specification or implementation review and MUST not silently redefine constitution rules.

## Governance

This constitution governs implementation decisions for the RSS Feed Reader. It supersedes informal
preferences and template guidance when they conflict. All specifications, plans, tasks, code reviews,
and pull requests MUST verify compliance with its principles and sections.

Amendments require a documented proposal describing the change, affected principles or sections, and
migration impact. Material additions or removals of principles, or incompatible governance changes, require
a MAJOR version increment. Substantive additions or expansions require a MINOR increment. Wording,
clarification, and non-semantic corrections require a PATCH increment.

Compliance review MUST verify security-sensitive changes, test coverage, scoped implementation, dependency
necessity, configuration correctness, and maintainability before merge. The Sync Impact Report is temporary
review material and SHOULD be removed from the committed constitution after amendment review is complete.

**Version**: 1.0.0 | **Ratified**: TODO(RATIFICATION_DATE): Record the original adoption date. | **Last Amended**: 2026-12-21
