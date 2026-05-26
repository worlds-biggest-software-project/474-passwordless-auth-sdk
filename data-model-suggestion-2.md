# Data Model Suggestion 2: Event-Sourced / CQRS Model

## Overview

This model treats the authentication system as an event-sourced domain where every state change -- credential registration, login attempt, session creation, token issuance, risk evaluation -- is captured as an immutable event in an append-only event store. The current state of any entity (user, credential, session) is computed by replaying its event stream. A CQRS (Command Query Responsibility Segregation) layer separates the write path (commands that produce events) from the read path (projections optimised for queries).

This architecture is directly inspired by ZITADEL, the only production-grade open-source identity provider built on event sourcing. ZITADEL proves that event sourcing works for authentication at scale, with the event store serving as the single source of truth and projections providing fast reads for login flows, admin dashboards, and API responses.

For a passwordless auth SDK, event sourcing provides an intrinsic audit trail (every authentication action is recorded by design), natural support for compliance and forensic investigation, and the ability to rebuild read models when business requirements change -- for example, when adding a new analytics view or risk scoring algorithm.

---

## Event Store Schema

The event store uses PostgreSQL as its storage engine. The events table is append-only; rows are never updated or deleted in normal operation.

### Core Event Store Table

```sql
-- ============================================================
-- EVENT STORE (append-only, single source of truth)
-- ============================================================
CREATE TABLE events (
    id                  BIGSERIAL PRIMARY KEY,           -- monotonically increasing sequence
    event_id            UUID NOT NULL DEFAULT gen_random_uuid(),
    aggregate_type      VARCHAR(64) NOT NULL,            -- e.g. 'user', 'credential', 'session'
    aggregate_id        UUID NOT NULL,                   -- ID of the entity this event belongs to
    tenant_id           UUID NOT NULL,                   -- multi-tenant isolation
    sequence_number     INTEGER NOT NULL,                -- per-aggregate ordering
    event_type          VARCHAR(128) NOT NULL,            -- e.g. 'user.created', 'credential.passkey.registered'
    event_version       SMALLINT NOT NULL DEFAULT 1,     -- schema version for this event type
    payload             JSONB NOT NULL,                  -- event-specific data
    metadata            JSONB NOT NULL DEFAULT '{}',     -- cross-cutting: ip, user_agent, request_id
    causation_id        UUID,                            -- ID of the command that caused this event
    correlation_id      UUID,                            -- ties related events across aggregates
    actor_id            UUID,                            -- user or system that triggered the event
    actor_type          VARCHAR(16) NOT NULL DEFAULT 'user'
                            CHECK (actor_type IN ('user', 'system', 'admin', 'scim', 'saml')),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (aggregate_type, aggregate_id, sequence_number)
);

-- Primary query path: replay events for a specific aggregate
CREATE INDEX idx_events_aggregate ON events (aggregate_type, aggregate_id, sequence_number);

-- Projection catch-up: read new events since a checkpoint
CREATE INDEX idx_events_sequence ON events (id);

-- Tenant-scoped queries
CREATE INDEX idx_events_tenant ON events (tenant_id, aggregate_type, created_at);

-- Event type filtering for specific projections
CREATE INDEX idx_events_type ON events (event_type, id);

-- Correlation tracking
CREATE INDEX idx_events_correlation ON events (correlation_id) WHERE correlation_id IS NOT NULL;

-- Partition by tenant for large multi-tenant deployments
-- CREATE TABLE events PARTITION BY HASH (tenant_id);
```

### Event Snapshots (Performance Optimisation)

```sql
-- ============================================================
-- SNAPSHOTS (periodic aggregate state snapshots to avoid full replay)
-- ============================================================
CREATE TABLE snapshots (
    aggregate_type      VARCHAR(64) NOT NULL,
    aggregate_id        UUID NOT NULL,
    sequence_number     INTEGER NOT NULL,            -- event sequence at time of snapshot
    snapshot_version    SMALLINT NOT NULL DEFAULT 1,  -- snapshot schema version
    state               JSONB NOT NULL,               -- serialised aggregate state
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (aggregate_type, aggregate_id)
);
```

### Projection Checkpoints

```sql
-- ============================================================
-- PROJECTION CHECKPOINTS (tracks how far each projection has consumed)
-- ============================================================
CREATE TABLE projection_checkpoints (
    projection_name     VARCHAR(128) PRIMARY KEY,
    last_event_id       BIGINT NOT NULL DEFAULT 0,   -- last processed event ID
    last_processed_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
    status              VARCHAR(16) NOT NULL DEFAULT 'running'
                            CHECK (status IN ('running', 'paused', 'rebuilding', 'failed')),
    error_message       TEXT,
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- ============================================================
-- FAILED EVENTS (events that a projection could not process)
-- ============================================================
CREATE TABLE failed_events (
    id                  BIGSERIAL PRIMARY KEY,
    projection_name     VARCHAR(128) NOT NULL,
    event_id            BIGINT NOT NULL REFERENCES events(id),
    failure_count       INTEGER NOT NULL DEFAULT 1,
    last_error          TEXT NOT NULL,
    last_failed_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    resolved_at         TIMESTAMPTZ,
    UNIQUE (projection_name, event_id)
);
```

---

## Event Type Catalogue

Every authentication action maps to a specific event type. Events are grouped by aggregate.

### User Aggregate Events

| Event Type | Payload Fields | Description |
|------------|---------------|-------------|
| `user.created` | `email`, `display_name`, `locale`, `registration_method` | New user registration |
| `user.email_verified` | `email`, `verification_method` | Email address confirmed |
| `user.email_changed` | `old_email`, `new_email` | Email address updated |
| `user.phone_added` | `phone` | Phone number added |
| `user.phone_verified` | `phone`, `verification_method` | Phone number confirmed |
| `user.profile_updated` | `changed_fields` (diff) | Profile fields changed |
| `user.suspended` | `reason`, `suspended_by` | Account suspended |
| `user.reactivated` | `reactivated_by` | Account unsuspended |
| `user.deactivated` | `reason` | Account permanently deactivated |
| `user.deleted` | `deletion_method` | Account deleted (GDPR right to erasure) |
| `user.migration_nudge_shown` | `nudge_type`, `current_methods` | Passkey adoption nudge displayed |
| `user.migration_nudge_accepted` | `method_adopted` | User accepted passkey migration |
| `user.migration_nudge_dismissed` | `dismiss_count` | User dismissed passkey migration |

### Credential Aggregate Events

| Event Type | Payload Fields | Description |
|------------|---------------|-------------|
| `credential.passkey.registration_started` | `challenge`, `rp_id`, `user_verification` | WebAuthn registration ceremony initiated |
| `credential.passkey.registered` | `credential_id`, `public_key`, `public_key_alg`, `aaguid`, `transports`, `backup_eligible`, `backup_state`, `attestation_type`, `attestation_object` | Passkey successfully registered |
| `credential.passkey.authentication_started` | `challenge`, `rp_id`, `allowed_credentials` | WebAuthn authentication ceremony initiated |
| `credential.passkey.authenticated` | `credential_id`, `sign_count`, `backup_state`, `user_verified` | Successful passkey authentication |
| `credential.passkey.sign_count_mismatch` | `credential_id`, `expected_count`, `received_count` | Possible cloned authenticator detected |
| `credential.passkey.renamed` | `credential_id`, `old_name`, `new_name` | User renamed a credential |
| `credential.passkey.revoked` | `credential_id`, `revoked_by`, `reason` | Credential revoked |
| `credential.totp.enrolled` | `algorithm`, `digits`, `period` | TOTP authenticator enrolled (secret NOT in event) |
| `credential.totp.verified` | — | TOTP enrollment confirmed with valid code |
| `credential.totp.used` | `time_window` | TOTP code used for authentication |
| `credential.totp.revoked` | `revoked_by`, `reason` | TOTP enrollment revoked |
| `credential.password.set` | — | Legacy password set (hash NOT in event) |
| `credential.password.changed` | — | Legacy password changed |
| `credential.password.removed` | — | Password removed (passwordless migration complete) |

### Token Aggregate Events (Magic Links and OTP)

| Event Type | Payload Fields | Description |
|------------|---------------|-------------|
| `token.magic_link.requested` | `email`, `purpose`, `ip_address` | Magic link requested |
| `token.magic_link.sent` | `email`, `delivery_provider`, `message_id` | Magic link email dispatched |
| `token.magic_link.consumed` | `email`, `ip_address`, `user_agent` | Magic link clicked and verified |
| `token.magic_link.expired` | `email` | Magic link expired unused |
| `token.otp.requested` | `delivery`, `destination`, `purpose` | OTP requested |
| `token.otp.sent` | `delivery`, `destination`, `provider`, `message_id` | OTP dispatched |
| `token.otp.verified` | `destination`, `ip_address` | OTP verified successfully |
| `token.otp.failed` | `destination`, `attempt_number`, `remaining_attempts` | Incorrect OTP entered |
| `token.otp.exhausted` | `destination`, `total_attempts` | Max OTP attempts reached |
| `token.otp.expired` | `destination` | OTP expired unused |

### Session Aggregate Events

| Event Type | Payload Fields | Description |
|------------|---------------|-------------|
| `session.created` | `auth_method`, `device_id`, `ip_address`, `user_agent`, `country_code`, `risk_score` | New session established |
| `session.refreshed` | `new_token_generation`, `ip_address` | Session refreshed via refresh token |
| `session.step_up_completed` | `step_up_method`, `risk_score_before`, `risk_score_after` | Step-up authentication completed |
| `session.revoked` | `revoked_by`, `reason` | Session explicitly revoked |
| `session.expired` | — | Session expired naturally |
| `session.refresh_token_reuse_detected` | `family_id`, `reused_generation` | Refresh token reuse detected (all family revoked) |

### OAuth Identity Events

| Event Type | Payload Fields | Description |
|------------|---------------|-------------|
| `oauth.provider.configured` | `provider_type`, `client_id`, `scopes` | OAuth provider added to tenant |
| `oauth.provider.updated` | `provider_type`, `changed_fields` | OAuth provider configuration changed |
| `oauth.provider.disabled` | `provider_type`, `reason` | OAuth provider disabled |
| `oauth.identity.linked` | `provider_type`, `provider_user_id`, `email` | Social account linked to user |
| `oauth.identity.unlinked` | `provider_type`, `provider_user_id` | Social account unlinked |
| `oauth.authorization.granted` | `client_id`, `scopes`, `redirect_uri` | Authorization code issued |
| `oauth.authorization.exchanged` | `client_id` | Authorization code exchanged for tokens |

### SAML Events

| Event Type | Payload Fields | Description |
|------------|---------------|-------------|
| `saml.idp.configured` | `entity_id`, `sso_url`, `name_id_format` | SAML IdP configured |
| `saml.idp.updated` | `entity_id`, `changed_fields` | SAML IdP configuration updated |
| `saml.idp.disabled` | `entity_id`, `reason` | SAML IdP disabled |
| `saml.assertion.received` | `idp_entity_id`, `name_id`, `session_index`, `assertion_id` | SAML assertion received |
| `saml.assertion.validated` | `idp_entity_id`, `user_id`, `attributes` | SAML assertion validated, user authenticated |
| `saml.assertion.rejected` | `idp_entity_id`, `reason` | SAML assertion rejected |

### SCIM Events

| Event Type | Payload Fields | Description |
|------------|---------------|-------------|
| `scim.directory.connected` | `directory_name`, `base_url` | SCIM directory connection established |
| `scim.user.provisioned` | `external_id`, `email`, `attributes` | User provisioned via SCIM |
| `scim.user.updated` | `external_id`, `changed_attributes` | User updated via SCIM |
| `scim.user.deprovisioned` | `external_id`, `email` | User deprovisioned via SCIM |
| `scim.group.created` | `external_id`, `display_name` | Group created via SCIM |
| `scim.group.membership_added` | `group_id`, `user_id` | User added to group via SCIM |
| `scim.group.membership_removed` | `group_id`, `user_id` | User removed from group via SCIM |

### Risk and Anomaly Events

| Event Type | Payload Fields | Description |
|------------|---------------|-------------|
| `risk.score_calculated` | `score`, `signals`, `auth_event_id` | Risk score computed for an auth event |
| `risk.anomaly_detected` | `anomaly_type`, `severity`, `details` | Anomalous behaviour detected |
| `risk.ip_blocked` | `ip_range`, `reason`, `duration` | IP address auto-blocked |
| `risk.rate_limit_exceeded` | `bucket_key`, `action_type`, `ip_address` | Rate limit threshold exceeded |
| `risk.account_takeover_suspected` | `signals`, `confidence` | Account takeover detection triggered |

### Tenant / Configuration Events

| Event Type | Payload Fields | Description |
|------------|---------------|-------------|
| `tenant.created` | `name`, `slug`, `domain`, `plan` | Tenant created |
| `tenant.settings_updated` | `changed_settings` | Tenant settings changed |
| `tenant.plan_changed` | `old_plan`, `new_plan` | Tenant plan changed |
| `tenant.rp.configured` | `rp_id`, `rp_name`, `origins`, `attestation`, `user_verification` | Relying party configured |
| `tenant.rp.updated` | `rp_id`, `changed_fields` | Relying party settings updated |

---

## Read Model Projections

Projections consume events from the event store and maintain denormalised read models optimised for specific query patterns.

### Projection 1: Users Read Model

```sql
-- ============================================================
-- USERS PROJECTION (current state of all users)
-- ============================================================
CREATE TABLE proj_users (
    id                  UUID PRIMARY KEY,
    tenant_id           UUID NOT NULL,
    email               VARCHAR(320) NOT NULL,
    email_verified      BOOLEAN NOT NULL DEFAULT FALSE,
    phone               VARCHAR(20),
    phone_verified      BOOLEAN NOT NULL DEFAULT FALSE,
    display_name        VARCHAR(255),
    given_name          VARCHAR(255),
    family_name         VARCHAR(255),
    avatar_url          TEXT,
    locale              VARCHAR(10),
    status              VARCHAR(16) NOT NULL DEFAULT 'active',
    external_id         VARCHAR(255),            -- SCIM externalId
    has_passkey          BOOLEAN NOT NULL DEFAULT FALSE,
    passkey_count       INTEGER NOT NULL DEFAULT 0,
    has_totp            BOOLEAN NOT NULL DEFAULT FALSE,
    has_password        BOOLEAN NOT NULL DEFAULT FALSE,  -- legacy
    primary_auth_method VARCHAR(32),
    social_providers    TEXT[],                   -- linked provider types
    scim_groups         TEXT[],                   -- group display names
    last_login_at       TIMESTAMPTZ,
    last_login_method   VARCHAR(32),
    login_count         INTEGER NOT NULL DEFAULT 0,
    failed_login_count  INTEGER NOT NULL DEFAULT 0,
    migration_nudge_count INTEGER NOT NULL DEFAULT 0,
    risk_score_avg      REAL,
    created_at          TIMESTAMPTZ NOT NULL,
    updated_at          TIMESTAMPTZ NOT NULL
);

CREATE INDEX idx_proj_users_tenant ON proj_users (tenant_id);
CREATE INDEX idx_proj_users_email ON proj_users (tenant_id, email);
CREATE INDEX idx_proj_users_status ON proj_users (tenant_id, status);
CREATE INDEX idx_proj_users_external ON proj_users (tenant_id, external_id);

-- Rebuilding: DELETE FROM proj_users; replay all user.* and credential.* events
```

### Projection 2: Credentials Read Model

```sql
-- ============================================================
-- CREDENTIALS PROJECTION (all credentials for all users)
-- ============================================================
CREATE TABLE proj_credentials (
    id                  UUID PRIMARY KEY,
    user_id             UUID NOT NULL,
    tenant_id           UUID NOT NULL,
    credential_type     VARCHAR(16) NOT NULL,    -- 'passkey', 'totp', 'password'
    -- passkey-specific fields
    credential_id       VARCHAR(1023),
    public_key_alg      INTEGER,
    aaguid              CHAR(36),
    transports          VARCHAR(16)[],
    backup_eligible     BOOLEAN,
    backup_state        BOOLEAN,
    is_discoverable     BOOLEAN,
    sign_count          BIGINT,
    device_name         VARCHAR(255),
    -- totp-specific fields
    totp_algorithm      VARCHAR(8),
    totp_digits         SMALLINT,
    totp_verified       BOOLEAN,
    -- common fields
    last_used_at        TIMESTAMPTZ,
    use_count           INTEGER NOT NULL DEFAULT 0,
    status              VARCHAR(16) NOT NULL DEFAULT 'active',
    created_at          TIMESTAMPTZ NOT NULL,
    revoked_at          TIMESTAMPTZ
);

CREATE INDEX idx_proj_creds_user ON proj_credentials (user_id);
CREATE INDEX idx_proj_creds_tenant ON proj_credentials (tenant_id);
CREATE INDEX idx_proj_creds_cred_id ON proj_credentials (credential_id);
CREATE INDEX idx_proj_creds_type ON proj_credentials (tenant_id, credential_type, status);
```

### Projection 3: Active Sessions Read Model

```sql
-- ============================================================
-- SESSIONS PROJECTION (currently active sessions)
-- ============================================================
CREATE TABLE proj_sessions (
    id                  UUID PRIMARY KEY,
    user_id             UUID NOT NULL,
    tenant_id           UUID NOT NULL,
    auth_method         VARCHAR(32) NOT NULL,
    device_type         VARCHAR(16),
    os_family           VARCHAR(64),
    browser_family      VARCHAR(64),
    ip_address          INET,
    country_code        CHAR(2),
    city                VARCHAR(128),
    risk_score          REAL,
    step_up_verified_at TIMESTAMPTZ,
    refresh_count       INTEGER NOT NULL DEFAULT 0,
    last_active_at      TIMESTAMPTZ NOT NULL,
    expires_at          TIMESTAMPTZ NOT NULL,
    created_at          TIMESTAMPTZ NOT NULL,
    is_current          BOOLEAN NOT NULL DEFAULT FALSE  -- flagged for the requesting session
);

CREATE INDEX idx_proj_sessions_user ON proj_sessions (user_id);
CREATE INDEX idx_proj_sessions_tenant ON proj_sessions (tenant_id);
CREATE INDEX idx_proj_sessions_expiry ON proj_sessions (expires_at);

-- Clean up: rows are deleted when session.revoked or session.expired events arrive
```

### Projection 4: Devices Read Model

```sql
-- ============================================================
-- DEVICES PROJECTION (known devices per user)
-- ============================================================
CREATE TABLE proj_devices (
    id                  UUID PRIMARY KEY,
    user_id             UUID NOT NULL,
    tenant_id           UUID NOT NULL,
    fingerprint_hash    VARCHAR(128) NOT NULL,
    device_type         VARCHAR(16),
    os_family           VARCHAR(64),
    os_version          VARCHAR(32),
    browser_family      VARCHAR(64),
    browser_version     VARCHAR(32),
    friendly_name       VARCHAR(255),
    trust_level         VARCHAR(16) NOT NULL DEFAULT 'unknown',
    session_count       INTEGER NOT NULL DEFAULT 0,
    last_login_at       TIMESTAMPTZ,
    last_ip_address     INET,
    last_country_code   CHAR(2),
    first_seen_at       TIMESTAMPTZ NOT NULL,
    last_seen_at        TIMESTAMPTZ NOT NULL
);

CREATE INDEX idx_proj_devices_user ON proj_devices (user_id);
CREATE INDEX idx_proj_devices_fingerprint ON proj_devices (fingerprint_hash);
```

### Projection 5: Authentication Analytics Projection

```sql
-- ============================================================
-- ANALYTICS PROJECTION (pre-aggregated metrics)
-- ============================================================
CREATE TABLE proj_analytics_hourly (
    tenant_id           UUID NOT NULL,
    hour                TIMESTAMPTZ NOT NULL,     -- truncated to hour
    auth_method         VARCHAR(32) NOT NULL,
    event_category      VARCHAR(32) NOT NULL,     -- 'success', 'failure', 'registration', 'step_up'
    event_count         BIGINT NOT NULL DEFAULT 0,
    unique_users        BIGINT NOT NULL DEFAULT 0,
    avg_risk_score      REAL,
    max_risk_score      REAL,
    PRIMARY KEY (tenant_id, hour, auth_method, event_category)
);

CREATE INDEX idx_proj_analytics_tenant_time ON proj_analytics_hourly (tenant_id, hour DESC);

-- ============================================================
-- AUTH METHOD ADOPTION PROJECTION (funnel analysis)
-- ============================================================
CREATE TABLE proj_auth_method_adoption (
    tenant_id           UUID NOT NULL,
    date                DATE NOT NULL,
    total_users         BIGINT NOT NULL DEFAULT 0,
    passkey_users       BIGINT NOT NULL DEFAULT 0,
    totp_users          BIGINT NOT NULL DEFAULT 0,
    magic_link_users    BIGINT NOT NULL DEFAULT 0,
    otp_users           BIGINT NOT NULL DEFAULT 0,
    social_users        BIGINT NOT NULL DEFAULT 0,
    saml_users          BIGINT NOT NULL DEFAULT 0,
    password_only_users BIGINT NOT NULL DEFAULT 0,  -- legacy
    avg_credentials_per_user REAL,
    PRIMARY KEY (tenant_id, date)
);
```

### Projection 6: Risk and Anomaly Projection

```sql
-- ============================================================
-- RISK PROFILE PROJECTION (per-user risk baseline)
-- ============================================================
CREATE TABLE proj_risk_profiles (
    user_id             UUID PRIMARY KEY,
    tenant_id           UUID NOT NULL,
    avg_risk_score_30d  REAL,
    max_risk_score_30d  REAL,
    login_velocity_24h  INTEGER NOT NULL DEFAULT 0,
    distinct_ips_7d     INTEGER NOT NULL DEFAULT 0,
    distinct_countries_30d INTEGER NOT NULL DEFAULT 0,
    known_device_count  INTEGER NOT NULL DEFAULT 0,
    anomaly_count_30d   INTEGER NOT NULL DEFAULT 0,
    last_anomaly_at     TIMESTAMPTZ,
    last_blocked_at     TIMESTAMPTZ,
    updated_at          TIMESTAMPTZ NOT NULL
);

CREATE INDEX idx_proj_risk_tenant ON proj_risk_profiles (tenant_id);
CREATE INDEX idx_proj_risk_score ON proj_risk_profiles (tenant_id, avg_risk_score_30d DESC);
```

### Projection 7: Tenant Configuration Projection

```sql
-- ============================================================
-- TENANT CONFIG PROJECTION (current configuration state)
-- ============================================================
CREATE TABLE proj_tenant_config (
    tenant_id           UUID PRIMARY KEY,
    name                VARCHAR(255) NOT NULL,
    slug                VARCHAR(63) NOT NULL UNIQUE,
    domain              VARCHAR(255),
    plan                VARCHAR(32) NOT NULL,
    rp_id               VARCHAR(255),
    rp_name             VARCHAR(255),
    rp_origins          TEXT[],
    attestation_pref    VARCHAR(16),
    user_verification   VARCHAR(16),
    resident_key_pref   VARCHAR(16),
    oauth_providers     JSONB DEFAULT '[]',     -- array of configured provider summaries
    saml_idps           JSONB DEFAULT '[]',     -- array of configured IdP summaries
    scim_directories    JSONB DEFAULT '[]',     -- array of directory summaries
    settings            JSONB DEFAULT '{}',
    created_at          TIMESTAMPTZ NOT NULL,
    updated_at          TIMESTAMPTZ NOT NULL
);
```

### Projection 8: A/B Experiment Projection

```sql
-- ============================================================
-- EXPERIMENT PROJECTION (A/B test state and results)
-- ============================================================
CREATE TABLE proj_experiments (
    id                  UUID PRIMARY KEY,
    tenant_id           UUID NOT NULL,
    name                VARCHAR(255) NOT NULL,
    status              VARCHAR(16) NOT NULL,
    variants            JSONB NOT NULL,          -- [{name, traffic_pct, auth_method}]
    total_assignments   BIGINT NOT NULL DEFAULT 0,
    total_conversions   BIGINT NOT NULL DEFAULT 0,
    variant_results     JSONB DEFAULT '{}',      -- {variant_name: {assignments, conversions, rate}}
    start_date          TIMESTAMPTZ,
    end_date            TIMESTAMPTZ,
    created_at          TIMESTAMPTZ NOT NULL,
    updated_at          TIMESTAMPTZ NOT NULL
);

CREATE INDEX idx_proj_experiments_tenant ON proj_experiments (tenant_id, status);
```

---

## Command Handlers and Event Flow

### Example: Passkey Registration Flow

```
1. Client sends RegisterPasskeyCommand {user_id, rp_id, attestation_response}
2. Command handler:
   a. Loads User aggregate from event store (or snapshot + remaining events)
   b. Validates: user exists, is active, credential_id is unique
   c. Parses attestation, extracts public key, aaguid, flags
   d. Produces events:
      - credential.passkey.registered {credential_id, public_key, ...}
   e. Appends events to event store within a transaction
   f. Returns success with credential metadata

3. Projections (async, via pub-sub):
   - proj_credentials: INSERT new row
   - proj_users: SET has_passkey=true, passkey_count=passkey_count+1
   - proj_analytics_hourly: INCREMENT registration count
```

### Example: Login with Passkey Flow

```
1. Client sends AuthenticatePasskeyCommand {credential_id, authenticator_response, client_data}
2. Command handler:
   a. Loads Credential aggregate from event store
   b. Validates: signature against stored public key, sign_count, origin, rp_id
   c. Loads User aggregate; checks status is 'active'
   d. Calculates risk score based on device, IP, velocity
   e. Produces events:
      - credential.passkey.authenticated {credential_id, sign_count, user_verified}
      - session.created {auth_method: 'passkey', device_id, ip_address, risk_score}
      - risk.score_calculated {score, signals}
   f. Appends all events atomically
   g. Returns JWT access token + refresh token

3. If sign_count anomaly detected:
   - credential.passkey.sign_count_mismatch event is also produced
   - risk.anomaly_detected event with type 'cloned_authenticator'
```

### Example: Refresh Token Rotation

```
1. Client sends RefreshSessionCommand {refresh_token}
2. Command handler:
   a. Loads Session aggregate
   b. Validates token hash, checks family_id and generation
   c. If token already consumed (reuse detected):
      - Produces session.refresh_token_reuse_detected
      - Revokes entire token family
      - Returns error
   d. If valid:
      - Produces session.refreshed {new_token_generation}
      - Returns new access + refresh token pair
```

---

## Pros and Cons for Passwordless Auth SDK

### Pros

1. **Intrinsic, tamper-evident audit trail.** Every authentication action -- successful or failed, every credential registration, every session creation, every risk signal -- is permanently recorded as an event. For regulated industries (healthcare, finance, government), this eliminates the need to bolt on separate audit logging. The event store IS the audit log.

2. **Complete forensic reconstruction.** When investigating a security incident ("was this account compromised?"), engineers can replay the exact sequence of events for any user: every login, every device change, every credential modification. No information is lost to UPDATE statements overwriting previous state.

3. **Safe projection rebuilds.** When the SDK adds a new feature (e.g., a new analytics view, a changed risk scoring algorithm), the development team can build a new projection and replay all historical events through it. The old projection continues serving reads while the new one catches up. This is impossible with a mutable database.

4. **Natural fit for the risk scoring ML pipeline.** The event stream is the training data. ML models for anomaly detection, impossible travel, and account takeover consume the same event stream that powers the read models. No separate ETL pipeline is needed to feed the AI-native features described in the README.

5. **Temporal queries are trivial.** "What did this user's credential set look like at 3pm yesterday?" -- just replay events up to that timestamp. This is critical for investigating whether a credential was registered by the legitimate user or by an attacker who had temporary access.

6. **Decoupled read and write scaling.** Write throughput is limited only by append speed to the event store (which is sequential I/O, the fastest pattern for disk). Read throughput scales independently by adding projection replicas. Authentication flows that read projections do not contend with writes.

### Cons

1. **Operational complexity is significantly higher.** The team must understand event sourcing concepts, manage projection state, handle eventual consistency between the write model and read models, and operate the projection rebuild infrastructure. This is a steep learning curve compared to a standard CRUD database.

2. **Eventual consistency affects the login flow.** After a passkey registration event is written, the credentials projection may not be updated for milliseconds to seconds. If the user immediately tries to authenticate with the new passkey, the read model may not yet contain the credential. The SDK must either read directly from the event store for authentication (reducing the CQRS benefit) or implement read-your-own-writes guarantees.

3. **Event schema evolution is hard.** When the WebAuthn spec adds new fields (e.g., a new authenticator flag), existing events do not contain those fields. The team must maintain event upcasters that transform old event versions to new ones during replay. Over years of operation, the upcaster chain becomes a maintenance burden.

4. **Storage growth is unbounded.** Events are never deleted. A system with 1M users generating 5 events per authentication (challenge, authenticated, session created, risk scored, analytics updated) at 2 logins per day produces 10M events per day, roughly 3.6B events per year. At ~500 bytes per event, that is ~1.8TB per year of raw event data before indexing.

5. **Debugging is harder.** When a projection contains incorrect data, the developer must trace backwards through the event stream to find the problematic event or projection logic, rather than simply inspecting the current row in a CRUD database. Event replay during development requires tooling that most teams do not have out of the box.

6. **Secret storage requires special handling.** TOTP seeds, OAuth tokens, and SAML certificates cannot be stored in events (which are immutable and widely replicated). A separate secure secret store must exist alongside the event store, breaking the "events are the single source of truth" principle. Events reference secrets by ID but do not contain them.

---

## Technology Recommendations

| Component | Recommendation |
|-----------|---------------|
| **Event store database** | PostgreSQL 16+ (proven by ZITADEL at scale) |
| **Event serialisation** | JSON with schema registry (e.g., JSON Schema or Protobuf for strict typing) |
| **Projection engine** | Custom Go/Rust service consuming from PostgreSQL LISTEN/NOTIFY or polling |
| **Pub-sub for projections** | PostgreSQL LISTEN/NOTIFY for < 100K events/day; NATS JetStream or Kafka for higher throughput |
| **Snapshot store** | Same PostgreSQL instance; snapshot every 100 events per aggregate |
| **Secret store** | HashiCorp Vault or AWS Secrets Manager (NOT in the event store) |
| **Projection databases** | PostgreSQL for relational projections; Redis for session lookup cache |
| **Event archival** | S3 + Parquet for events older than 1 year; replay from archive for full rebuilds |
| **Monitoring** | Projection lag monitoring (last_event_id delta); failed events alerting |

---

## Migration and Scaling Considerations

### Initial Deployment (< 10K users)

A single PostgreSQL instance hosts both the event store and all projection tables. At this scale, projections run synchronously within the same transaction as event writes (effectively CRUD with an audit trail). This simplifies the consistency model at the cost of write latency.

### Growth Phase (10K - 500K users)

- **Move projections to async processing.** Use PostgreSQL LISTEN/NOTIFY to trigger projection updates. Accept eventual consistency (typically < 100ms lag).
- **Enable snapshots.** Users with long event histories (hundreds of credential changes, thousands of login events) benefit from periodic snapshots to avoid replaying the full stream on every command.
- **Partition the events table** by `aggregate_type` or `tenant_id` to keep index sizes manageable.
- **Add a Redis cache** in front of `proj_sessions` for session validation. Authentication flows read from Redis; the projection updates both PostgreSQL and Redis.

### Scale Phase (500K - 10M users)

- **Move to a dedicated event streaming platform.** Replace LISTEN/NOTIFY with NATS JetStream or Kafka. Events are written to PostgreSQL AND published to the stream. Projections consume from the stream, enabling horizontal scaling of projection workers.
- **Shard the event store by tenant.** Large tenants get their own event store partition. The projection layer merges data from multiple event store shards into global projections.
- **Archive old events to object storage.** Events older than 12-18 months are exported to S3 in Parquet format. The primary event store retains only recent events. Full replays read from the archive.

### Enterprise Phase (10M+ users)

- **Deploy per-region event stores** for data-residency compliance. Each region operates an independent event store with its own projections. Cross-region queries (if needed) go through a federation layer.
- **Event store on distributed SQL.** CockroachDB or YugabyteDB for the event store table, providing automatic replication and geo-partitioning while maintaining the append-only write pattern.
- **Dedicated ML pipeline.** The event stream feeds directly into a feature store (Feast, Tecton) for real-time risk scoring models. New model versions consume historical events from the archive for training, then switch to live consumption for inference.
- **Compliance-driven event redaction.** GDPR right-to-erasure requires pseudonymising or encrypting PII fields in old events. Implement crypto-shredding: PII fields are encrypted with a per-user key; deleting the key renders the events unreadable while preserving the event structure for aggregate analytics.
