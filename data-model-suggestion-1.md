# Data Model Suggestion 1: Normalized Relational Database (PostgreSQL)

## Overview

This model uses a fully normalized PostgreSQL relational schema designed for a passkey-first authentication SDK. Every entity is stored in a dedicated table with strict foreign-key relationships, enforced constraints, and explicit type columns. The design prioritises referential integrity, queryability, and compatibility with standard ORM tooling -- making it the natural choice for teams already running PostgreSQL and wanting a schema they can reason about, migrate, and audit using familiar SQL tools.

The schema covers the full scope of the Password-less Auth SDK: WebAuthn/passkey credential storage, magic link and OTP token management, OAuth 2.0/OIDC session handling, SAML 2.0 and SCIM 2.0 enterprise integration, device fingerprinting, risk scoring, admin analytics, and A/B testing infrastructure.

---

## Complete Schema Definition

### 1. Core Identity Tables

```sql
-- ============================================================
-- TENANTS (multi-tenant isolation)
-- ============================================================
CREATE TABLE tenants (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(63) NOT NULL UNIQUE,
    domain          VARCHAR(255),
    plan            VARCHAR(32) NOT NULL DEFAULT 'free'
                        CHECK (plan IN ('free', 'starter', 'pro', 'enterprise')),
    settings_json   TEXT,  -- tenant-level config overrides (stored as text, parsed app-side)
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    deleted_at      TIMESTAMPTZ
);

CREATE INDEX idx_tenants_slug ON tenants (slug);
CREATE INDEX idx_tenants_domain ON tenants (domain);

-- ============================================================
-- USERS
-- ============================================================
CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    external_id     VARCHAR(255),           -- SCIM externalId
    email           VARCHAR(320) NOT NULL,   -- RFC 5321 max length
    email_verified  BOOLEAN NOT NULL DEFAULT FALSE,
    phone           VARCHAR(20),
    phone_verified  BOOLEAN NOT NULL DEFAULT FALSE,
    display_name    VARCHAR(255),
    avatar_url      TEXT,
    locale          VARCHAR(10) DEFAULT 'en',
    status          VARCHAR(16) NOT NULL DEFAULT 'active'
                        CHECK (status IN ('active', 'suspended', 'deactivated', 'pending')),
    password_hash   VARCHAR(255),           -- deprecated legacy; nullable
    password_set_at TIMESTAMPTZ,
    migration_nudge_shown_at TIMESTAMPTZ,   -- tracks passkey adoption nudge
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    deleted_at      TIMESTAMPTZ,
    UNIQUE (tenant_id, email)
);

CREATE INDEX idx_users_tenant ON users (tenant_id);
CREATE INDEX idx_users_email ON users (tenant_id, email);
CREATE INDEX idx_users_external_id ON users (tenant_id, external_id);
CREATE INDEX idx_users_status ON users (tenant_id, status);

-- ============================================================
-- USER PROFILES (extended attributes, SCIM-compatible)
-- ============================================================
CREATE TABLE user_profiles (
    user_id         UUID PRIMARY KEY REFERENCES users(id) ON DELETE CASCADE,
    given_name      VARCHAR(255),
    family_name     VARCHAR(255),
    middle_name     VARCHAR(255),
    honorific_prefix VARCHAR(16),
    honorific_suffix VARCHAR(16),
    nickname        VARCHAR(255),
    title           VARCHAR(255),           -- job title
    department      VARCHAR(255),
    organization    VARCHAR(255),
    timezone        VARCHAR(64),
    preferred_language VARCHAR(10),
    user_type       VARCHAR(64),            -- SCIM userType
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- ============================================================
-- USER ADDRESSES (SCIM multi-valued)
-- ============================================================
CREATE TABLE user_addresses (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    type            VARCHAR(16) NOT NULL DEFAULT 'work'
                        CHECK (type IN ('work', 'home', 'other')),
    street_address  TEXT,
    locality        VARCHAR(255),
    region          VARCHAR(255),
    postal_code     VARCHAR(32),
    country         CHAR(2),               -- ISO 3166-1 alpha-2
    is_primary      BOOLEAN NOT NULL DEFAULT FALSE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_user_addresses_user ON user_addresses (user_id);
```

### 2. WebAuthn / Passkey Credential Tables

```sql
-- ============================================================
-- WEBAUTHN CREDENTIALS (passkeys)
-- ============================================================
CREATE TABLE webauthn_credentials (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id             UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    credential_id       VARCHAR(1023) NOT NULL,  -- base64url-encoded credential ID
    public_key          TEXT NOT NULL,            -- base64url-encoded COSE public key
    public_key_alg      INTEGER NOT NULL,         -- COSE algorithm identifier (e.g. -7 for ES256)
    attestation_type    VARCHAR(32) NOT NULL DEFAULT 'none'
                            CHECK (attestation_type IN ('none', 'direct', 'indirect', 'enterprise')),
    attestation_object  TEXT,                     -- base64url-encoded CBOR attestation
    aaguid              CHAR(36) NOT NULL DEFAULT '00000000-0000-0000-0000-000000000000',
    sign_count          BIGINT NOT NULL DEFAULT 0,
    transports          VARCHAR(16)[] DEFAULT '{}',  -- e.g. {'internal', 'hybrid'}
    backup_eligible     BOOLEAN NOT NULL DEFAULT FALSE,
    backup_state        BOOLEAN NOT NULL DEFAULT FALSE,
    is_discoverable     BOOLEAN NOT NULL DEFAULT TRUE,  -- resident key / discoverable credential
    device_name         VARCHAR(255),             -- user-assigned friendly name
    last_used_at        TIMESTAMPTZ,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    revoked_at          TIMESTAMPTZ,
    UNIQUE (user_id, credential_id)
);

CREATE INDEX idx_webauthn_cred_user ON webauthn_credentials (user_id);
CREATE INDEX idx_webauthn_cred_id ON webauthn_credentials (credential_id);
CREATE INDEX idx_webauthn_aaguid ON webauthn_credentials (aaguid);

-- ============================================================
-- WEBAUTHN CHALLENGES (registration and authentication ceremonies)
-- ============================================================
CREATE TABLE webauthn_challenges (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    user_id         UUID REFERENCES users(id) ON DELETE CASCADE,  -- nullable for discoverable flows
    challenge       VARCHAR(512) NOT NULL,     -- base64url-encoded challenge
    ceremony_type   VARCHAR(16) NOT NULL
                        CHECK (ceremony_type IN ('registration', 'authentication')),
    rp_id           VARCHAR(255) NOT NULL,     -- relying party ID
    origin          VARCHAR(512) NOT NULL,     -- expected origin
    user_verification VARCHAR(16) NOT NULL DEFAULT 'preferred'
                        CHECK (user_verification IN ('required', 'preferred', 'discouraged')),
    expires_at      TIMESTAMPTZ NOT NULL,
    consumed_at     TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_webauthn_challenges_lookup ON webauthn_challenges (challenge, ceremony_type)
    WHERE consumed_at IS NULL;
CREATE INDEX idx_webauthn_challenges_expiry ON webauthn_challenges (expires_at)
    WHERE consumed_at IS NULL;
```

### 3. Magic Link and OTP Tables

```sql
-- ============================================================
-- MAGIC LINKS
-- ============================================================
CREATE TABLE magic_links (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    user_id         UUID REFERENCES users(id) ON DELETE CASCADE,
    email           VARCHAR(320) NOT NULL,
    token_hash      VARCHAR(128) NOT NULL,    -- SHA-256 of the token (never store plaintext)
    purpose         VARCHAR(32) NOT NULL DEFAULT 'login'
                        CHECK (purpose IN ('login', 'registration', 'email_verify', 'account_recovery')),
    redirect_url    TEXT,
    ip_address      INET,
    user_agent      TEXT,
    expires_at      TIMESTAMPTZ NOT NULL,
    consumed_at     TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_magic_links_token ON magic_links (token_hash) WHERE consumed_at IS NULL;
CREATE INDEX idx_magic_links_email ON magic_links (tenant_id, email);
CREATE INDEX idx_magic_links_expiry ON magic_links (expires_at) WHERE consumed_at IS NULL;

-- ============================================================
-- ONE-TIME PASSCODES (email, SMS, TOTP seed)
-- ============================================================
CREATE TABLE otp_codes (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    user_id         UUID REFERENCES users(id) ON DELETE CASCADE,
    delivery        VARCHAR(8) NOT NULL
                        CHECK (delivery IN ('email', 'sms')),
    destination     VARCHAR(320) NOT NULL,     -- email or phone number
    code_hash       VARCHAR(128) NOT NULL,     -- SHA-256 of the OTP
    purpose         VARCHAR(32) NOT NULL DEFAULT 'login'
                        CHECK (purpose IN ('login', 'step_up', 'email_verify', 'phone_verify')),
    attempts        SMALLINT NOT NULL DEFAULT 0,
    max_attempts    SMALLINT NOT NULL DEFAULT 5,
    ip_address      INET,
    expires_at      TIMESTAMPTZ NOT NULL,
    consumed_at     TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_otp_codes_lookup ON otp_codes (tenant_id, destination, purpose)
    WHERE consumed_at IS NULL;
CREATE INDEX idx_otp_codes_expiry ON otp_codes (expires_at) WHERE consumed_at IS NULL;

-- ============================================================
-- TOTP SEEDS (authenticator app enrollment)
-- ============================================================
CREATE TABLE totp_enrollments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    secret_encrypted BYTEA NOT NULL,           -- AES-256-GCM encrypted TOTP seed
    algorithm       VARCHAR(8) NOT NULL DEFAULT 'SHA1'
                        CHECK (algorithm IN ('SHA1', 'SHA256', 'SHA512')),
    digits          SMALLINT NOT NULL DEFAULT 6 CHECK (digits IN (6, 8)),
    period          SMALLINT NOT NULL DEFAULT 30,
    verified        BOOLEAN NOT NULL DEFAULT FALSE,
    recovery_codes_hash TEXT[],                -- array of hashed recovery codes
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    revoked_at      TIMESTAMPTZ,
    UNIQUE (user_id) -- one active TOTP enrollment per user; revoke old before adding new
);

CREATE INDEX idx_totp_user ON totp_enrollments (user_id) WHERE revoked_at IS NULL;
```

### 4. Session and Token Management

```sql
-- ============================================================
-- SESSIONS
-- ============================================================
CREATE TABLE sessions (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id           UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    user_id             UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    device_id           UUID REFERENCES devices(id),
    auth_method         VARCHAR(32) NOT NULL
                            CHECK (auth_method IN ('passkey', 'magic_link', 'otp_email',
                                'otp_sms', 'totp', 'social_oauth', 'saml', 'password')),
    ip_address          INET,
    user_agent          TEXT,
    country_code        CHAR(2),
    risk_score          REAL CHECK (risk_score >= 0 AND risk_score <= 100),
    step_up_verified_at TIMESTAMPTZ,          -- last step-up auth timestamp
    last_active_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    expires_at          TIMESTAMPTZ NOT NULL,
    revoked_at          TIMESTAMPTZ,
    revoke_reason       VARCHAR(64),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_sessions_user ON sessions (user_id) WHERE revoked_at IS NULL;
CREATE INDEX idx_sessions_device ON sessions (device_id);
CREATE INDEX idx_sessions_expiry ON sessions (expires_at) WHERE revoked_at IS NULL;

-- ============================================================
-- REFRESH TOKENS
-- ============================================================
CREATE TABLE refresh_tokens (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    session_id      UUID NOT NULL REFERENCES sessions(id) ON DELETE CASCADE,
    token_hash      VARCHAR(128) NOT NULL UNIQUE,  -- SHA-256 of refresh token
    family_id       UUID NOT NULL,                 -- rotation family for reuse detection
    generation      INTEGER NOT NULL DEFAULT 1,
    expires_at      TIMESTAMPTZ NOT NULL,
    consumed_at     TIMESTAMPTZ,
    revoked_at      TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_refresh_tokens_session ON refresh_tokens (session_id);
CREATE INDEX idx_refresh_tokens_family ON refresh_tokens (family_id);
CREATE INDEX idx_refresh_tokens_hash ON refresh_tokens (token_hash) WHERE revoked_at IS NULL;
```

### 5. Device Fingerprinting and Trust

```sql
-- ============================================================
-- DEVICES (known device registry)
-- ============================================================
CREATE TABLE devices (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id             UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    fingerprint_hash    VARCHAR(128) NOT NULL,    -- hash of device fingerprint components
    device_type         VARCHAR(16)
                            CHECK (device_type IN ('desktop', 'mobile', 'tablet', 'unknown')),
    os_family           VARCHAR(64),
    os_version          VARCHAR(32),
    browser_family      VARCHAR(64),
    browser_version     VARCHAR(32),
    screen_resolution   VARCHAR(16),              -- e.g. '1920x1080'
    timezone            VARCHAR(64),
    locale              VARCHAR(10),
    friendly_name       VARCHAR(255),             -- user-assigned name
    trust_level         VARCHAR(16) NOT NULL DEFAULT 'unknown'
                            CHECK (trust_level IN ('trusted', 'known', 'unknown', 'blocked')),
    first_seen_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    last_seen_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_devices_user ON devices (user_id);
CREATE INDEX idx_devices_fingerprint ON devices (fingerprint_hash);
CREATE UNIQUE INDEX idx_devices_user_fingerprint ON devices (user_id, fingerprint_hash);
```

### 6. OAuth 2.0 / OIDC and Social Login

```sql
-- ============================================================
-- OAUTH PROVIDERS (configured social / enterprise OIDC providers)
-- ============================================================
CREATE TABLE oauth_providers (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    provider_type   VARCHAR(32) NOT NULL
                        CHECK (provider_type IN ('google', 'apple', 'github', 'microsoft',
                            'facebook', 'twitter', 'linkedin', 'custom_oidc')),
    client_id       VARCHAR(512) NOT NULL,
    client_secret_encrypted BYTEA NOT NULL,
    authorization_url TEXT,                    -- for custom OIDC
    token_url       TEXT,
    userinfo_url    TEXT,
    jwks_url        TEXT,
    scopes          TEXT[] DEFAULT '{openid, profile, email}',
    is_enabled      BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, provider_type)
);

-- ============================================================
-- OAUTH IDENTITIES (linked social accounts)
-- ============================================================
CREATE TABLE oauth_identities (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id             UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    provider_id         UUID NOT NULL REFERENCES oauth_providers(id) ON DELETE CASCADE,
    provider_user_id    VARCHAR(512) NOT NULL,
    access_token_encrypted  BYTEA,
    refresh_token_encrypted BYTEA,
    token_expires_at    TIMESTAMPTZ,
    profile_data        TEXT,                  -- serialised provider profile
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (provider_id, provider_user_id)
);

CREATE INDEX idx_oauth_identities_user ON oauth_identities (user_id);

-- ============================================================
-- OAUTH AUTHORIZATION CODES (authorization code grant)
-- ============================================================
CREATE TABLE oauth_authorization_codes (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    client_id       VARCHAR(512) NOT NULL,
    code_hash       VARCHAR(128) NOT NULL UNIQUE,
    redirect_uri    TEXT NOT NULL,
    scopes          TEXT[] NOT NULL,
    code_challenge  VARCHAR(128),             -- PKCE
    code_challenge_method VARCHAR(8),
    nonce           VARCHAR(255),
    state           VARCHAR(255),
    expires_at      TIMESTAMPTZ NOT NULL,
    consumed_at     TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_oauth_codes_hash ON oauth_authorization_codes (code_hash)
    WHERE consumed_at IS NULL;
```

### 7. SAML 2.0 Enterprise SSO

```sql
-- ============================================================
-- SAML IDENTITY PROVIDERS
-- ============================================================
CREATE TABLE saml_identity_providers (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id               UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    entity_id               VARCHAR(1024) NOT NULL,
    metadata_xml            TEXT NOT NULL,
    sso_url                 TEXT NOT NULL,
    slo_url                 TEXT,
    certificate_pem         TEXT NOT NULL,
    name_id_format          VARCHAR(255) NOT NULL DEFAULT 'urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress',
    attribute_mapping       TEXT,              -- serialised JSON mapping
    sign_requests           BOOLEAN NOT NULL DEFAULT TRUE,
    want_assertions_signed  BOOLEAN NOT NULL DEFAULT TRUE,
    is_enabled              BOOLEAN NOT NULL DEFAULT TRUE,
    created_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, entity_id)
);

-- ============================================================
-- SAML ASSERTIONS (inbound assertion log)
-- ============================================================
CREATE TABLE saml_assertions (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    idp_id              UUID NOT NULL REFERENCES saml_identity_providers(id) ON DELETE CASCADE,
    user_id             UUID REFERENCES users(id) ON DELETE SET NULL,
    assertion_id        VARCHAR(512) NOT NULL,
    name_id             VARCHAR(512) NOT NULL,
    session_index       VARCHAR(255),
    not_before          TIMESTAMPTZ,
    not_on_or_after     TIMESTAMPTZ NOT NULL,
    attributes          TEXT,                  -- serialised attribute statement
    raw_assertion_hash  VARCHAR(128),          -- SHA-256 for replay detection
    ip_address          INET,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE UNIQUE INDEX idx_saml_assertions_replay ON saml_assertions (idp_id, assertion_id);
```

### 8. SCIM 2.0 Provisioning

```sql
-- ============================================================
-- SCIM DIRECTORY CONNECTIONS
-- ============================================================
CREATE TABLE scim_directories (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    bearer_token_hash VARCHAR(128) NOT NULL,   -- hashed SCIM bearer token
    base_url        TEXT,
    is_enabled      BOOLEAN NOT NULL DEFAULT TRUE,
    last_sync_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- ============================================================
-- SCIM GROUPS
-- ============================================================
CREATE TABLE scim_groups (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    directory_id    UUID NOT NULL REFERENCES scim_directories(id) ON DELETE CASCADE,
    external_id     VARCHAR(255),
    display_name    VARCHAR(255) NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_scim_groups_directory ON scim_groups (directory_id);

-- ============================================================
-- SCIM GROUP MEMBERSHIPS
-- ============================================================
CREATE TABLE scim_group_memberships (
    group_id        UUID NOT NULL REFERENCES scim_groups(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (group_id, user_id)
);

CREATE INDEX idx_scim_memberships_user ON scim_group_memberships (user_id);
```

### 9. Rate Limiting and Abuse Prevention

```sql
-- ============================================================
-- RATE LIMIT BUCKETS
-- ============================================================
CREATE TABLE rate_limit_buckets (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    bucket_key      VARCHAR(512) NOT NULL,    -- e.g. 'otp:email:user@example.com' or 'magic_link:ip:192.168.1.1'
    action_type     VARCHAR(32) NOT NULL
                        CHECK (action_type IN ('magic_link', 'otp_email', 'otp_sms',
                            'login_attempt', 'registration', 'password_reset')),
    token_count     SMALLINT NOT NULL DEFAULT 0,
    max_tokens      SMALLINT NOT NULL DEFAULT 5,
    window_start    TIMESTAMPTZ NOT NULL DEFAULT now(),
    window_seconds  INTEGER NOT NULL DEFAULT 600,  -- 10-minute window default
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE UNIQUE INDEX idx_rate_limit_key ON rate_limit_buckets (tenant_id, bucket_key, action_type);
CREATE INDEX idx_rate_limit_window ON rate_limit_buckets (window_start);

-- ============================================================
-- IP BLOCKLIST
-- ============================================================
CREATE TABLE ip_blocklist (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID REFERENCES tenants(id) ON DELETE CASCADE,  -- null = global
    ip_range        CIDR NOT NULL,
    reason          VARCHAR(255),
    source          VARCHAR(32) NOT NULL DEFAULT 'manual'
                        CHECK (source IN ('manual', 'auto_rate_limit', 'auto_anomaly', 'import')),
    expires_at      TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_ip_blocklist_range ON ip_blocklist USING gist (ip_range inet_ops);
```

### 10. Risk Scoring and Audit

```sql
-- ============================================================
-- AUTHENTICATION EVENTS (audit log)
-- ============================================================
CREATE TABLE auth_events (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    user_id         UUID REFERENCES users(id) ON DELETE SET NULL,
    session_id      UUID REFERENCES sessions(id) ON DELETE SET NULL,
    event_type      VARCHAR(64) NOT NULL,     -- e.g. 'login.success', 'login.failed', 'credential.registered'
    auth_method     VARCHAR(32),
    ip_address      INET,
    user_agent      TEXT,
    country_code    CHAR(2),
    city            VARCHAR(128),
    device_id       UUID REFERENCES devices(id),
    risk_score      REAL CHECK (risk_score >= 0 AND risk_score <= 100),
    risk_factors    TEXT,                      -- serialised list of triggered risk signals
    metadata        TEXT,                      -- additional event-specific data
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_auth_events_tenant_time ON auth_events (tenant_id, created_at DESC);
CREATE INDEX idx_auth_events_user ON auth_events (user_id, created_at DESC);
CREATE INDEX idx_auth_events_type ON auth_events (event_type, created_at DESC);
CREATE INDEX idx_auth_events_ip ON auth_events (ip_address);

-- Partition by month for large-scale deployments
-- CREATE TABLE auth_events PARTITION BY RANGE (created_at);

-- ============================================================
-- RISK SIGNALS (per-event risk breakdown)
-- ============================================================
CREATE TABLE risk_signals (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    event_id        UUID NOT NULL REFERENCES auth_events(id) ON DELETE CASCADE,
    signal_type     VARCHAR(64) NOT NULL,     -- e.g. 'impossible_travel', 'new_device', 'tor_exit'
    signal_score    REAL NOT NULL,
    details         TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_risk_signals_event ON risk_signals (event_id);
```

### 11. Admin and Analytics Infrastructure

```sql
-- ============================================================
-- AB TEST EXPERIMENTS
-- ============================================================
CREATE TABLE ab_experiments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    status          VARCHAR(16) NOT NULL DEFAULT 'draft'
                        CHECK (status IN ('draft', 'running', 'paused', 'completed')),
    auth_methods    TEXT[] NOT NULL,           -- methods being tested
    traffic_split   TEXT NOT NULL,             -- serialised JSON split percentages
    start_date      TIMESTAMPTZ,
    end_date        TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- ============================================================
-- AB TEST ASSIGNMENTS
-- ============================================================
CREATE TABLE ab_assignments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    experiment_id   UUID NOT NULL REFERENCES ab_experiments(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    variant         VARCHAR(64) NOT NULL,
    converted       BOOLEAN NOT NULL DEFAULT FALSE,
    converted_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (experiment_id, user_id)
);

CREATE INDEX idx_ab_assignments_experiment ON ab_assignments (experiment_id);

-- ============================================================
-- DAILY ANALYTICS AGGREGATES (materialised from auth_events)
-- ============================================================
CREATE TABLE analytics_daily (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    date            DATE NOT NULL,
    auth_method     VARCHAR(32) NOT NULL,
    event_type      VARCHAR(64) NOT NULL,
    count           BIGINT NOT NULL DEFAULT 0,
    unique_users    BIGINT NOT NULL DEFAULT 0,
    avg_risk_score  REAL,
    p95_latency_ms  REAL,
    UNIQUE (tenant_id, date, auth_method, event_type)
);

CREATE INDEX idx_analytics_daily_tenant_date ON analytics_daily (tenant_id, date DESC);
```

### 12. Relying Party Configuration

```sql
-- ============================================================
-- RELYING PARTIES (WebAuthn RP configuration per tenant)
-- ============================================================
CREATE TABLE relying_parties (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    rp_id           VARCHAR(255) NOT NULL,     -- e.g. 'example.com'
    rp_name         VARCHAR(255) NOT NULL,
    origin          TEXT[] NOT NULL,            -- allowed origins
    attestation     VARCHAR(16) NOT NULL DEFAULT 'none'
                        CHECK (attestation IN ('none', 'direct', 'indirect', 'enterprise')),
    user_verification VARCHAR(16) NOT NULL DEFAULT 'preferred'
                        CHECK (user_verification IN ('required', 'preferred', 'discouraged')),
    resident_key    VARCHAR(16) NOT NULL DEFAULT 'preferred'
                        CHECK (resident_key IN ('required', 'preferred', 'discouraged')),
    timeout_ms      INTEGER NOT NULL DEFAULT 60000,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, rp_id)
);
```

---

## Entity Relationship Summary

```
tenants ──1:N── users ──1:N── webauthn_credentials
                  │  ──1:N── magic_links
                  │  ──1:N── otp_codes
                  │  ──1:1── totp_enrollments
                  │  ──1:1── user_profiles
                  │  ──1:N── user_addresses
                  │  ──1:N── sessions ──1:N── refresh_tokens
                  │  ──1:N── devices
                  │  ──1:N── oauth_identities
                  │  ──N:M── scim_groups (via scim_group_memberships)
                  │  ──1:N── auth_events ──1:N── risk_signals
                  │  ──1:N── ab_assignments

tenants ──1:N── oauth_providers ──1:N── oauth_identities
tenants ──1:N── saml_identity_providers ──1:N── saml_assertions
tenants ──1:N── scim_directories ──1:N── scim_groups
tenants ──1:N── relying_parties
tenants ──1:N── ab_experiments ──1:N── ab_assignments
tenants ──1:N── rate_limit_buckets
tenants ──1:N── analytics_daily
```

---

## Pros and Cons for Passwordless Auth SDK

### Pros

1. **Referential integrity is enforced at the database level.** Every credential, session, and token is guaranteed to point to a valid user and tenant. Orphaned rows are impossible. For a security-critical authentication SDK, this eliminates entire classes of data-corruption bugs.

2. **Queryability for analytics and admin dashboard.** The admin console needs to answer questions like "how many users registered passkeys this week?" and "which auth methods have the highest drop-off?" Standard SQL joins across normalised tables make these queries straightforward without denormalisation.

3. **Mature ecosystem and tooling.** PostgreSQL has production-grade support for every operation the SDK needs: CIDR range indexing for IP blocklists, array columns for transports and scopes, BYTEA for encrypted secrets, and INET for IP addresses. ORMs (Prisma, Drizzle, SQLAlchemy, GORM) have full support.

4. **SCIM 2.0 compatibility.** The SCIM specification maps naturally to normalised tables -- users, groups, memberships, and multi-valued attributes (addresses, phone numbers) each get their own table, matching the SCIM resource model directly.

5. **Straightforward migration path.** Schema changes are managed with standard migration tools (Flyway, golang-migrate, Prisma Migrate). Adding a new authentication method means adding a new table, not restructuring existing ones.

6. **Row-level security for multi-tenancy.** PostgreSQL RLS policies can enforce tenant isolation at the database level, preventing application bugs from leaking data across tenants.

### Cons

1. **Schema rigidity for evolving credential types.** WebAuthn is still evolving (Level 3 spec in progress). New fields (e.g., future extensions to authenticator data) require ALTER TABLE migrations. If the SDK needs to store credential metadata that varies by authenticator vendor, the fixed schema becomes a bottleneck.

2. **High-volume audit log performance.** The `auth_events` table will grow extremely fast in production. At 100K daily active users with 3-5 events per authentication flow, that is 300K-500K rows per day. Without partitioning (which adds operational complexity), queries against this table will degrade.

3. **Rate limiting in SQL is suboptimal.** The `rate_limit_buckets` table works but is slower than Redis for high-throughput rate limiting. In practice, most production deployments will want an in-memory rate limiter (Redis or application-level) alongside or instead of the SQL-based approach.

4. **Join-heavy queries for complex views.** Building the admin dashboard view "user X's complete authentication history including all credentials, devices, sessions, and linked social accounts" requires joining 6+ tables. This is correct relationally but slower than a document model that denormalises this view.

5. **Encrypted secret management.** Storing TOTP seeds, OAuth client secrets, and SAML certificates as encrypted BYTEA columns means the application layer must handle encryption/decryption, key rotation, and key management. The schema stores ciphertext but has no mechanism to enforce encryption -- a developer could accidentally store plaintext.

6. **Multi-region deployment complexity.** A normalised relational schema is harder to replicate across regions than a document or event-sourced model. For a self-hosted SDK targeting regulated industries with data-residency requirements, this means customers need PostgreSQL logical replication or a distributed SQL database like CockroachDB.

---

## Technology Recommendations

| Component | Recommendation |
|-----------|---------------|
| **Primary database** | PostgreSQL 16+ (native UUID generation, RLS, CIDR indexing) |
| **Connection pooling** | PgBouncer in transaction mode or built-in pooling via Supavisor |
| **Migrations** | golang-migrate (Go backend) or Prisma Migrate (Node.js SDK) |
| **Encryption at rest** | Application-level AES-256-GCM for secrets; PostgreSQL TDE for full-disk |
| **Rate limiting** | Redis (primary) with SQL fallback for self-hosted deployments without Redis |
| **Audit log scaling** | PostgreSQL native partitioning by month on `auth_events.created_at` |
| **Search** | PostgreSQL full-text search for user lookup; no additional search engine needed at SDK scale |
| **Backup** | pg_basebackup with WAL archiving for point-in-time recovery |

---

## Migration and Scaling Considerations

### Initial Deployment (< 10K users)

A single PostgreSQL instance handles the full schema comfortably. No partitioning or read replicas needed. The schema as defined above runs well on a 2-vCPU, 4GB RAM instance.

### Growth Phase (10K - 500K users)

- **Add read replicas** for analytics queries and the admin dashboard. Route all write operations to the primary.
- **Partition `auth_events`** by month. PostgreSQL 16 declarative partitioning makes this straightforward.
- **Move rate limiting to Redis.** Keep the SQL `rate_limit_buckets` table as a fallback for self-hosted deployments that do not run Redis.
- **Add connection pooling** with PgBouncer. The SDK's authentication endpoints are short-lived, high-concurrency operations that benefit from connection multiplexing.

### Scale Phase (500K - 10M users)

- **Shard by tenant.** The `tenant_id` column on every table makes sharding straightforward. Use Citus (PostgreSQL extension) for distributed queries, or route tenants to dedicated PostgreSQL instances.
- **Separate the audit log.** Move `auth_events` and `risk_signals` to a dedicated time-series database (TimescaleDB, which is a PostgreSQL extension) or an append-only analytics store.
- **Consider CockroachDB** for multi-region deployments. The schema is compatible with CockroachDB's PostgreSQL wire protocol, and CockroachDB provides automatic geo-partitioning.

### Enterprise Phase (10M+ users)

- **Per-tenant database isolation** for enterprise customers with strict data-residency requirements. The schema runs identically in each isolated database; the `tenant_id` column becomes redundant in single-tenant deployments but does no harm.
- **Event streaming** from `auth_events` to a data lake (S3 + Parquet) for long-term analytics and ML model training. The audit log table becomes a hot store with a 90-day retention policy.
- **Encrypt all PII columns** at the application level (not just secrets) for customers in healthcare and finance. Add a `users.encryption_key_id` column to support per-tenant encryption key rotation.
