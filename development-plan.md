# Passwordless Auth SDK — Phased Development Plan

> Project: 474-passwordless-auth-sdk · Created: 2026-05-26
> Purpose: Provide sufficient detail for Claude Code (Opus) to implement each phase end-to-end.

---

## Technology Decisions

| Concern | Choice | Rationale |
|---------|--------|-----------|
| Language | Go 1.23+ | Single binary for Docker, excellent crypto stdlib, no runtime dependencies, strong concurrency for auth workloads. Hanko and ZITADEL prove Go works for production auth servers. |
| API framework | chi v5 | Lightweight, stdlib `net/http` compatible, composable middleware, widely adopted in Go auth projects. |
| Database | PostgreSQL 16 | Normalized relational schema from data-model-suggestion-1. UUID support, INET/CIDR types for IP handling, JSONB for flexible metadata, partitioning for audit logs at scale. |
| Migrations | golang-migrate/migrate | SQL-file-based migrations, Docker and CLI support, PostgreSQL driver, embeddable in Go binary. |
| WebAuthn | go-webauthn/webauthn v2 | De facto Go WebAuthn library. Handles CBOR parsing, attestation verification, and assertion validation per W3C WebAuthn Level 2. |
| JWT | golang-jwt/jwt/v5 | Most widely used Go JWT library. Supports RS256, ES256, EdDSA. Compliant with RFC 7519 and RFC 8725 BCP. |
| SAML | crewjam/saml | Production-grade Go SAML 2.0 SP library. Handles assertion parsing, signature verification, and metadata generation. |
| TOTP | pquerna/otp | Implements RFC 6238 (TOTP) and RFC 4226 (HOTP). Supports SHA1/SHA256/SHA512, 6/8 digits, configurable period. |
| Configuration | koanf v2 | Lighter than Viper, supports env vars + YAML + defaults, strongly typed config structs. |
| Email | Standard SMTP + provider adapters | SMTP for self-hosted, adapter interface for SendGrid/SES/Postmark. |
| Password hashing | argon2id (golang.org/x/crypto) | OWASP-recommended for legacy password support during migration. |
| Encryption at rest | AES-256-GCM (crypto/aes + crypto/cipher) | For TOTP secrets, OAuth client secrets, SAML certificates. |
| Testing | Go testing + testify + testcontainers-go | Standard assertions, real PostgreSQL in integration tests via testcontainers. |
| Linting | golangci-lint | Comprehensive Go linter aggregator. |
| API docs | OpenAPI 3.1 via oapi-codegen | Generate server stubs and types from OpenAPI spec. Ensures API documentation is always in sync. |
| Admin frontend | React 19 + Vite + Tailwind CSS | Embedded in Go binary via `embed`. SPA served at `/admin`. |
| Container | Docker multi-stage (Go builder → distroless) | Minimal attack surface, ~15MB final image. |
| Client SDKs | TypeScript (npm), Python (pip) | Thin wrappers around REST API. Auto-generated from OpenAPI spec using openapi-generator. |

### Project Structure

```
passkey-auth/
├── cmd/
│   └── server/
│       └── main.go                    # Entry point
├── internal/
│   ├── config/
│   │   └── config.go                  # Configuration structs and loading
│   ├── database/
│   │   ├── database.go                # Connection pool and helpers
│   │   └── migrations/                # SQL migration files (embed)
│   │       ├── 001_tenants.up.sql
│   │       ├── 001_tenants.down.sql
│   │       └── ...
│   ├── middleware/
│   │   ├── auth.go                    # JWT validation middleware
│   │   ├── tenant.go                  # Tenant resolution middleware
│   │   ├── ratelimit.go               # Rate limiting middleware
│   │   └── logging.go                 # Request logging
│   ├── api/
│   │   ├── router.go                  # Route registration
│   │   ├── response.go                # Standard response helpers
│   │   ├── errors.go                  # API error types
│   │   ├── health/                    # Health check handler
│   │   ├── users/                     # User management handlers
│   │   ├── passkeys/                  # WebAuthn handlers
│   │   ├── magiclinks/                # Magic link handlers
│   │   ├── otp/                       # OTP handlers
│   │   ├── sessions/                  # Session handlers
│   │   ├── oauth/                     # OAuth social login handlers
│   │   ├── oidc/                      # OIDC provider handlers
│   │   ├── saml/                      # SAML SP handlers
│   │   ├── scim/                      # SCIM provisioning handlers
│   │   └── admin/                     # Admin API handlers
│   ├── domain/
│   │   ├── tenant.go                  # Tenant entity and repository interface
│   │   ├── user.go                    # User entity and repository interface
│   │   ├── credential.go             # WebAuthn credential entity
│   │   ├── session.go                 # Session entity
│   │   ├── device.go                  # Device entity
│   │   └── authevent.go              # Audit event entity
│   ├── service/
│   │   ├── user.go                    # User business logic
│   │   ├── passkey.go                 # WebAuthn ceremony orchestration
│   │   ├── magiclink.go               # Magic link generation and verification
│   │   ├── otp.go                     # OTP generation and verification
│   │   ├── totp.go                    # TOTP enrollment and verification
│   │   ├── session.go                 # Session lifecycle
│   │   ├── jwt.go                     # JWT issuance and validation
│   │   ├── oauth.go                   # OAuth flow orchestration
│   │   ├── saml.go                    # SAML flow orchestration
│   │   ├── scim.go                    # SCIM provisioning logic
│   │   ├── ratelimit.go               # Rate limiting logic
│   │   └── email.go                   # Email delivery abstraction
│   └── repository/
│       ├── postgres/
│       │   ├── tenant.go
│       │   ├── user.go
│       │   ├── credential.go
│       │   ├── magiclink.go
│       │   ├── otp.go
│       │   ├── session.go
│       │   ├── device.go
│       │   ├── oauth.go
│       │   ├── saml.go
│       │   ├── scim.go
│       │   ├── ratelimit.go
│       │   └── authevent.go
│       └── interfaces.go              # Repository interfaces
├── admin-ui/                          # React admin dashboard (Vite)
│   ├── src/
│   ├── package.json
│   └── vite.config.ts
├── sdk/
│   ├── typescript/                    # TypeScript SDK (npm package)
│   │   ├── src/
│   │   ├── package.json
│   │   └── tsconfig.json
│   └── python/                        # Python SDK (pip package)
│       ├── src/
│       ├── pyproject.toml
│       └── tests/
├── api/
│   └── openapi.yaml                   # OpenAPI 3.1 specification
├── docker-compose.yml
├── Dockerfile
├── Makefile
└── go.mod
```

---

## Phase 1: Project Foundation

### Purpose
Establish the Go module, configuration system, database connection pool, migration framework, Docker environment, and health check endpoint. After this phase, the project compiles, connects to PostgreSQL, runs migrations, and responds to `/healthz`. Every subsequent phase builds on this foundation.

### Tasks

#### 1.1 — Go Module and Project Skeleton

**What**: Initialize the Go module, directory structure, Makefile, and essential dependencies.

**Design**:

```go
// go.mod
module github.com/passkey-auth/passkey-auth

go 1.23

require (
    github.com/go-chi/chi/v5 v5.1.0
    github.com/golang-migrate/migrate/v4 v4.18.0
    github.com/jackc/pgx/v5 v5.7.0
    github.com/knadh/koanf/v2 v2.1.0
    github.com/stretchr/testify v1.9.0
)
```

Makefile targets:
- `make build` — `go build -o bin/server ./cmd/server`
- `make test` — `go test ./... -race -count=1`
- `make lint` — `golangci-lint run`
- `make migrate-up` — run migrations
- `make migrate-down` — rollback last migration
- `make docker` — `docker build -t passkey-auth .`
- `make dev` — `docker compose up -d && go run ./cmd/server`

**Testing**:
- `Unit: go build succeeds with zero compilation errors`
- `Unit: Makefile targets exist and are well-formed`

#### 1.2 — Configuration System

**What**: Typed configuration loaded from environment variables and YAML with sensible defaults.

**Design**:

```go
// internal/config/config.go
package config

type Config struct {
    Server   ServerConfig   `koanf:"server"`
    Database DatabaseConfig `koanf:"database"`
    JWT      JWTConfig      `koanf:"jwt"`
    Email    EmailConfig    `koanf:"email"`
    Passkey  PasskeyConfig  `koanf:"passkey"`
}

type ServerConfig struct {
    Host            string `koanf:"host" default:"0.0.0.0"`
    Port            int    `koanf:"port" default:"8080"`
    ShutdownTimeout int    `koanf:"shutdown_timeout" default:"30"`  // seconds
}

type DatabaseConfig struct {
    Host            string `koanf:"host" default:"localhost"`
    Port            int    `koanf:"port" default:"5432"`
    User            string `koanf:"user" default:"passkey"`
    Password        string `koanf:"password"`
    Database        string `koanf:"database" default:"passkey_auth"`
    SSLMode         string `koanf:"ssl_mode" default:"prefer"`
    MaxOpenConns    int    `koanf:"max_open_conns" default:"25"`
    MaxIdleConns    int    `koanf:"max_idle_conns" default:"5"`
    ConnMaxLifetime int    `koanf:"conn_max_lifetime" default:"300"` // seconds
}

type JWTConfig struct {
    SigningAlgorithm string `koanf:"signing_algorithm" default:"ES256"`
    PrivateKeyPath   string `koanf:"private_key_path"`
    AccessTokenTTL   int    `koanf:"access_token_ttl" default:"900"`    // 15 min
    RefreshTokenTTL  int    `koanf:"refresh_token_ttl" default:"604800"` // 7 days
    Issuer           string `koanf:"issuer"`
}

type EmailConfig struct {
    Provider   string `koanf:"provider" default:"smtp"`  // smtp, sendgrid, ses
    SMTPHost   string `koanf:"smtp_host"`
    SMTPPort   int    `koanf:"smtp_port" default:"587"`
    SMTPUser   string `koanf:"smtp_user"`
    SMTPPass   string `koanf:"smtp_pass"`
    FromEmail  string `koanf:"from_email" default:"auth@example.com"`
    FromName   string `koanf:"from_name" default:"Auth"`
}

type PasskeyConfig struct {
    RPDisplayName     string   `koanf:"rp_display_name" default:"Passkey Auth"`
    RPID              string   `koanf:"rp_id"`              // e.g. "example.com"
    RPOrigins         []string `koanf:"rp_origins"`          // e.g. ["https://example.com"]
    AttestationType   string   `koanf:"attestation_type" default:"none"`
    UserVerification  string   `koanf:"user_verification" default:"preferred"`
    ChallengeTTL      int      `koanf:"challenge_ttl" default:"300"` // 5 min
}

// Load reads config from YAML file (if exists) then overlays env vars.
// Env vars use PASSKEY_AUTH_ prefix with __ for nesting.
// e.g. PASSKEY_AUTH_DATABASE__HOST=localhost
func Load(configPath string) (*Config, error)
```

Environment variable mapping:
- `PASSKEY_AUTH_SERVER__PORT=8080`
- `PASSKEY_AUTH_DATABASE__HOST=localhost`
- `PASSKEY_AUTH_DATABASE__PASSWORD=secret`
- `PASSKEY_AUTH_JWT__PRIVATE_KEY_PATH=/keys/private.pem`
- `PASSKEY_AUTH_PASSKEY__RP_ID=example.com`

**Testing**:
- `Unit: Load with defaults → all fields populated with default values`
- `Unit: Load with env vars → env vars override defaults`
- `Unit: Load with YAML + env vars → env vars take precedence over YAML`
- `Unit: Load with missing required field (database password in prod) → descriptive error`
- `Unit: Load with invalid port (99999) → validation error`

#### 1.3 — Database Connection and Migration Framework

**What**: PostgreSQL connection pool using pgx and embedded SQL migrations run automatically on startup.

**Design**:

```go
// internal/database/database.go
package database

import (
    "context"
    "embed"
    "github.com/jackc/pgx/v5/pgxpool"
)

//go:embed migrations/*.sql
var migrationsFS embed.FS

type DB struct {
    Pool *pgxpool.Pool
}

// New creates a connection pool and runs pending migrations.
func New(ctx context.Context, cfg config.DatabaseConfig) (*DB, error)

// Close gracefully closes the connection pool.
func (db *DB) Close()

// Ping verifies database connectivity.
func (db *DB) Ping(ctx context.Context) error
```

Migration 001 — tenants and users tables (from data-model-suggestion-1):

```sql
-- 001_core_identity.up.sql
CREATE TABLE tenants (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(63) NOT NULL UNIQUE,
    domain          VARCHAR(255),
    plan            VARCHAR(32) NOT NULL DEFAULT 'free'
                        CHECK (plan IN ('free','starter','pro','enterprise')),
    settings_json   TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    deleted_at      TIMESTAMPTZ
);
CREATE INDEX idx_tenants_slug ON tenants (slug);

CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    external_id     VARCHAR(255),
    email           VARCHAR(320) NOT NULL,
    email_verified  BOOLEAN NOT NULL DEFAULT FALSE,
    phone           VARCHAR(20),
    phone_verified  BOOLEAN NOT NULL DEFAULT FALSE,
    display_name    VARCHAR(255),
    avatar_url      TEXT,
    locale          VARCHAR(10) DEFAULT 'en',
    status          VARCHAR(16) NOT NULL DEFAULT 'active'
                        CHECK (status IN ('active','suspended','deactivated','pending')),
    password_hash   VARCHAR(255),
    password_set_at TIMESTAMPTZ,
    migration_nudge_shown_at TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    deleted_at      TIMESTAMPTZ,
    UNIQUE (tenant_id, email)
);
CREATE INDEX idx_users_tenant ON users (tenant_id);
CREATE INDEX idx_users_email ON users (tenant_id, email);
```

**Testing**:
- `Integration (testcontainers): New with valid config → pool connected, migrations applied, tenants table exists`
- `Integration: New with bad credentials → returns connection error`
- `Integration: Ping after connect → nil error`
- `Integration: Migrations are idempotent — running twice does not error`

#### 1.4 — HTTP Server and Health Check

**What**: Chi-based HTTP server with graceful shutdown and a `/healthz` endpoint that checks database connectivity.

**Design**:

```go
// cmd/server/main.go — startup sequence:
// 1. Load config
// 2. Connect to database, run migrations
// 3. Build service layer
// 4. Register routes
// 5. Start HTTP server with graceful shutdown on SIGTERM/SIGINT

// internal/api/router.go
func NewRouter(deps *Dependencies) chi.Router {
    r := chi.NewRouter()
    r.Use(middleware.RequestID)
    r.Use(middleware.RealIP)
    r.Use(middleware.Logger)
    r.Use(middleware.Recoverer)
    r.Use(middleware.Timeout(30 * time.Second))
    r.Get("/healthz", deps.Health.Check)
    return r
}

// internal/api/health/handler.go
type Handler struct {
    db *database.DB
}

// GET /healthz
// Response 200:
//   { "status": "ok", "version": "0.1.0", "database": "connected" }
// Response 503:
//   { "status": "unhealthy", "version": "0.1.0", "database": "disconnected" }
func (h *Handler) Check(w http.ResponseWriter, r *http.Request)
```

Standard error response format (used by all API endpoints):

```go
// internal/api/errors.go
type APIError struct {
    Code    string `json:"code"`              // machine-readable e.g. "invalid_request"
    Message string `json:"message"`           // human-readable description
    Details any    `json:"details,omitempty"`  // optional structured detail
}

// Standard error codes:
// "invalid_request"      — 400
// "unauthorized"         — 401
// "forbidden"            — 403
// "not_found"            — 404
// "conflict"             — 409
// "rate_limited"         — 429
// "internal_error"       — 500
```

**Testing**:
- `Integration: GET /healthz with healthy DB → 200, {"status":"ok"}`
- `Integration: GET /healthz with DB down → 503, {"status":"unhealthy"}`
- `Unit: graceful shutdown sends SIGTERM → server drains connections and exits`

#### 1.5 — Docker and Docker Compose

**What**: Multi-stage Dockerfile producing a minimal image, and docker-compose.yml for local development.

**Design**:

```dockerfile
# Dockerfile
FROM golang:1.23-alpine AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -ldflags="-s -w" -o /server ./cmd/server

FROM gcr.io/distroless/static-debian12
COPY --from=builder /server /server
EXPOSE 8080
ENTRYPOINT ["/server"]
```

```yaml
# docker-compose.yml
services:
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: passkey
      POSTGRES_PASSWORD: passkey_dev
      POSTGRES_DB: passkey_auth
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data

  server:
    build: .
    ports:
      - "8080:8080"
    environment:
      PASSKEY_AUTH_DATABASE__HOST: db
      PASSKEY_AUTH_DATABASE__PASSWORD: passkey_dev
      PASSKEY_AUTH_PASSKEY__RP_ID: localhost
      PASSKEY_AUTH_PASSKEY__RP_ORIGINS: '["http://localhost:8080"]'
    depends_on:
      db:
        condition: service_healthy

volumes:
  pgdata:
```

**Testing**:
- `E2E: docker compose up → server starts, GET http://localhost:8080/healthz returns 200`
- `E2E: docker build succeeds, image size < 30MB`

---

## Phase 2: Core Identity — Tenants and Users

### Purpose
Implement multi-tenant isolation and user CRUD operations. After this phase, tenants can be created via an internal API, users can register (with email), and email verification tokens can be issued. This provides the identity foundation that all authentication methods build on.

### Tasks

#### 2.1 — Tenant Domain and Repository

**What**: Tenant entity, repository interface, and PostgreSQL implementation.

**Design**:

```go
// internal/domain/tenant.go
type Tenant struct {
    ID        uuid.UUID
    Name      string
    Slug      string
    Domain    *string
    Plan      string  // free, starter, pro, enterprise
    Settings  map[string]any
    CreatedAt time.Time
    UpdatedAt time.Time
}

// internal/repository/interfaces.go
type TenantRepository interface {
    Create(ctx context.Context, t *domain.Tenant) error
    GetByID(ctx context.Context, id uuid.UUID) (*domain.Tenant, error)
    GetBySlug(ctx context.Context, slug string) (*domain.Tenant, error)
    Update(ctx context.Context, t *domain.Tenant) error
    Delete(ctx context.Context, id uuid.UUID) error  // soft delete
}
```

API endpoints (internal/admin use only in MVP):

| Method | Path | Request Body | Response | Status |
|--------|------|-------------|----------|--------|
| POST | `/api/v1/tenants` | `{name, slug, domain?, plan?}` | `Tenant` | 201 |
| GET | `/api/v1/tenants/{id}` | — | `Tenant` | 200 |
| PATCH | `/api/v1/tenants/{id}` | `{name?, domain?, plan?}` | `Tenant` | 200 |
| DELETE | `/api/v1/tenants/{id}` | — | — | 204 |

**Testing**:
- `Integration: Create tenant → stored in DB, returned with generated UUID`
- `Integration: Create tenant with duplicate slug → 409 conflict error`
- `Integration: GetBySlug → returns correct tenant`
- `Integration: Delete → sets deleted_at, subsequent GetByID returns not_found`

#### 2.2 — User Domain and Repository

**What**: User entity, repository, and service layer with email uniqueness per tenant.

**Design**:

```go
// internal/domain/user.go
type User struct {
    ID                  uuid.UUID
    TenantID            uuid.UUID
    ExternalID          *string
    Email               string
    EmailVerified       bool
    Phone               *string
    PhoneVerified       bool
    DisplayName         *string
    AvatarURL           *string
    Locale              string
    Status              string  // active, suspended, deactivated, pending
    PasswordHash        *string // deprecated legacy field
    CreatedAt           time.Time
    UpdatedAt           time.Time
}

type UserRepository interface {
    Create(ctx context.Context, u *domain.User) error
    GetByID(ctx context.Context, tenantID, userID uuid.UUID) (*domain.User, error)
    GetByEmail(ctx context.Context, tenantID uuid.UUID, email string) (*domain.User, error)
    Update(ctx context.Context, u *domain.User) error
    Delete(ctx context.Context, tenantID, userID uuid.UUID) error
    List(ctx context.Context, tenantID uuid.UUID, opts ListOpts) ([]*domain.User, int, error)
}

type ListOpts struct {
    Offset int
    Limit  int    // default 20, max 100
    Status string // filter by status
    Search string // email or display_name ILIKE
}
```

API endpoints (tenant-scoped via `X-Tenant-ID` header or subdomain):

| Method | Path | Request Body | Response | Status |
|--------|------|-------------|----------|--------|
| POST | `/api/v1/users` | `{email, display_name?, locale?}` | `User` | 201 |
| GET | `/api/v1/users/{id}` | — | `User` | 200 |
| GET | `/api/v1/users` | query: `?offset=&limit=&status=&search=` | `{users: [], total: N}` | 200 |
| PATCH | `/api/v1/users/{id}` | `{display_name?, locale?, status?}` | `User` | 200 |
| DELETE | `/api/v1/users/{id}` | — | — | 204 |

**Testing**:
- `Integration: Create user → stored with tenant_id, status=pending`
- `Integration: Create user with duplicate email in same tenant → 409`
- `Integration: Create user with same email in different tenant → succeeds`
- `Integration: List users with search → filters by email ILIKE`
- `Unit: email validation rejects invalid format, accepts valid RFC 5321 addresses`

#### 2.3 — Tenant Resolution Middleware

**What**: Middleware that resolves the current tenant from request headers or subdomain and injects it into context.

**Design**:

```go
// internal/middleware/tenant.go

// TenantResolver extracts tenant from:
// 1. X-Tenant-ID header (UUID) — for API clients
// 2. X-Tenant-Slug header — for SDK clients
// 3. Host header subdomain — for white-label deployments
// Injects *domain.Tenant into request context.
// Returns 400 if no tenant identifier found.
// Returns 404 if tenant not found or deleted.
func TenantResolver(repo repository.TenantRepository) func(http.Handler) http.Handler

// TenantFromContext retrieves the resolved tenant from context.
func TenantFromContext(ctx context.Context) *domain.Tenant
```

**Testing**:
- `Unit: request with valid X-Tenant-ID → tenant in context`
- `Unit: request with valid X-Tenant-Slug → tenant in context`
- `Unit: request with no tenant header → 400 error`
- `Unit: request with non-existent tenant ID → 404 error`
- `Integration: subdomain resolution → correct tenant resolved`

#### 2.4 — Email Verification Flow

**What**: Generate and verify email verification tokens. Uses the magic_links table with purpose=email_verify.

**Design**:

```go
// internal/service/email.go

type EmailService interface {
    Send(ctx context.Context, to, subject, htmlBody, textBody string) error
}

// internal/service/user.go

// RequestEmailVerification generates a verification token, stores it as a magic link
// with purpose=email_verify, and sends an email to the user.
func (s *UserService) RequestEmailVerification(ctx context.Context, tenantID, userID uuid.UUID) error

// VerifyEmail validates the token and sets email_verified=true.
func (s *UserService) VerifyEmail(ctx context.Context, tenantID uuid.UUID, token string) (*domain.User, error)
```

Migration 002 — magic_links table:

```sql
-- 002_magic_links.up.sql
CREATE TABLE magic_links (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id   UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    user_id     UUID REFERENCES users(id) ON DELETE CASCADE,
    email       VARCHAR(320) NOT NULL,
    token_hash  VARCHAR(128) NOT NULL,
    purpose     VARCHAR(32) NOT NULL DEFAULT 'login'
                    CHECK (purpose IN ('login','registration','email_verify','account_recovery')),
    redirect_url TEXT,
    ip_address  INET,
    user_agent  TEXT,
    expires_at  TIMESTAMPTZ NOT NULL,
    consumed_at TIMESTAMPTZ,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_magic_links_token ON magic_links (token_hash) WHERE consumed_at IS NULL;
CREATE INDEX idx_magic_links_expiry ON magic_links (expires_at) WHERE consumed_at IS NULL;
```

| Method | Path | Request Body | Response | Status |
|--------|------|-------------|----------|--------|
| POST | `/api/v1/users/{id}/verify-email` | — | `{message: "verification email sent"}` | 200 |
| POST | `/api/v1/verify-email` | `{token}` | `User` | 200 |

**Testing**:
- `Integration: RequestEmailVerification → magic_link row created with purpose=email_verify`
- `Integration: VerifyEmail with valid token → user.email_verified=true, magic_link.consumed_at set`
- `Integration: VerifyEmail with expired token → 400 "token_expired"`
- `Integration: VerifyEmail with already-consumed token → 400 "token_consumed"`
- `Unit: token is 32 bytes of crypto/rand, base64url-encoded`
- `Unit: only token_hash is stored, never plaintext`

---

## Phase 3: WebAuthn / Passkey Authentication

### Purpose
Implement FIDO2/WebAuthn passkey registration and authentication ceremonies per W3C WebAuthn Level 2. After this phase, users can register passkeys and authenticate using biometrics (Face ID, Touch ID, Windows Hello) or security keys. This is the core differentiating feature — the passkey-first experience.

### Tasks

#### 3.1 — WebAuthn Credential Storage

**What**: Migration and repository for WebAuthn credentials and challenges.

**Design**:

Migration 003 — WebAuthn tables (from data-model-suggestion-1):

```sql
-- 003_webauthn.up.sql
CREATE TABLE webauthn_credentials (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id             UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    credential_id       VARCHAR(1023) NOT NULL,
    public_key          TEXT NOT NULL,
    public_key_alg      INTEGER NOT NULL,
    attestation_type    VARCHAR(32) NOT NULL DEFAULT 'none',
    attestation_object  TEXT,
    aaguid              CHAR(36) NOT NULL DEFAULT '00000000-0000-0000-0000-000000000000',
    sign_count          BIGINT NOT NULL DEFAULT 0,
    transports          VARCHAR(16)[] DEFAULT '{}',
    backup_eligible     BOOLEAN NOT NULL DEFAULT FALSE,
    backup_state        BOOLEAN NOT NULL DEFAULT FALSE,
    is_discoverable     BOOLEAN NOT NULL DEFAULT TRUE,
    device_name         VARCHAR(255),
    last_used_at        TIMESTAMPTZ,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    revoked_at          TIMESTAMPTZ,
    UNIQUE (user_id, credential_id)
);
CREATE INDEX idx_webauthn_cred_user ON webauthn_credentials (user_id);
CREATE INDEX idx_webauthn_cred_id ON webauthn_credentials (credential_id);

CREATE TABLE webauthn_challenges (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    user_id         UUID REFERENCES users(id) ON DELETE CASCADE,
    challenge       VARCHAR(512) NOT NULL,
    ceremony_type   VARCHAR(16) NOT NULL CHECK (ceremony_type IN ('registration','authentication')),
    rp_id           VARCHAR(255) NOT NULL,
    origin          VARCHAR(512) NOT NULL,
    user_verification VARCHAR(16) NOT NULL DEFAULT 'preferred',
    expires_at      TIMESTAMPTZ NOT NULL,
    consumed_at     TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_webauthn_challenges_lookup ON webauthn_challenges (challenge, ceremony_type)
    WHERE consumed_at IS NULL;
```

```go
type CredentialRepository interface {
    Create(ctx context.Context, c *domain.WebAuthnCredential) error
    GetByCredentialID(ctx context.Context, credentialID string) (*domain.WebAuthnCredential, error)
    ListByUser(ctx context.Context, userID uuid.UUID) ([]*domain.WebAuthnCredential, error)
    UpdateSignCount(ctx context.Context, id uuid.UUID, signCount int64, lastUsedAt time.Time) error
    Revoke(ctx context.Context, id uuid.UUID) error
}
```

**Testing**:
- `Integration: Create credential → stored with all WebAuthn fields`
- `Integration: ListByUser → returns only non-revoked credentials for that user`
- `Integration: Revoke → sets revoked_at, excluded from ListByUser`

#### 3.2 — Passkey Registration Ceremony

**What**: Begin and finish WebAuthn registration, producing a stored credential.

**Design**:

```go
// internal/service/passkey.go

type PasskeyService struct {
    webauthn   *webauthn.WebAuthn
    credRepo   repository.CredentialRepository
    userRepo   repository.UserRepository
    challengeRepo repository.ChallengeRepository
}

// BeginRegistration creates a WebAuthn registration challenge.
// Returns PublicKeyCredentialCreationOptions per WebAuthn Level 2 §5.4.
func (s *PasskeyService) BeginRegistration(ctx context.Context, tenantID, userID uuid.UUID) (
    *protocol.CredentialCreation, error)

// FinishRegistration verifies the attestation response and stores the credential.
// Validates: challenge match, origin, RP ID, user verification, attestation.
func (s *PasskeyService) FinishRegistration(ctx context.Context, tenantID uuid.UUID,
    response *protocol.CredentialCreationResponse) (*domain.WebAuthnCredential, error)
```

API endpoints:

| Method | Path | Request Body | Response | Status |
|--------|------|-------------|----------|--------|
| POST | `/api/v1/passkeys/register/begin` | `{user_id}` | `PublicKeyCredentialCreationOptions` (JSON) | 200 |
| POST | `/api/v1/passkeys/register/finish` | `AuthenticatorAttestationResponse` (JSON) | `{credential_id, device_name, created_at}` | 201 |

The `go-webauthn/webauthn` library handles:
- Challenge generation (32 bytes from crypto/rand)
- CBOR attestation object parsing
- Public key extraction and COSE algorithm validation
- Origin and RP ID verification

**Testing**:
- `Integration: BeginRegistration → returns valid CredentialCreationOptions with challenge stored in DB`
- `Integration: FinishRegistration with valid attestation → credential stored, sign_count=0`
- `Integration: FinishRegistration with wrong challenge → 400 "invalid_challenge"`
- `Integration: FinishRegistration with wrong origin → 400 "origin_mismatch"`
- `Unit: challenge expires after configured TTL → FinishRegistration returns 400 "challenge_expired"`
- `Unit: duplicate credential_id for same user → 409 conflict`

#### 3.3 — Passkey Authentication Ceremony

**What**: Begin and finish WebAuthn authentication, producing a session.

**Design**:

```go
// BeginAuthentication creates a WebAuthn authentication challenge.
// If email is provided, returns allowCredentials for that user's registered passkeys.
// If email is empty, performs a discoverable credential (resident key) flow.
func (s *PasskeyService) BeginAuthentication(ctx context.Context, tenantID uuid.UUID,
    email *string) (*protocol.CredentialAssertion, error)

// FinishAuthentication verifies the assertion response, updates sign_count,
// and returns the authenticated user.
// Validates: challenge, origin, RP ID, signature, sign_count (clone detection per §6.3.3).
func (s *PasskeyService) FinishAuthentication(ctx context.Context, tenantID uuid.UUID,
    response *protocol.CredentialAssertionResponse) (*domain.User, *domain.WebAuthnCredential, error)
```

| Method | Path | Request Body | Response | Status |
|--------|------|-------------|----------|--------|
| POST | `/api/v1/passkeys/authenticate/begin` | `{email?}` | `PublicKeyCredentialRequestOptions` | 200 |
| POST | `/api/v1/passkeys/authenticate/finish` | `AuthenticatorAssertionResponse` | `{user, session_token, refresh_token}` | 200 |

Sign count validation per WebAuthn Level 2 §6.3.3: if stored sign_count > 0 and response sign_count <= stored sign_count, flag as potential cloned authenticator. Log auth_event with risk_signal but do not block (configurable).

**Testing**:
- `Integration: BeginAuthentication with email → returns allowCredentials matching user's passkeys`
- `Integration: BeginAuthentication without email → returns empty allowCredentials (discoverable flow)`
- `Integration: FinishAuthentication with valid assertion → user returned, sign_count incremented`
- `Integration: FinishAuthentication with sign_count regression → auth_event logged with clone warning`
- `Integration: FinishAuthentication with revoked credential → 401 "credential_revoked"`

#### 3.4 — Credential Management

**What**: List, rename, and revoke passkeys for a user.

**Design**:

| Method | Path | Request Body | Response | Status |
|--------|------|-------------|----------|--------|
| GET | `/api/v1/users/{id}/passkeys` | — | `[{id, credential_id, device_name, last_used_at, created_at, backup_eligible}]` | 200 |
| PATCH | `/api/v1/users/{id}/passkeys/{cred_id}` | `{device_name}` | `Credential` | 200 |
| DELETE | `/api/v1/users/{id}/passkeys/{cred_id}` | — | — | 204 |

**Testing**:
- `Integration: List passkeys → returns all non-revoked credentials for user`
- `Integration: Rename passkey → device_name updated`
- `Integration: Delete passkey → credential revoked, excluded from authentication`
- `Integration: Delete last passkey → 400 "cannot_remove_last_credential" (prevent lockout)`

---

## Phase 4: Magic Links & OTP

### Purpose
Implement magic link and one-time passcode authentication as fallback methods for devices that don't support passkeys or for initial account setup before passkey registration. After this phase, users can log in via email link or 6-digit code sent to email or SMS.

### Tasks

#### 4.1 — Magic Link Authentication

**What**: Generate and verify time-limited, single-use magic links delivered via email.

**Design**:

```go
// internal/service/magiclink.go

// RequestMagicLink generates a token, stores token_hash in magic_links table,
// and sends the link via email. Token is 32 bytes crypto/rand, base64url-encoded.
// Link format: {base_url}/auth/magic-link?token={token}
// Default TTL: 10 minutes. Max 3 active links per email per 10-minute window.
func (s *MagicLinkService) RequestMagicLink(ctx context.Context, tenantID uuid.UUID,
    email string, redirectURL *string) error

// VerifyMagicLink validates the token, marks it consumed, and returns the user.
// Creates user if not exists (registration flow).
func (s *MagicLinkService) VerifyMagicLink(ctx context.Context, tenantID uuid.UUID,
    token string) (*domain.User, error)
```

| Method | Path | Request Body | Response | Status |
|--------|------|-------------|----------|--------|
| POST | `/api/v1/auth/magic-link` | `{email, redirect_url?}` | `{message: "magic link sent"}` | 200 |
| POST | `/api/v1/auth/magic-link/verify` | `{token}` | `{user, session_token, refresh_token}` | 200 |

**Testing**:
- `Integration: RequestMagicLink → magic_link row created, email sent (mocked)`
- `Integration: VerifyMagicLink with valid token → user returned, token consumed`
- `Integration: VerifyMagicLink with expired token → 400 "token_expired"`
- `Integration: VerifyMagicLink with consumed token → 400 "token_already_used"`
- `Integration: RequestMagicLink 4 times in 10min for same email → 429 rate limited`
- `Integration: VerifyMagicLink with non-existent user email → user auto-created with status=pending`

#### 4.2 — OTP (Email and SMS)

**What**: Generate 6-digit OTP codes delivered via email or SMS with attempt limiting.

**Design**:

Migration 004 — OTP codes table:

```sql
-- 004_otp_codes.up.sql
CREATE TABLE otp_codes (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id   UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    user_id     UUID REFERENCES users(id) ON DELETE CASCADE,
    delivery    VARCHAR(8) NOT NULL CHECK (delivery IN ('email','sms')),
    destination VARCHAR(320) NOT NULL,
    code_hash   VARCHAR(128) NOT NULL,
    purpose     VARCHAR(32) NOT NULL DEFAULT 'login'
                    CHECK (purpose IN ('login','step_up','email_verify','phone_verify')),
    attempts    SMALLINT NOT NULL DEFAULT 0,
    max_attempts SMALLINT NOT NULL DEFAULT 5,
    ip_address  INET,
    expires_at  TIMESTAMPTZ NOT NULL,
    consumed_at TIMESTAMPTZ,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_otp_codes_lookup ON otp_codes (tenant_id, destination, purpose) WHERE consumed_at IS NULL;
```

```go
// internal/service/otp.go

type SMSProvider interface {
    Send(ctx context.Context, to, message string) error
}

// RequestOTP generates a 6-digit code (crypto/rand), stores code_hash,
// and delivers via email or SMS. Default TTL: 5 minutes. Max 5 attempts.
func (s *OTPService) RequestOTP(ctx context.Context, tenantID uuid.UUID,
    delivery string, destination string, purpose string) error

// VerifyOTP checks the code against stored hash.
// Increments attempt counter on each call. After max_attempts, returns 429.
func (s *OTPService) VerifyOTP(ctx context.Context, tenantID uuid.UUID,
    destination string, code string, purpose string) (*domain.User, error)
```

| Method | Path | Request Body | Response | Status |
|--------|------|-------------|----------|--------|
| POST | `/api/v1/auth/otp` | `{delivery:"email"\|"sms", destination, purpose?}` | `{message: "code sent"}` | 200 |
| POST | `/api/v1/auth/otp/verify` | `{destination, code, purpose?}` | `{user, session_token, refresh_token}` | 200 |

**Testing**:
- `Integration: RequestOTP email → otp_codes row created, email sent`
- `Integration: VerifyOTP correct code → user returned, code consumed`
- `Integration: VerifyOTP wrong code → 400, attempt counter incremented`
- `Integration: VerifyOTP after 5 wrong attempts → 429 "max_attempts_exceeded"`
- `Integration: VerifyOTP expired code → 400 "code_expired"`
- `Unit: generated code is exactly 6 digits, uniformly distributed`

#### 4.3 — Rate Limiting Middleware

**What**: Token-bucket rate limiter backed by the rate_limit_buckets table, applied per tenant + action + key.

**Design**:

Migration 005 — rate limiting:

```sql
-- 005_rate_limiting.up.sql
CREATE TABLE rate_limit_buckets (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id   UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    bucket_key  VARCHAR(512) NOT NULL,
    action_type VARCHAR(32) NOT NULL CHECK (action_type IN (
        'magic_link','otp_email','otp_sms','login_attempt','registration','password_reset')),
    token_count SMALLINT NOT NULL DEFAULT 0,
    max_tokens  SMALLINT NOT NULL DEFAULT 5,
    window_start TIMESTAMPTZ NOT NULL DEFAULT now(),
    window_seconds INTEGER NOT NULL DEFAULT 600,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE UNIQUE INDEX idx_rate_limit_key ON rate_limit_buckets (tenant_id, bucket_key, action_type);
```

```go
// internal/service/ratelimit.go

// Check returns true if the action is allowed, false if rate limited.
// Key format: "{action_type}:{identifier}" e.g. "otp_email:user@example.com"
func (s *RateLimitService) Check(ctx context.Context, tenantID uuid.UUID,
    action string, key string) (allowed bool, retryAfter int, err error)
```

**Testing**:
- `Integration: 5 requests within window → all allowed`
- `Integration: 6th request within window → rate limited, returns retryAfter seconds`
- `Integration: request after window expires → allowed (bucket reset)`

---

## Phase 5: Session Management & JWT

### Purpose
Implement session lifecycle with short-lived JWTs and refresh token rotation per RFC 7519, RFC 8725, and OAuth 2.1 best practices. After this phase, all authentication methods (passkey, magic link, OTP) produce JWT access tokens and rotating refresh tokens with device tracking.

### Tasks

#### 5.1 — JWT Issuance and Validation

**What**: Issue ES256-signed access tokens and validate them in middleware.

**Design**:

```go
// internal/service/jwt.go

type Claims struct {
    jwt.RegisteredClaims
    TenantID    string `json:"tid"`
    Email       string `json:"email"`
    EmailVerified bool `json:"email_verified"`
    AuthMethod  string `json:"amr"`  // passkey, magic_link, otp_email, otp_sms
    SessionID   string `json:"sid"`
}

// Issue creates a signed JWT access token.
// Per RFC 8725: validates algorithm, sets iss/sub/aud/exp/iat/jti.
// Default TTL: 15 minutes.
func (s *JWTService) Issue(ctx context.Context, user *domain.User,
    session *domain.Session) (string, error)

// Validate parses and validates a JWT.
// Checks: signature, expiration, issuer, algorithm allowlist (ES256 only).
func (s *JWTService) Validate(ctx context.Context, tokenString string) (*Claims, error)
```

JWKS endpoint for downstream OIDC consumers:

| Method | Path | Response | Status |
|--------|------|----------|--------|
| GET | `/.well-known/jwks.json` | `{keys: [{kty, crv, x, y, kid, use, alg}]}` | 200 |

**Testing**:
- `Unit: Issue → valid JWT with correct claims, signed with ES256`
- `Unit: Validate with valid token → returns claims`
- `Unit: Validate with expired token → error "token_expired"`
- `Unit: Validate with wrong algorithm (RS256 when ES256 expected) → error per RFC 8725`
- `Unit: Validate with tampered payload → error "invalid_signature"`

#### 5.2 — Session and Refresh Token Storage

**What**: Session and refresh_token tables and repository.

**Design**:

Migration 006 — sessions and refresh tokens (from data-model-suggestion-1):

```sql
-- 006_sessions.up.sql
CREATE TABLE devices (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    fingerprint_hash VARCHAR(128) NOT NULL,
    device_type     VARCHAR(16) CHECK (device_type IN ('desktop','mobile','tablet','unknown')),
    os_family       VARCHAR(64),
    browser_family  VARCHAR(64),
    friendly_name   VARCHAR(255),
    trust_level     VARCHAR(16) NOT NULL DEFAULT 'unknown'
                        CHECK (trust_level IN ('trusted','known','unknown','blocked')),
    first_seen_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
    last_seen_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE UNIQUE INDEX idx_devices_user_fingerprint ON devices (user_id, fingerprint_hash);

CREATE TABLE sessions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    device_id       UUID REFERENCES devices(id),
    auth_method     VARCHAR(32) NOT NULL,
    ip_address      INET,
    user_agent      TEXT,
    country_code    CHAR(2),
    last_active_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    expires_at      TIMESTAMPTZ NOT NULL,
    revoked_at      TIMESTAMPTZ,
    revoke_reason   VARCHAR(64),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_sessions_user ON sessions (user_id) WHERE revoked_at IS NULL;

CREATE TABLE refresh_tokens (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    session_id  UUID NOT NULL REFERENCES sessions(id) ON DELETE CASCADE,
    token_hash  VARCHAR(128) NOT NULL UNIQUE,
    family_id   UUID NOT NULL,
    generation  INTEGER NOT NULL DEFAULT 1,
    expires_at  TIMESTAMPTZ NOT NULL,
    consumed_at TIMESTAMPTZ,
    revoked_at  TIMESTAMPTZ,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_refresh_tokens_family ON refresh_tokens (family_id);
```

**Testing**:
- `Integration: Create session → stored with auth_method and device`
- `Integration: List active sessions for user → returns only non-revoked, non-expired`
- `Integration: Revoke session → revoked_at set, associated refresh tokens revoked`

#### 5.3 — Refresh Token Rotation

**What**: Implement refresh token rotation with reuse detection per OAuth 2.1 draft.

**Design**:

```go
// internal/service/session.go

// CreateSession creates a session and issues initial refresh token.
// Returns access_token (JWT) and refresh_token (opaque, 32 bytes base64url).
func (s *SessionService) CreateSession(ctx context.Context, tenantID uuid.UUID,
    user *domain.User, authMethod string, r *http.Request) (
    accessToken string, refreshToken string, err error)

// RefreshSession consumes the current refresh token, issues a new one
// (same family_id, generation+1), and issues a new access token.
// If a consumed refresh token is reused (reuse detection), revoke ALL tokens
// in the family — this indicates a stolen token per OAuth 2.1 §6.1.
func (s *SessionService) RefreshSession(ctx context.Context,
    refreshToken string) (newAccessToken string, newRefreshToken string, err error)

// RevokeSession revokes a session and all its refresh tokens.
func (s *SessionService) RevokeSession(ctx context.Context,
    tenantID uuid.UUID, sessionID uuid.UUID) error

// ListSessions returns active sessions for a user (for device management UI).
func (s *SessionService) ListSessions(ctx context.Context,
    tenantID uuid.UUID, userID uuid.UUID) ([]*domain.Session, error)
```

| Method | Path | Request Body | Response | Status |
|--------|------|-------------|----------|--------|
| POST | `/api/v1/auth/refresh` | `{refresh_token}` | `{access_token, refresh_token}` | 200 |
| GET | `/api/v1/sessions` | — | `[{id, device, auth_method, ip, last_active, created_at}]` | 200 |
| DELETE | `/api/v1/sessions/{id}` | — | — | 204 |

**Testing**:
- `Integration: RefreshSession with valid token → new access+refresh tokens, old consumed`
- `Integration: RefreshSession with consumed token (reuse) → all family tokens revoked, 401`
- `Integration: RefreshSession with expired token → 401 "refresh_token_expired"`
- `Integration: ListSessions → returns sessions with device info`
- `Integration: RevokeSession → session and all refresh tokens revoked`

#### 5.4 — Auth Middleware

**What**: JWT validation middleware that protects API endpoints and injects user context.

**Design**:

```go
// internal/middleware/auth.go

// Authenticate validates the Bearer token from the Authorization header.
// Injects *domain.User and *service.Claims into request context.
// Returns 401 if token is missing, invalid, or expired.
func Authenticate(jwtService *service.JWTService) func(http.Handler) http.Handler

// UserFromContext retrieves the authenticated user from context.
func UserFromContext(ctx context.Context) *domain.User
```

**Testing**:
- `Unit: request with valid Bearer token → user in context, handler called`
- `Unit: request with no Authorization header → 401`
- `Unit: request with expired token → 401 "token_expired"`
- `Unit: request with malformed token → 401 "invalid_token"`

---

## Phase 6: OAuth 2.0 Social Login

### Purpose
Implement OAuth 2.0 social login for Google, Apple, and GitHub. After this phase, users can sign in with their existing social accounts, which are linked to their passkey-auth identity. Social login serves as an onboarding path before users register a passkey.

### Tasks

#### 6.1 — OAuth Provider Configuration

**What**: Store and manage OAuth provider configurations per tenant.

**Design**:

Migration 007 — OAuth tables (from data-model-suggestion-1):

```sql
-- 007_oauth.up.sql
CREATE TABLE oauth_providers (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id               UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    provider_type           VARCHAR(32) NOT NULL,
    client_id               VARCHAR(512) NOT NULL,
    client_secret_encrypted BYTEA NOT NULL,
    authorization_url       TEXT,
    token_url               TEXT,
    userinfo_url            TEXT,
    jwks_url                TEXT,
    scopes                  TEXT[] DEFAULT '{openid,profile,email}',
    is_enabled              BOOLEAN NOT NULL DEFAULT TRUE,
    created_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, provider_type)
);

CREATE TABLE oauth_identities (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id                 UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    provider_id             UUID NOT NULL REFERENCES oauth_providers(id) ON DELETE CASCADE,
    provider_user_id        VARCHAR(512) NOT NULL,
    access_token_encrypted  BYTEA,
    refresh_token_encrypted BYTEA,
    token_expires_at        TIMESTAMPTZ,
    profile_data            TEXT,
    created_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (provider_id, provider_user_id)
);
```

**Testing**:
- `Integration: Create OAuth provider → stored with encrypted client_secret`
- `Integration: List providers for tenant → returns enabled providers`

#### 6.2 — OAuth Authorization Code Flow with PKCE

**What**: Implement the full OAuth 2.0 Authorization Code flow with PKCE (RFC 7636) for social login.

**Design**:

```go
// internal/service/oauth.go

// BeginOAuth generates a state parameter, PKCE code_verifier/challenge,
// stores them in a short-lived session, and returns the authorization URL.
func (s *OAuthService) BeginOAuth(ctx context.Context, tenantID uuid.UUID,
    providerType string, redirectURL string) (authorizationURL string, state string, err error)

// CompleteOAuth exchanges the authorization code for tokens, fetches user info,
// finds or creates the user, links the OAuth identity, and creates a session.
// Per RFC 7636: code_verifier must be 43-128 chars of [A-Z]/[a-z]/[0-9]/-._~
func (s *OAuthService) CompleteOAuth(ctx context.Context, tenantID uuid.UUID,
    providerType string, code string, state string) (
    *domain.User, string, string, error) // user, access_token, refresh_token
```

Built-in provider configurations (endpoints pre-configured, tenant supplies client_id/secret):

| Provider | Authorization URL | Token URL | UserInfo URL |
|----------|------------------|-----------|-------------|
| Google | `accounts.google.com/o/oauth2/v2/auth` | `oauth2.googleapis.com/token` | `openidconnect.googleapis.com/v1/userinfo` |
| Apple | `appleid.apple.com/auth/authorize` | `appleid.apple.com/auth/token` | (from id_token) |
| GitHub | `github.com/login/oauth/authorize` | `github.com/login/oauth/access_token` | `api.github.com/user` |

| Method | Path | Request Body | Response | Status |
|--------|------|-------------|----------|--------|
| GET | `/api/v1/auth/oauth/{provider}/authorize` | query: `redirect_url` | redirect to provider | 302 |
| GET | `/api/v1/auth/oauth/{provider}/callback` | query: `code, state` | `{user, session_token, refresh_token}` | 200 |

**Testing**:
- `Integration (mocked provider): BeginOAuth → returns valid authorization URL with PKCE challenge`
- `Integration (mocked provider): CompleteOAuth with valid code → user created, OAuth identity linked`
- `Integration (mocked provider): CompleteOAuth for existing user email → identity linked to existing user`
- `Integration: CompleteOAuth with invalid state → 400 "invalid_state"`
- `Unit: PKCE code_verifier is 43 chars of unreserved chars per RFC 7636 §4.1`

---

## Phase 7: OIDC Provider

### Purpose
Make the SDK act as an OpenID Connect provider so downstream applications can authenticate users via standard OIDC discovery. After this phase, any OIDC-compatible application can integrate with the SDK using standard libraries (e.g., `next-auth`, `passport-openidconnect`) without custom API integration.

### Tasks

#### 7.1 — OIDC Discovery and JWKS

**What**: Implement the `.well-known/openid-configuration` discovery endpoint per OpenID Connect Discovery 1.0.

**Design**:

| Method | Path | Response | Status |
|--------|------|----------|--------|
| GET | `/.well-known/openid-configuration` | OIDC discovery document | 200 |

```json
{
  "issuer": "https://auth.example.com",
  "authorization_endpoint": "https://auth.example.com/oauth2/authorize",
  "token_endpoint": "https://auth.example.com/oauth2/token",
  "userinfo_endpoint": "https://auth.example.com/oauth2/userinfo",
  "jwks_uri": "https://auth.example.com/.well-known/jwks.json",
  "scopes_supported": ["openid", "profile", "email"],
  "response_types_supported": ["code"],
  "grant_types_supported": ["authorization_code", "refresh_token"],
  "subject_types_supported": ["public"],
  "id_token_signing_alg_values_supported": ["ES256"],
  "token_endpoint_auth_methods_supported": ["client_secret_basic", "client_secret_post"],
  "code_challenge_methods_supported": ["S256"]
}
```

**Testing**:
- `Integration: GET /.well-known/openid-configuration → valid JSON with all required fields`
- `Integration: GET /.well-known/jwks.json → returns public key matching signing key`

#### 7.2 — Authorization Code Grant for OIDC Clients

**What**: Implement the authorization endpoint and token endpoint for registered OIDC clients.

**Design**:

Migration 008 — OIDC clients:

```sql
-- 008_oidc_clients.up.sql
CREATE TABLE oidc_clients (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    client_id       VARCHAR(128) NOT NULL UNIQUE,
    client_secret_hash VARCHAR(128) NOT NULL,
    name            VARCHAR(255) NOT NULL,
    redirect_uris   TEXT[] NOT NULL,
    grant_types     TEXT[] NOT NULL DEFAULT '{authorization_code}',
    scopes          TEXT[] NOT NULL DEFAULT '{openid,profile,email}',
    is_public       BOOLEAN NOT NULL DEFAULT FALSE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE oauth_authorization_codes (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    client_id       VARCHAR(128) NOT NULL,
    code_hash       VARCHAR(128) NOT NULL UNIQUE,
    redirect_uri    TEXT NOT NULL,
    scopes          TEXT[] NOT NULL,
    code_challenge  VARCHAR(128),
    code_challenge_method VARCHAR(8),
    nonce           VARCHAR(255),
    expires_at      TIMESTAMPTZ NOT NULL,
    consumed_at     TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

| Method | Path | Description |
|--------|------|-------------|
| GET | `/oauth2/authorize` | Authorization endpoint — shows consent screen, issues authorization code |
| POST | `/oauth2/token` | Token endpoint — exchanges code for access_token + id_token + refresh_token |
| GET | `/oauth2/userinfo` | UserInfo endpoint — returns claims for the authenticated user |

ID token claims per OpenID Connect Core 1.0 §2:
```go
type IDTokenClaims struct {
    jwt.RegisteredClaims
    Email         string `json:"email"`
    EmailVerified bool   `json:"email_verified"`
    Name          string `json:"name,omitempty"`
    Picture       string `json:"picture,omitempty"`
    Nonce         string `json:"nonce,omitempty"`
    AuthTime      int64  `json:"auth_time"`
    AMR           []string `json:"amr"` // authentication method reference
}
```

**Testing**:
- `Integration: Full OIDC flow → authorize → callback → token → id_token contains correct claims`
- `Integration: Token request with wrong client_secret → 401`
- `Integration: Token request with already-consumed code → 400, all tokens for code revoked`
- `Integration: PKCE required for public clients → rejects token request without code_verifier`
- `Integration: UserInfo with valid access_token → returns user claims`

---

## Phase 8: Enterprise SSO (SAML 2.0 + SCIM 2.0)

### Purpose
Implement SAML 2.0 Service Provider functionality and SCIM 2.0 provisioning endpoints. After this phase, enterprise customers can configure their corporate IdP (Okta, Azure AD, OneLogin) for SSO, and user provisioning syncs automatically. This is the key differentiator vs. Hanko (no SAML/SCIM in open-source tier).

### Tasks

#### 8.1 — SAML 2.0 Service Provider

**What**: Implement SAML SP metadata, AuthnRequest generation, and assertion validation using the crewjam/saml library.

**Design**:

Migration 009 — SAML tables:

```sql
-- 009_saml.up.sql
CREATE TABLE saml_identity_providers (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id               UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    entity_id               VARCHAR(1024) NOT NULL,
    metadata_xml            TEXT NOT NULL,
    sso_url                 TEXT NOT NULL,
    slo_url                 TEXT,
    certificate_pem         TEXT NOT NULL,
    name_id_format          VARCHAR(255) NOT NULL DEFAULT 'urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress',
    attribute_mapping       TEXT,
    sign_requests           BOOLEAN NOT NULL DEFAULT TRUE,
    want_assertions_signed  BOOLEAN NOT NULL DEFAULT TRUE,
    is_enabled              BOOLEAN NOT NULL DEFAULT TRUE,
    created_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, entity_id)
);

CREATE TABLE saml_assertions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    idp_id          UUID NOT NULL REFERENCES saml_identity_providers(id) ON DELETE CASCADE,
    user_id         UUID REFERENCES users(id) ON DELETE SET NULL,
    assertion_id    VARCHAR(512) NOT NULL,
    name_id         VARCHAR(512) NOT NULL,
    session_index   VARCHAR(255),
    not_on_or_after TIMESTAMPTZ NOT NULL,
    raw_assertion_hash VARCHAR(128),
    ip_address      INET,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE UNIQUE INDEX idx_saml_assertions_replay ON saml_assertions (idp_id, assertion_id);
```

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/v1/saml/metadata` | SP metadata XML for IdP configuration |
| POST | `/api/v1/saml/sso` | ACS endpoint — receives SAML Response from IdP |
| GET | `/api/v1/saml/login/{idp_id}` | Initiates SP-initiated SSO (redirects to IdP) |

```go
// internal/service/saml.go

// ProcessAssertion validates a SAML assertion:
// 1. Verify XML signature against IdP certificate
// 2. Check NotBefore/NotOnOrAfter time bounds
// 3. Verify Audience matches our entity ID
// 4. Check assertion_id for replay (unique index)
// 5. Extract NameID (email) and mapped attributes
// 6. Find or create user, create session
func (s *SAMLService) ProcessAssertion(ctx context.Context, tenantID uuid.UUID,
    idpID uuid.UUID, samlResponse string) (*domain.User, string, string, error)
```

**Testing**:
- `Integration: GET /saml/metadata → valid XML with SP entity ID, ACS URL, certificate`
- `Integration (mocked IdP): POST /saml/sso with valid assertion → user authenticated`
- `Integration: assertion replay (same assertion_id) → 400 "assertion_replayed"`
- `Integration: expired assertion → 400 "assertion_expired"`
- `Integration: invalid signature → 401 "invalid_signature"`

#### 8.2 — SCIM 2.0 Provisioning

**What**: Implement SCIM 2.0 endpoints (RFC 7643, RFC 7644) for user and group provisioning from enterprise IdPs.

**Design**:

Migration 010 — SCIM tables:

```sql
-- 010_scim.up.sql
CREATE TABLE scim_directories (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    bearer_token_hash VARCHAR(128) NOT NULL,
    is_enabled      BOOLEAN NOT NULL DEFAULT TRUE,
    last_sync_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE scim_groups (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    directory_id    UUID NOT NULL REFERENCES scim_directories(id) ON DELETE CASCADE,
    external_id     VARCHAR(255),
    display_name    VARCHAR(255) NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE scim_group_memberships (
    group_id UUID NOT NULL REFERENCES scim_groups(id) ON DELETE CASCADE,
    user_id  UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (group_id, user_id)
);
```

SCIM 2.0 endpoints per RFC 7644:

| Method | Path | Description |
|--------|------|-------------|
| GET | `/scim/v2/Users` | List/filter users |
| GET | `/scim/v2/Users/{id}` | Get user by SCIM ID |
| POST | `/scim/v2/Users` | Create user |
| PUT | `/scim/v2/Users/{id}` | Replace user |
| PATCH | `/scim/v2/Users/{id}` | Partial update user |
| DELETE | `/scim/v2/Users/{id}` | Deactivate user |
| GET | `/scim/v2/Groups` | List groups |
| POST | `/scim/v2/Groups` | Create group |
| PATCH | `/scim/v2/Groups/{id}` | Update group membership |
| GET | `/scim/v2/ServiceProviderConfig` | SCIM capabilities |
| GET | `/scim/v2/Schemas` | SCIM schema definitions |

SCIM User resource maps to domain.User + user_profiles table. The `externalId` field maps to `users.external_id`.

**Testing**:
- `Integration: POST /scim/v2/Users → user created with external_id, SCIM response with id+meta`
- `Integration: PATCH /scim/v2/Users/{id} with active:false → user status=deactivated`
- `Integration: GET /scim/v2/Users?filter=userName eq "x" → filtered list per RFC 7644 §3.4.2`
- `Integration: POST /scim/v2/Groups → group created`
- `Integration: PATCH /scim/v2/Groups/{id} add member → membership created`
- `Integration: Request without valid Bearer token → 401`

---

## Phase 9: Admin API & Dashboard

### Purpose
Build the admin API and React dashboard for tenant administrators to manage users, view authentication analytics, and configure auth methods. After this phase, admins have a web-based console for user management, method adoption metrics, and failed-attempt monitoring.

### Tasks

#### 9.1 — Admin API Endpoints

**What**: Protected admin endpoints for user management, analytics, and configuration.

**Design**:

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/v1/admin/stats` | Dashboard stats: total users, daily active, method breakdown |
| GET | `/api/v1/admin/events` | Paginated audit event log with filters |
| GET | `/api/v1/admin/users` | Paginated user list with search and filters |
| PATCH | `/api/v1/admin/users/{id}` | Admin user update (suspend, change status) |
| DELETE | `/api/v1/admin/users/{id}` | Admin user deletion |
| GET | `/api/v1/admin/analytics/methods` | Auth method adoption rates over time |
| GET | `/api/v1/admin/analytics/funnel` | Login funnel drop-off analysis |

Migration 011 — auth events (from data-model-suggestion-1):

```sql
-- 011_auth_events.up.sql
CREATE TABLE auth_events (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id   UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    user_id     UUID REFERENCES users(id) ON DELETE SET NULL,
    session_id  UUID REFERENCES sessions(id) ON DELETE SET NULL,
    event_type  VARCHAR(64) NOT NULL,
    auth_method VARCHAR(32),
    ip_address  INET,
    user_agent  TEXT,
    country_code CHAR(2),
    device_id   UUID REFERENCES devices(id),
    risk_score  REAL CHECK (risk_score >= 0 AND risk_score <= 100),
    risk_factors TEXT,
    metadata    TEXT,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_auth_events_tenant_time ON auth_events (tenant_id, created_at DESC);
CREATE INDEX idx_auth_events_user ON auth_events (user_id, created_at DESC);
CREATE INDEX idx_auth_events_type ON auth_events (event_type, created_at DESC);
```

Stats response:
```go
type DashboardStats struct {
    TotalUsers       int64                    `json:"total_users"`
    ActiveUsersToday int64                    `json:"active_users_today"`
    ActiveUsers7d    int64                    `json:"active_users_7d"`
    MethodBreakdown  map[string]int64         `json:"method_breakdown"` // passkey: N, magic_link: N, ...
    FailedAttempts24h int64                   `json:"failed_attempts_24h"`
    PasskeyAdoption  float64                  `json:"passkey_adoption_pct"`
}
```

**Testing**:
- `Integration: GET /admin/stats → returns populated stats for tenant`
- `Integration: GET /admin/events?event_type=login.failed → filtered event list`
- `Integration: PATCH /admin/users/{id} status=suspended → user suspended`
- `Integration: Admin endpoints require admin role → 403 for non-admin users`

#### 9.2 — React Admin Dashboard

**What**: SPA dashboard embedded in the Go binary via `embed`, served at `/admin`.

**Design**:

```
admin-ui/
├── src/
│   ├── App.tsx
│   ├── pages/
│   │   ├── Dashboard.tsx          # Stats overview
│   │   ├── Users.tsx              # User list with search
│   │   ├── UserDetail.tsx         # Single user view with sessions/credentials
│   │   ├── Events.tsx             # Audit event log
│   │   └── Settings.tsx           # Tenant settings, OAuth providers, SAML config
│   ├── components/
│   │   ├── StatsCard.tsx
│   │   ├── MethodChart.tsx        # Auth method adoption over time
│   │   ├── EventTable.tsx
│   │   └── UserTable.tsx
│   └── api/
│       └── client.ts              # Typed API client for admin endpoints
├── package.json
└── vite.config.ts
```

```go
// cmd/server/main.go — embed admin UI
//go:embed admin-ui/dist
var adminUI embed.FS

// Serve at /admin with SPA fallback for client-side routing
r.Handle("/admin/*", http.FileServer(http.FS(adminUI)))
```

**Testing**:
- `E2E: Navigate to /admin → dashboard loads, stats display`
- `E2E: Search users → results filter in real time`
- `E2E: Click user → detail view shows sessions and credentials`

---

## Phase 10: Client SDKs

### Purpose
Provide TypeScript and Python client SDKs that wrap the REST API, making integration as simple as `npm install @passkey-auth/sdk` or `pip install passkey-auth`. Auto-generated from the OpenAPI spec to ensure consistency.

### Tasks

#### 10.1 — OpenAPI Specification

**What**: Complete OpenAPI 3.1 spec covering all API endpoints, used for SDK generation and interactive docs.

**Design**:

File: `api/openapi.yaml`

The spec is hand-maintained (not generated) to ensure clean naming and documentation. It covers all endpoints from Phases 2-9 with:
- Request/response schemas using `$ref` components
- Standard error response schema
- OAuth 2.0 security scheme for protected endpoints
- Bearer token security scheme for SCIM
- Examples for each endpoint

Serve interactive docs at `/docs` using Swagger UI or Redoc embedded in the Go binary.

**Testing**:
- `Unit: openapi.yaml validates against OpenAPI 3.1 schema (spectral lint)`
- `Unit: All API endpoints in codebase have matching paths in openapi.yaml`

#### 10.2 — TypeScript SDK

**What**: npm package `@passkey-auth/sdk` auto-generated from OpenAPI spec via openapi-generator.

**Design**:

```
sdk/typescript/
├── src/
│   ├── index.ts               # Re-exports
│   ├── client.ts              # PasskeyAuthClient class
│   ├── types.ts               # Generated types
│   └── webauthn.ts            # Browser WebAuthn helpers (navigator.credentials wrappers)
├── package.json
├── tsconfig.json
└── tests/
```

```typescript
// sdk/typescript/src/client.ts
export class PasskeyAuthClient {
  constructor(options: { baseURL: string; tenantId: string });

  // Passkey flows
  async registerPasskey(userId: string): Promise<Credential>;
  async authenticatePasskey(email?: string): Promise<AuthResult>;

  // Magic link
  async sendMagicLink(email: string): Promise<void>;
  async verifyMagicLink(token: string): Promise<AuthResult>;

  // OTP
  async sendOTP(delivery: 'email' | 'sms', destination: string): Promise<void>;
  async verifyOTP(destination: string, code: string): Promise<AuthResult>;

  // Session
  async refreshSession(refreshToken: string): Promise<AuthResult>;
  async listSessions(): Promise<Session[]>;
  async revokeSession(sessionId: string): Promise<void>;

  // OAuth
  async getOAuthURL(provider: string, redirectURL: string): Promise<string>;
}

interface AuthResult {
  user: User;
  accessToken: string;
  refreshToken: string;
}
```

**Testing**:
- `Unit: PasskeyAuthClient constructor validates baseURL format`
- `Integration (mocked server): registerPasskey → calls begin/finish endpoints`
- `Integration (mocked server): sendMagicLink → calls /auth/magic-link endpoint`
- `Unit: SDK types match OpenAPI schema definitions`

#### 10.3 — Python SDK

**What**: pip package `passkey-auth` auto-generated from OpenAPI spec.

**Design**:

```
sdk/python/
├── src/passkey_auth/
│   ├── __init__.py
│   ├── client.py             # PasskeyAuthClient class
│   └── types.py              # Generated Pydantic models
├── pyproject.toml
└── tests/
```

```python
# sdk/python/src/passkey_auth/client.py
class PasskeyAuthClient:
    def __init__(self, base_url: str, tenant_id: str): ...
    def send_magic_link(self, email: str) -> None: ...
    def verify_magic_link(self, token: str) -> AuthResult: ...
    def send_otp(self, delivery: str, destination: str) -> None: ...
    def verify_otp(self, destination: str, code: str) -> AuthResult: ...
    def refresh_session(self, refresh_token: str) -> AuthResult: ...
    def list_sessions(self) -> list[Session]: ...
    def revoke_session(self, session_id: str) -> None: ...
```

**Testing**:
- `Unit: client validates base_url format`
- `Integration (mocked server): send_magic_link → calls correct endpoint`
- `Unit: Pydantic models match OpenAPI schema definitions`

---

## Phase Summary & Dependencies

```
Phase 1: Foundation               ─── required by everything
    │
Phase 2: Core Identity            ─── requires Phase 1
    │
    ├── Phase 3: WebAuthn/Passkeys ─── requires Phase 2
    ├── Phase 4: Magic Links & OTP ─── requires Phase 2
    │
Phase 5: Sessions & JWT            ─── requires Phases 3 + 4
    │
    ├── Phase 6: OAuth Social Login ─── requires Phase 5
    ├── Phase 7: OIDC Provider      ─── requires Phase 5 (parallel with 6)
    │
Phase 8: Enterprise SSO            ─── requires Phase 5
    │
Phase 9: Admin API & Dashboard     ─── requires Phase 5 (can start after Phase 5)
    │
Phase 10: Client SDKs              ─── requires Phases 3-7 (API must be stable)
```

**Parallelism opportunities:**
- Phases 3 and 4 can be developed concurrently after Phase 2
- Phases 6 and 7 can be developed concurrently after Phase 5
- Phase 9 can begin after Phase 5, in parallel with Phases 6-8
- Phase 10 should wait until the API surface from Phases 3-7 is stable

---

## Definition of Done (per phase)

1. All tasks in the phase implemented.
2. All unit and integration tests pass (`make test`).
3. `golangci-lint run` passes with zero warnings.
4. Docker build succeeds (`make docker`).
5. Feature works end-to-end (manual smoke test or E2E test).
6. Database migrations run cleanly up and down.
7. New API endpoints documented in `api/openapi.yaml`.
8. New configuration options have defaults and are documented in the config struct.
9. No secrets (keys, passwords, tokens) stored in plaintext — all sensitive values encrypted at rest or hashed.
10. Rate limiting applied to all public-facing authentication endpoints.
