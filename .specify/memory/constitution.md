<!--
Sync Impact Report
==================
Version change: N/A → 1.0.0 (initial ratification)
Modified principles: N/A (initial)
Added sections:
  - Core Principles (5 principles)
  - Tech Stack Constraints
  - Quality Gates
  - Governance
Removed sections: N/A
Templates requiring updates:
  - .specify/templates/plan-template.md — ✅ aligned (Constitution Check section present)
  - .specify/templates/spec-template.md — ✅ aligned (requirements and success criteria sections present)
  - .specify/templates/tasks-template.md — ✅ aligned (phase structure supports security and testing gates)
Follow-up TODOs: None
-->

# Passwordless Auth SDK Constitution

## Core Principles

### I. Security-First

All design and implementation decisions MUST prioritise security over
convenience. This is a security product; vulnerabilities in the SDK
become vulnerabilities in every application that depends on it.

- Every code path that handles credentials, tokens, or secrets MUST
  undergo explicit threat-model review before merge.
- Cryptographic defaults MUST follow current OWASP and NIST SP 800-63B-4
  recommendations. Weaker options MUST NOT be offered unless gated behind
  an explicit opt-in with documented risk.
- All secrets (TOTP seeds, OAuth client secrets, SAML certificates) MUST
  be encrypted at rest with AES-256-GCM. Plaintext secrets MUST NOT
  appear in logs, error messages, or API responses.
- Rate limiting and abuse prevention MUST be enforced at system
  boundaries by default; callers MUST NOT be required to implement their
  own protections.

### II. Standards Compliance

The SDK MUST implement published, ratified standards and MUST NOT invent
proprietary authentication protocols.

- WebAuthn Level 2 (W3C Recommendation) is the baseline; WebAuthn
  Level 3 features SHOULD be adopted as they reach Candidate
  Recommendation stability.
- OAuth 2.0 (RFC 6749), PKCE (RFC 7636), JWT (RFC 7519 + BCP 225),
  and OpenID Connect Core 1.0 MUST be implemented per specification.
- SAML 2.0 and SCIM 2.0 MUST be supported for enterprise identity
  provider integration.
- TOTP MUST conform to RFC 6238; HOTP MUST conform to RFC 4226.
- Where a standard is in draft (OAuth 2.1, WebAuthn Level 3), the SDK
  SHOULD track the latest stable draft and document any deviations.

### III. Passkey-First (NON-NEGOTIABLE)

Passwords are a deprecated legacy mechanism. The SDK MUST treat passkeys
(FIDO2/WebAuthn) as the primary authentication method.

- Default authentication flows MUST present passkey registration and
  authentication as the first option.
- Password-based login MUST NOT be included in the core SDK. If legacy
  password support is required for migration, it MUST be isolated in an
  optional, separately imported module with argon2id hashing.
- Magic links and OTP MUST be positioned as fallback methods for devices
  or environments that do not yet support passkeys.
- Progressive enrollment flows MUST actively nudge users toward passkey
  adoption with measurable conversion tracking.

### IV. Open-Source & Self-Hostable

The SDK MUST be fully functional as a self-hosted deployment. No feature
MUST require a managed cloud service to operate.

- The core SDK MUST be released under a permissive open-source licence
  (Apache 2.0 or MIT).
- Self-hosted deployment via Docker and Kubernetes MUST be a first-class
  supported path with documented quickstart guides.
- No telemetry, usage reporting, or external service calls MUST be
  enabled by default. Any optional telemetry MUST require explicit
  opt-in.
- Data portability MUST be guaranteed: users MUST be able to export all
  identity data in a documented format.

### V. Simplicity & Developer Experience

The SDK MUST minimise integration effort. A developer MUST be able to
achieve a working passwordless login in under 30 minutes using the
quickstart documentation.

- The public API surface MUST be small and coherent. One way to do
  each thing, clearly documented.
- Drop-in UI components MUST work with zero configuration for the
  common case. Customisation MUST be available but not required.
- Error messages MUST be actionable: they MUST tell the developer what
  went wrong and what to do about it.
- Breaking changes MUST follow semantic versioning. MAJOR version bumps
  MUST include a migration guide.

## Tech Stack Constraints

The following technology decisions are binding for all implementation
work. Changes require a constitution amendment (MAJOR version bump).

| Concern | Mandated Choice | Minimum Version |
|---------|-----------------|-----------------|
| Server language | Go | 1.23 |
| API framework | chi | v5 |
| Database | PostgreSQL | 16 |
| Migrations | golang-migrate/migrate | latest |
| WebAuthn library | go-webauthn/webauthn | v2 |
| JWT library | golang-jwt/jwt | v5 |
| SAML library | crewjam/saml | latest |
| TOTP library | pquerna/otp | latest |
| Configuration | koanf | v2 |
| Password hashing | argon2id (golang.org/x/crypto) | latest |
| Encryption at rest | AES-256-GCM (crypto/aes) | stdlib |
| Testing | go test + testify + testcontainers-go | latest |
| Linting | golangci-lint | latest |
| API specification | OpenAPI 3.1 via oapi-codegen | latest |
| Admin frontend | React 19 + Vite + Tailwind CSS | React 19 |
| Container | Docker multi-stage → distroless | latest |
| Client SDKs | TypeScript (npm), Python (pip) | auto-generated from OpenAPI |

**Version policy**: Dependencies pinned at minor version in go.mod.
Security patches MUST be applied within 7 days of disclosure. Major
dependency upgrades require a pull request with a migration rationale.

## Quality Gates

All pull requests MUST pass these gates before merge. No exceptions
without a documented, time-bounded waiver approved in the PR.

### Testing

- Unit test coverage MUST be ≥ 80% for all packages under `internal/`.
- Integration tests MUST use real PostgreSQL via testcontainers-go;
  mocked database tests MUST NOT substitute for integration tests.
- WebAuthn ceremony tests MUST cover registration, authentication,
  cross-device, and error paths.
- All authentication endpoint tests MUST include rate-limiting and
  abuse-scenario assertions.

### Security

- `golangci-lint` MUST pass with zero findings on every PR.
- `govulncheck` MUST report zero known vulnerabilities in dependencies.
- No PR introducing a new cryptographic operation MUST merge without
  review from a second contributor with documented security context.
- OWASP Top 10 checks MUST be part of the CI pipeline.

### Performance

- Authentication endpoints MUST respond in < 200ms at p95 under
  1,000 concurrent requests (benchmarked in CI).
- JWT issuance and validation MUST complete in < 5ms per operation.
- Docker image size MUST remain under 50MB (distroless target).

### Documentation

- Every public API endpoint MUST have an OpenAPI 3.1 specification
  entry before implementation begins (spec-first approach).
- Breaking changes MUST include a migration guide in the release notes.
- The quickstart guide MUST be validated as part of the release process.

## Governance

This constitution is the highest-authority document for the Passwordless
Auth SDK project. All design decisions, code reviews, and architectural
choices MUST be evaluated against these principles.

- **Amendment process**: Any change to this constitution MUST be
  proposed as a pull request with a rationale. Principle additions or
  removals require MAJOR version bump. Clarifications require PATCH.
- **Versioning**: This constitution follows semantic versioning.
  MAJOR = principle redefinition or removal. MINOR = new principle or
  section added. PATCH = wording clarification or typo fix.
- **Compliance review**: Every pull request description MUST include a
  one-line statement confirming which principles were considered. The
  reviewer MUST verify compliance before approving.
- **Conflict resolution**: When principles conflict (e.g., Security-First
  vs. Simplicity), Security-First takes precedence. Principle numbering
  reflects priority order.
- **Runtime guidance**: Refer to `CLAUDE.md` for development-session
  guidance and tooling configuration.

**Version**: 1.0.0 | **Ratified**: 2026-05-26 | **Last Amended**: 2026-05-26
