# Data Model Suggestion 3: Hybrid Relational + Document (PostgreSQL with JSONB)

## Overview

This model uses PostgreSQL as a single database engine but strategically mixes normalised relational tables for stable, well-understood data (users, sessions, tenants) with JSONB columns for data that is variable, evolving, or inherently semi-structured (WebAuthn attestation objects, SAML attribute statements, OAuth provider profiles, device fingerprints, risk signal payloads). The goal is to get the referential integrity and query performance of a relational schema where it matters most (identity lookups, session validation, foreign-key-protected credential-to-user relationships) while retaining the flexibility of a document model where the schema is likely to change (WebAuthn spec evolution, vendor-specific authenticator metadata, custom SCIM attributes, provider-specific OAuth profile fields).

This is a pragmatic middle ground. Authentication SDKs deal with two fundamentally different categories of data:

1. **Stable structural data** -- users exist, they belong to tenants, they have sessions, those sessions have refresh tokens. These relationships do not change across WebAuthn spec versions or provider APIs.

2. **Variable payload data** -- the exact fields in a WebAuthn attestation object, the attributes returned by a SAML IdP, the profile data returned by Google vs GitHub OAuth, the signals produced by different risk scoring models. These change frequently, vary by vendor/provider, and are consumed by application logic that parses them dynamically.

The hybrid model normalises category 1 and puts category 2 in JSONB columns that are indexed with GIN or btree expression indexes.

---

## Complete Schema Definition

### 1. Core Identity Tables (Relational)

```sql
-- ============================================================
-- TENANTS
-- ============================================================
CREATE TABLE tenants (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(63) NOT NULL UNIQUE,
    domain          VARCHAR(255),
    plan            VARCHAR(32) NOT NULL DEFAULT 'free'
                        CHECK (plan IN ('free', 'starter', 'pro', 'enterprise')),
    -- JSONB for tenant-specific configuration that varies widely
    config          JSONB NOT NULL DEFAULT '{
        "auth_methods": {
            "passkey": {"enabled": true, "user_verification": "preferred"},
            "magic_link": {"enabled": true, "ttl_seconds": 900, "max_per_hour": 5},
            "otp_email": {"enabled": true, "length": 6, "ttl_seconds": 600},
            "otp_sms": {"enabled": false, "length": 6, "ttl_seconds": 300},
            "totp": {"enabled": true},
            "password": {"enabled": false, "deprecated": true}
        },
        "session": {
            "access_token_ttl_seconds": 900,
            "refresh_token_ttl_seconds": 604800,
            "max_active_sessions": 10,
            "refresh_token_rotation": true,
            "refresh_token_reuse_detection": true
        },
        "rate_limits": {
            "magic_link_per_email_per_hour": 5,
            "otp_per_destination_per_hour": 5,
            "login_attempts_per_ip_per_minute": 20,
            "registration_per_ip_per_hour": 10
        },
        "risk": {
            "enabled": true,
            "block_threshold": 85,
            "step_up_threshold": 60,
            "impossible_travel_enabled": true
        },
        "branding": {},
        "webhooks": []
    }'::jsonb,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    deleted_at      TIMESTAMPTZ
);

CREATE INDEX idx_tenants_slug ON tenants (slug);
CREATE INDEX idx_tenants_domain ON tenants (domain) WHERE domain IS NOT NULL;

-- ============================================================
-- USERS
-- ============================================================
CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    email           VARCHAR(320) NOT NULL,
    email_verified  BOOLEAN NOT NULL DEFAULT FALSE,
    phone           VARCHAR(20),
    phone_verified  BOOLEAN NOT NULL DEFAULT FALSE,
    display_name    VARCHAR(255),
    status          VARCHAR(16) NOT NULL DEFAULT 'active'
                        CHECK (status IN ('active', 'suspended', 'deactivated', 'pending')),
    -- JSONB for SCIM-compatible profile with variable attributes
    profile         JSONB NOT NULL DEFAULT '{}'::jsonb,
    /*
        profile structure:
        {
            "given_name": "Jane",
            "family_name": "Doe",
            "middle_name": null,
            "nickname": "jdoe",
            "title": "Senior Engineer",
            "department": "Platform",
            "organization": "Acme Corp",
            "timezone": "America/New_York",
            "preferred_language": "en",
            "user_type": "employee",
            "addresses": [
                {"type": "work", "street": "123 Main St", "city": "NYC", "country": "US", "primary": true}
            ],
            "phone_numbers": [
                {"type": "mobile", "value": "+1234567890", "primary": true}
            ],
            "custom_attributes": {}
        }
    */
    -- JSONB for auth-method-specific metadata
    auth_metadata   JSONB NOT NULL DEFAULT '{}'::jsonb,
    /*
        auth_metadata structure:
        {
            "password_hash": null,
            "password_set_at": null,
            "migration_nudge_shown_at": null,
            "migration_nudge_count": 0,
            "preferred_method": "passkey",
            "last_login_at": "2026-05-20T10:30:00Z",
            "last_login_method": "passkey",
            "login_count": 42,
            "failed_login_streak": 0
        }
    */
    external_id     VARCHAR(255),           -- SCIM externalId (indexed for fast lookup)
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    deleted_at      TIMESTAMPTZ,
    UNIQUE (tenant_id, email)
);

CREATE INDEX idx_users_tenant ON users (tenant_id);
CREATE INDEX idx_users_email ON users (tenant_id, email);
CREATE INDEX idx_users_external_id ON users (tenant_id, external_id) WHERE external_id IS NOT NULL;
CREATE INDEX idx_users_status ON users (tenant_id, status);
-- GIN index on profile for SCIM attribute filtering
CREATE INDEX idx_users_profile ON users USING gin (profile jsonb_path_ops);
-- Expression index for common profile queries
CREATE INDEX idx_users_family_name ON users ((profile->>'family_name')) WHERE profile->>'family_name' IS NOT NULL;
CREATE INDEX idx_users_organization ON users ((profile->>'organization')) WHERE profile->>'organization' IS NOT NULL;
```

### 2. WebAuthn Credentials (Relational Core + JSONB Extensions)

```sql
-- ============================================================
-- WEBAUTHN CREDENTIALS
-- ============================================================
CREATE TABLE webauthn_credentials (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id             UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    credential_id       VARCHAR(1023) NOT NULL,  -- base64url, indexed for authentication lookups
    -- Core fields that are queried, sorted, and filtered frequently stay relational
    public_key          TEXT NOT NULL,            -- base64url COSE key
    public_key_alg      INTEGER NOT NULL,         -- COSE algorithm ID
    sign_count          BIGINT NOT NULL DEFAULT 0,
    backup_eligible     BOOLEAN NOT NULL DEFAULT FALSE,
    backup_state        BOOLEAN NOT NULL DEFAULT FALSE,
    is_discoverable     BOOLEAN NOT NULL DEFAULT TRUE,
    last_used_at        TIMESTAMPTZ,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    revoked_at          TIMESTAMPTZ,
    -- JSONB for attestation data and vendor-specific metadata that varies by authenticator
    attestation_data    JSONB NOT NULL DEFAULT '{}'::jsonb,
    /*
        attestation_data structure:
        {
            "type": "none",
            "attestation_object_b64": "...",       -- full attestation for verification replay
            "aaguid": "00000000-0000-0000-0000-000000000000",
            "authenticator_name": "iCloud Keychain",
            "transports": ["internal", "hybrid"],
            "client_data_json_b64": "...",
            "rp_id": "example.com",
            "origin": "https://example.com",
            "user_verification_method": "face_id",
            "extensions": {                        -- WebAuthn extensions (evolving spec)
                "credProps": {"rk": true},
                "prf": {"enabled": true}
            },
            "platform": {
                "os": "iOS",
                "os_version": "18.4",
                "browser": "Safari",
                "browser_version": "18.4",
                "sync_provider": "apple_keychain"
            }
        }
    */
    UNIQUE (user_id, credential_id)
);

CREATE INDEX idx_webauthn_cred_user ON webauthn_credentials (user_id) WHERE revoked_at IS NULL;
CREATE INDEX idx_webauthn_cred_id ON webauthn_credentials (credential_id);
-- GIN index for querying by AAGUID or authenticator type
CREATE INDEX idx_webauthn_attestation ON webauthn_credentials USING gin (attestation_data jsonb_path_ops);
-- Expression index for AAGUID lookups
CREATE INDEX idx_webauthn_aaguid ON webauthn_credentials ((attestation_data->>'aaguid'));

-- ============================================================
-- WEBAUTHN CHALLENGES (short-lived, relational only)
-- ============================================================
CREATE TABLE webauthn_challenges (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    user_id         UUID REFERENCES users(id) ON DELETE CASCADE,
    challenge       VARCHAR(512) NOT NULL,
    ceremony_type   VARCHAR(16) NOT NULL CHECK (ceremony_type IN ('registration', 'authentication')),
    -- JSONB for ceremony options (varies by ceremony type and tenant config)
    options         JSONB NOT NULL DEFAULT '{}'::jsonb,
    /*
        options for registration:
        {
            "rp_id": "example.com",
            "rp_name": "Example",
            "origin": "https://example.com",
            "user_verification": "preferred",
            "resident_key": "required",
            "attestation": "none",
            "authenticator_selection": {...},
            "exclude_credentials": ["cred_id_1", "cred_id_2"],
            "timeout_ms": 60000,
            "extensions": {"credProps": true}
        }

        options for authentication:
        {
            "rp_id": "example.com",
            "origin": "https://example.com",
            "user_verification": "preferred",
            "allowed_credentials": ["cred_id_1"],
            "timeout_ms": 60000
        }
    */
    expires_at      TIMESTAMPTZ NOT NULL,
    consumed_at     TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_challenges_lookup ON webauthn_challenges (challenge) WHERE consumed_at IS NULL;
```

### 3. Magic Links and OTP (Relational + JSONB Metadata)

```sql
-- ============================================================
-- VERIFICATION TOKENS (unified table for magic links and OTP)
-- ============================================================
CREATE TABLE verification_tokens (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    user_id         UUID REFERENCES users(id) ON DELETE CASCADE,
    token_type      VARCHAR(16) NOT NULL CHECK (token_type IN ('magic_link', 'otp_email', 'otp_sms')),
    token_hash      VARCHAR(128) NOT NULL,
    destination     VARCHAR(320) NOT NULL,     -- email or phone
    purpose         VARCHAR(32) NOT NULL DEFAULT 'login'
                        CHECK (purpose IN ('login', 'registration', 'email_verify', 'phone_verify',
                            'step_up', 'account_recovery')),
    attempts        SMALLINT NOT NULL DEFAULT 0,
    max_attempts    SMALLINT NOT NULL DEFAULT 5,
    expires_at      TIMESTAMPTZ NOT NULL,
    consumed_at     TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    -- JSONB for delivery tracking and request context
    context         JSONB NOT NULL DEFAULT '{}'::jsonb
    /*
        context structure:
        {
            "ip_address": "192.168.1.1",
            "user_agent": "Mozilla/5.0 ...",
            "redirect_url": "https://app.example.com/dashboard",
            "delivery": {
                "provider": "sendgrid",
                "message_id": "sg_abc123",
                "sent_at": "2026-05-20T10:00:00Z",
                "delivered_at": "2026-05-20T10:00:02Z",
                "status": "delivered"
            },
            "geo": {
                "country": "US",
                "city": "New York",
                "lat": 40.7128,
                "lon": -74.0060
            },
            "otp_length": 6
        }
    */
);

CREATE INDEX idx_vtokens_lookup ON verification_tokens (token_hash) WHERE consumed_at IS NULL;
CREATE INDEX idx_vtokens_destination ON verification_tokens (tenant_id, destination, token_type)
    WHERE consumed_at IS NULL;
CREATE INDEX idx_vtokens_expiry ON verification_tokens (expires_at) WHERE consumed_at IS NULL;

-- ============================================================
-- TOTP ENROLLMENTS
-- ============================================================
CREATE TABLE totp_enrollments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    secret_encrypted BYTEA NOT NULL,
    algorithm       VARCHAR(8) NOT NULL DEFAULT 'SHA1',
    digits          SMALLINT NOT NULL DEFAULT 6,
    period          SMALLINT NOT NULL DEFAULT 30,
    verified        BOOLEAN NOT NULL DEFAULT FALSE,
    recovery_codes_hash TEXT[],
    -- JSONB for enrollment metadata
    metadata        JSONB NOT NULL DEFAULT '{}'::jsonb,
    /*
        metadata structure:
        {
            "enrolled_via": "admin_console",
            "device_info": "Authy on iPhone",
            "last_used_at": "2026-05-20T10:00:00Z",
            "use_count": 15,
            "last_recovery_code_used_at": null,
            "recovery_codes_remaining": 8
        }
    */
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    revoked_at      TIMESTAMPTZ
);

CREATE UNIQUE INDEX idx_totp_user_active ON totp_enrollments (user_id) WHERE revoked_at IS NULL;
```

### 4. Sessions and Tokens (Relational Core + JSONB Context)

```sql
-- ============================================================
-- SESSIONS
-- ============================================================
CREATE TABLE sessions (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id           UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    user_id             UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    auth_method         VARCHAR(32) NOT NULL
                            CHECK (auth_method IN ('passkey', 'magic_link', 'otp_email',
                                'otp_sms', 'totp', 'social_oauth', 'saml', 'password')),
    ip_address          INET,
    risk_score          REAL CHECK (risk_score >= 0 AND risk_score <= 100),
    last_active_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    expires_at          TIMESTAMPTZ NOT NULL,
    revoked_at          TIMESTAMPTZ,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    -- JSONB for session context (device info, geo, step-up state)
    context             JSONB NOT NULL DEFAULT '{}'::jsonb
    /*
        context structure:
        {
            "device": {
                "id": "uuid",
                "fingerprint_hash": "sha256...",
                "type": "mobile",
                "os": "iOS 18.4",
                "browser": "Safari 18.4",
                "screen": "1170x2532"
            },
            "geo": {
                "country": "US",
                "region": "NY",
                "city": "New York",
                "lat": 40.7128,
                "lon": -74.0060
            },
            "user_agent": "Mozilla/5.0 ...",
            "step_up": {
                "verified_at": "2026-05-20T10:30:00Z",
                "method": "passkey",
                "level": "high"
            },
            "risk_signals": [
                {"type": "new_device", "score": 15},
                {"type": "known_ip", "score": -5}
            ],
            "revoke_reason": null
        }
    */
);

CREATE INDEX idx_sessions_user ON sessions (user_id) WHERE revoked_at IS NULL;
CREATE INDEX idx_sessions_expiry ON sessions (expires_at) WHERE revoked_at IS NULL;
CREATE INDEX idx_sessions_tenant ON sessions (tenant_id, created_at DESC);

-- ============================================================
-- REFRESH TOKENS
-- ============================================================
CREATE TABLE refresh_tokens (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    session_id      UUID NOT NULL REFERENCES sessions(id) ON DELETE CASCADE,
    token_hash      VARCHAR(128) NOT NULL UNIQUE,
    family_id       UUID NOT NULL,
    generation      INTEGER NOT NULL DEFAULT 1,
    expires_at      TIMESTAMPTZ NOT NULL,
    consumed_at     TIMESTAMPTZ,
    revoked_at      TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_refresh_family ON refresh_tokens (family_id);
CREATE INDEX idx_refresh_hash ON refresh_tokens (token_hash) WHERE revoked_at IS NULL AND consumed_at IS NULL;
```

### 5. OAuth / OIDC (Relational IDs + JSONB Config and Profiles)

```sql
-- ============================================================
-- OAUTH PROVIDERS (each provider's config varies significantly)
-- ============================================================
CREATE TABLE oauth_providers (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    provider_type   VARCHAR(32) NOT NULL,        -- 'google', 'apple', 'github', 'custom_oidc', etc.
    is_enabled      BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    -- JSONB because every provider has different config fields
    config          JSONB NOT NULL,
    /*
        Google config:
        {
            "client_id": "...",
            "client_secret_encrypted": "base64...",
            "scopes": ["openid", "profile", "email"],
            "hd": "example.com"
        }

        Apple config:
        {
            "client_id": "com.example.app",
            "team_id": "ABCDEF1234",
            "key_id": "KEY123",
            "private_key_encrypted": "base64...",
            "scopes": ["name", "email"]
        }

        Custom OIDC config:
        {
            "client_id": "...",
            "client_secret_encrypted": "base64...",
            "issuer": "https://idp.example.com",
            "authorization_url": "https://idp.example.com/authorize",
            "token_url": "https://idp.example.com/token",
            "userinfo_url": "https://idp.example.com/userinfo",
            "jwks_url": "https://idp.example.com/.well-known/jwks.json",
            "scopes": ["openid", "profile", "email"],
            "claim_mapping": {
                "email": "email",
                "name": "preferred_username",
                "picture": "avatar_url"
            }
        }
    */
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
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    -- JSONB for provider-specific profile data and tokens
    data                JSONB NOT NULL DEFAULT '{}'::jsonb,
    /*
        data structure:
        {
            "access_token_encrypted": "base64...",
            "refresh_token_encrypted": "base64...",
            "token_expires_at": "2026-05-20T11:00:00Z",
            "id_token_claims": {
                "sub": "provider_user_id",
                "email": "user@example.com",
                "name": "Jane Doe",
                "picture": "https://...",
                "email_verified": true
            },
            "raw_profile": { ... }
        }
    */
    UNIQUE (provider_id, provider_user_id)
);

CREATE INDEX idx_oauth_identities_user ON oauth_identities (user_id);

-- ============================================================
-- OAUTH AUTHORIZATION CODES
-- ============================================================
CREATE TABLE oauth_authorization_codes (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    code_hash       VARCHAR(128) NOT NULL UNIQUE,
    redirect_uri    TEXT NOT NULL,
    scopes          TEXT[] NOT NULL,
    expires_at      TIMESTAMPTZ NOT NULL,
    consumed_at     TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    -- JSONB for PKCE and additional parameters
    params          JSONB NOT NULL DEFAULT '{}'::jsonb
    /*
        params structure:
        {
            "client_id": "...",
            "code_challenge": "...",
            "code_challenge_method": "S256",
            "nonce": "...",
            "state": "...",
            "response_type": "code",
            "acr_values": "urn:mace:incommon:iap:silver"
        }
    */
);

CREATE INDEX idx_oauth_codes_hash ON oauth_authorization_codes (code_hash) WHERE consumed_at IS NULL;
```

### 6. SAML 2.0 (Relational References + JSONB for XML-derived Data)

```sql
-- ============================================================
-- SAML IDENTITY PROVIDERS
-- ============================================================
CREATE TABLE saml_identity_providers (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    entity_id       VARCHAR(1024) NOT NULL,
    is_enabled      BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    -- JSONB because SAML metadata is complex XML-derived data
    config          JSONB NOT NULL,
    /*
        config structure:
        {
            "sso_url": "https://idp.example.com/saml/sso",
            "slo_url": "https://idp.example.com/saml/slo",
            "certificate_pem": "-----BEGIN CERTIFICATE-----\n...",
            "certificate_fingerprint": "sha256:AB:CD:...",
            "certificate_expires_at": "2027-01-01T00:00:00Z",
            "name_id_format": "urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress",
            "sign_requests": true,
            "want_assertions_signed": true,
            "want_assertions_encrypted": false,
            "digest_method": "http://www.w3.org/2001/04/xmlenc#sha256",
            "signature_method": "http://www.w3.org/2001/04/xmldsig-more#rsa-sha256",
            "attribute_mapping": {
                "email": ["mail", "email", "urn:oid:0.9.2342.19200300.100.1.3"],
                "given_name": ["givenName", "urn:oid:2.5.4.42"],
                "family_name": ["sn", "surname", "urn:oid:2.5.4.4"],
                "groups": ["memberOf", "groups"]
            },
            "allowed_clock_drift_seconds": 120,
            "metadata_xml": "<?xml version=\"1.0\"?>..."
        }
    */
    UNIQUE (tenant_id, entity_id)
);

-- ============================================================
-- SAML ASSERTIONS LOG
-- ============================================================
CREATE TABLE saml_assertions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    idp_id          UUID NOT NULL REFERENCES saml_identity_providers(id) ON DELETE CASCADE,
    user_id         UUID REFERENCES users(id) ON DELETE SET NULL,
    assertion_id    VARCHAR(512) NOT NULL,
    name_id         VARCHAR(512) NOT NULL,
    not_on_or_after TIMESTAMPTZ NOT NULL,
    ip_address      INET,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    -- JSONB for the variable attribute statement
    attributes      JSONB NOT NULL DEFAULT '{}'::jsonb,
    /*
        attributes structure (varies by IdP):
        {
            "session_index": "s_abc123",
            "authn_context": "urn:oasis:names:tc:SAML:2.0:ac:classes:PasswordProtectedTransport",
            "attributes": {
                "email": "user@example.com",
                "givenName": "Jane",
                "sn": "Doe",
                "memberOf": ["Engineering", "Platform"],
                "department": "Engineering",
                "employeeID": "EMP001"
            },
            "raw_assertion_hash": "sha256:..."
        }
    */
    UNIQUE (idp_id, assertion_id)  -- replay detection
);
```

### 7. SCIM 2.0 Provisioning

```sql
-- ============================================================
-- SCIM DIRECTORIES
-- ============================================================
CREATE TABLE scim_directories (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    bearer_token_hash VARCHAR(128) NOT NULL,
    is_enabled      BOOLEAN NOT NULL DEFAULT TRUE,
    last_sync_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    -- JSONB for SCIM-specific configuration
    config          JSONB NOT NULL DEFAULT '{}'::jsonb
    /*
        config structure:
        {
            "base_url": "https://scim.example.com/v2",
            "supported_resources": ["Users", "Groups"],
            "attribute_mapping": {
                "userName": "email",
                "name.givenName": "profile.given_name",
                "name.familyName": "profile.family_name"
            },
            "auto_provision": true,
            "auto_deprovision": true,
            "sync_groups": true,
            "custom_schemas": ["urn:ietf:params:scim:schemas:extension:enterprise:2.0:User"]
        }
    */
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
    -- JSONB for arbitrary group metadata from the directory
    metadata        JSONB NOT NULL DEFAULT '{}'::jsonb,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_scim_groups_dir ON scim_groups (directory_id);
CREATE INDEX idx_scim_groups_external ON scim_groups (directory_id, external_id);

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

### 8. Devices and Risk Scoring

```sql
-- ============================================================
-- DEVICES (relational core + JSONB fingerprint components)
-- ============================================================
CREATE TABLE devices (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id             UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    fingerprint_hash    VARCHAR(128) NOT NULL,
    trust_level         VARCHAR(16) NOT NULL DEFAULT 'unknown'
                            CHECK (trust_level IN ('trusted', 'known', 'unknown', 'blocked')),
    friendly_name       VARCHAR(255),
    first_seen_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    last_seen_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    -- JSONB for device details that vary by platform
    details             JSONB NOT NULL DEFAULT '{}'::jsonb,
    /*
        details structure:
        {
            "type": "mobile",
            "os": {"family": "iOS", "version": "18.4"},
            "browser": {"family": "Safari", "version": "18.4"},
            "screen": {"width": 1170, "height": 2532, "pixel_ratio": 3},
            "timezone": "America/New_York",
            "locale": "en-US",
            "hardware": {
                "gpu_renderer": "Apple GPU",
                "cores": 6,
                "memory_gb": 6,
                "touch_support": true
            },
            "network": {
                "last_ip": "192.168.1.1",
                "connection_type": "wifi",
                "isp": "Verizon"
            },
            "canvas_hash": "abc123",
            "webgl_hash": "def456",
            "font_hash": "ghi789"
        }
    */
    UNIQUE (user_id, fingerprint_hash)
);

CREATE INDEX idx_devices_user ON devices (user_id);
CREATE INDEX idx_devices_fingerprint ON devices (fingerprint_hash);

-- ============================================================
-- AUTHENTICATION EVENTS (audit log with JSONB payloads)
-- ============================================================
CREATE TABLE auth_events (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    user_id         UUID REFERENCES users(id) ON DELETE SET NULL,
    session_id      UUID REFERENCES sessions(id) ON DELETE SET NULL,
    event_type      VARCHAR(64) NOT NULL,
    auth_method     VARCHAR(32),
    ip_address      INET,
    risk_score      REAL CHECK (risk_score >= 0 AND risk_score <= 100),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    -- JSONB for event-specific context and risk details
    details         JSONB NOT NULL DEFAULT '{}'::jsonb
    /*
        details structure (varies by event_type):

        For 'login.success':
        {
            "credential_id": "base64url...",
            "device_id": "uuid",
            "user_agent": "Mozilla/5.0 ...",
            "geo": {"country": "US", "city": "New York"},
            "risk_signals": [
                {"type": "known_device", "score": -10},
                {"type": "normal_time", "score": -5}
            ],
            "session_id": "uuid",
            "latency_ms": 245
        }

        For 'login.failed':
        {
            "reason": "invalid_signature",
            "credential_id": "base64url...",
            "attempt_number": 3,
            "geo": {"country": "RU", "city": "Moscow"},
            "risk_signals": [
                {"type": "foreign_country", "score": 30},
                {"type": "velocity_spike", "score": 25}
            ]
        }

        For 'credential.registered':
        {
            "credential_type": "passkey",
            "aaguid": "...",
            "authenticator_name": "iCloud Keychain",
            "backup_eligible": true
        }
    */
) PARTITION BY RANGE (created_at);

-- Create initial partitions
CREATE TABLE auth_events_2026_01 PARTITION OF auth_events
    FOR VALUES FROM ('2026-01-01') TO ('2026-02-01');
CREATE TABLE auth_events_2026_02 PARTITION OF auth_events
    FOR VALUES FROM ('2026-02-01') TO ('2026-03-01');
CREATE TABLE auth_events_2026_03 PARTITION OF auth_events
    FOR VALUES FROM ('2026-03-01') TO ('2026-04-01');
CREATE TABLE auth_events_2026_04 PARTITION OF auth_events
    FOR VALUES FROM ('2026-04-01') TO ('2026-05-01');
CREATE TABLE auth_events_2026_05 PARTITION OF auth_events
    FOR VALUES FROM ('2026-05-01') TO ('2026-06-01');
CREATE TABLE auth_events_2026_06 PARTITION OF auth_events
    FOR VALUES FROM ('2026-06-01') TO ('2026-07-01');
-- ... automated partition management via pg_partman or cron

CREATE INDEX idx_auth_events_tenant_time ON auth_events (tenant_id, created_at DESC);
CREATE INDEX idx_auth_events_user ON auth_events (user_id, created_at DESC);
CREATE INDEX idx_auth_events_type ON auth_events (event_type, created_at DESC);
CREATE INDEX idx_auth_events_ip ON auth_events (ip_address);
-- GIN index on details for risk signal queries
CREATE INDEX idx_auth_events_details ON auth_events USING gin (details jsonb_path_ops);
```

### 9. Rate Limiting and IP Blocklist

```sql
-- ============================================================
-- RATE LIMIT BUCKETS (relational for fast upsert)
-- ============================================================
CREATE TABLE rate_limit_buckets (
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    bucket_key      VARCHAR(512) NOT NULL,
    action_type     VARCHAR(32) NOT NULL,
    token_count     SMALLINT NOT NULL DEFAULT 0,
    window_start    TIMESTAMPTZ NOT NULL DEFAULT now(),
    window_seconds  INTEGER NOT NULL DEFAULT 600,
    PRIMARY KEY (tenant_id, bucket_key, action_type)
);

-- ============================================================
-- IP BLOCKLIST
-- ============================================================
CREATE TABLE ip_blocklist (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID REFERENCES tenants(id) ON DELETE CASCADE,
    ip_range        CIDR NOT NULL,
    reason          VARCHAR(255),
    source          VARCHAR(32) NOT NULL DEFAULT 'manual',
    expires_at      TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    -- JSONB for auto-block context
    context         JSONB NOT NULL DEFAULT '{}'::jsonb
    /*
        context structure:
        {
            "trigger_event_id": "uuid",
            "trigger_type": "rate_limit_exceeded",
            "attempts_count": 50,
            "time_window_seconds": 60,
            "associated_emails": ["attacker@example.com"]
        }
    */
);

CREATE INDEX idx_ip_blocklist_range ON ip_blocklist USING gist (ip_range inet_ops);
```

### 10. Analytics and A/B Testing

```sql
-- ============================================================
-- AB EXPERIMENTS
-- ============================================================
CREATE TABLE ab_experiments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    status          VARCHAR(16) NOT NULL DEFAULT 'draft'
                        CHECK (status IN ('draft', 'running', 'paused', 'completed')),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    -- JSONB for experiment configuration and results
    config          JSONB NOT NULL,
    /*
        config structure:
        {
            "description": "Compare passkey vs magic link for new users",
            "variants": [
                {"name": "passkey_first", "traffic_pct": 50, "auth_method": "passkey"},
                {"name": "magic_link_first", "traffic_pct": 50, "auth_method": "magic_link"}
            ],
            "targeting": {
                "user_segments": ["new_users"],
                "platforms": ["web", "mobile"],
                "countries": ["US", "GB", "DE"]
            },
            "metrics": {
                "primary": "login_completion_rate",
                "secondary": ["time_to_login", "retry_rate", "drop_off_rate"]
            },
            "start_date": "2026-06-01",
            "end_date": "2026-06-30"
        }
    */
    results         JSONB NOT NULL DEFAULT '{}'::jsonb
    /*
        results structure (updated incrementally):
        {
            "passkey_first": {
                "assignments": 5230,
                "completions": 4850,
                "rate": 0.927,
                "avg_time_to_login_ms": 2100,
                "retry_rate": 0.04,
                "confidence_interval": [0.91, 0.94]
            },
            "magic_link_first": {
                "assignments": 5180,
                "completions": 4420,
                "rate": 0.853,
                "avg_time_to_login_ms": 8500,
                "retry_rate": 0.12,
                "confidence_interval": [0.84, 0.87]
            },
            "statistical_significance": true,
            "p_value": 0.001
        }
    */
);

-- ============================================================
-- AB ASSIGNMENTS
-- ============================================================
CREATE TABLE ab_assignments (
    experiment_id   UUID NOT NULL REFERENCES ab_experiments(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    variant         VARCHAR(64) NOT NULL,
    converted       BOOLEAN NOT NULL DEFAULT FALSE,
    converted_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (experiment_id, user_id)
);

-- ============================================================
-- ANALYTICS AGGREGATES
-- ============================================================
CREATE TABLE analytics_daily (
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    date            DATE NOT NULL,
    auth_method     VARCHAR(32) NOT NULL,
    event_type      VARCHAR(64) NOT NULL,
    count           BIGINT NOT NULL DEFAULT 0,
    unique_users    BIGINT NOT NULL DEFAULT 0,
    -- JSONB for method-specific metrics
    metrics         JSONB NOT NULL DEFAULT '{}'::jsonb,
    /*
        metrics structure:
        {
            "avg_risk_score": 12.5,
            "p50_latency_ms": 180,
            "p95_latency_ms": 450,
            "p99_latency_ms": 1200,
            "error_breakdown": {
                "invalid_signature": 3,
                "expired_challenge": 12,
                "user_cancelled": 45
            },
            "device_breakdown": {
                "mobile": 1200,
                "desktop": 3400,
                "tablet": 180
            },
            "country_breakdown": {
                "US": 2800,
                "GB": 1200,
                "DE": 780
            }
        }
    */
    PRIMARY KEY (tenant_id, date, auth_method, event_type)
);

CREATE INDEX idx_analytics_tenant_date ON analytics_daily (tenant_id, date DESC);
```

---

## JSONB Indexing Strategy

The hybrid model's effectiveness depends heavily on correct JSONB indexing. Here is the rationale for each index type used:

### GIN Indexes (General Inverted Index)

GIN indexes support containment queries (`@>`) and existence checks (`?`, `?|`, `?&`). They are used on JSONB columns where the application needs to search within the document:

```sql
-- Find users in a specific organization (SCIM filtering)
SELECT * FROM users WHERE profile @> '{"organization": "Acme Corp"}';

-- Find credentials from a specific authenticator vendor
SELECT * FROM webauthn_credentials WHERE attestation_data @> '{"aaguid": "08987058-cadc-4b81-b6e1-30de50dcbe96"}';

-- Find auth events with a specific risk signal type
SELECT * FROM auth_events WHERE details @> '{"risk_signals": [{"type": "impossible_travel"}]}';
```

### Expression Indexes (btree on extracted scalar values)

For scalar values extracted from JSONB that are queried with equality or range operators:

```sql
-- Already defined above:
CREATE INDEX idx_users_family_name ON users ((profile->>'family_name'));
CREATE INDEX idx_webauthn_aaguid ON webauthn_credentials ((attestation_data->>'aaguid'));

-- Additional useful expression indexes:
CREATE INDEX idx_users_preferred_method ON users ((auth_metadata->>'preferred_method'));
CREATE INDEX idx_users_last_login ON users ((auth_metadata->>'last_login_at'));
CREATE INDEX idx_sessions_device_type ON sessions ((context->'device'->>'type'));
```

### When NOT to Use JSONB Indexes

Do not add JSONB indexes for data that is only read, never searched:

- `sessions.context.user_agent` -- displayed but not filtered
- `verification_tokens.context.delivery` -- used for debugging, not querying
- `ab_experiments.results` -- computed output, not a query input
- `oauth_providers.config.client_secret_encrypted` -- never used in WHERE clauses

---

## Pros and Cons for Passwordless Auth SDK

### Pros

1. **WebAuthn spec evolution is absorbed without migrations.** When WebAuthn Level 3 adds new authenticator flags or extension fields, the `attestation_data` JSONB column stores them immediately. No ALTER TABLE, no migration, no SDK version bump required. This is the single most important advantage for a WebAuthn-first SDK, since the spec is actively evolving and authenticator vendors add proprietary extensions.

2. **Provider-specific OAuth and SAML data is handled naturally.** Google, Apple, GitHub, and custom OIDC providers each return different profile data, use different configuration fields, and expose different token structures. Storing these in JSONB avoids a combinatorial explosion of provider-specific columns or a separate table per provider.

3. **SCIM custom schemas are supported without schema changes.** SCIM 2.0 allows custom schema extensions (`urn:ietf:params:scim:schemas:extension:enterprise:2.0:User`). Storing the user profile as JSONB means any SCIM attributes from any directory provider can be stored and queried without modifying the database schema.

4. **Single database engine simplifies self-hosted deployment.** For a self-hosted SDK targeting mid-market teams and regulated industries, requiring only PostgreSQL (not PostgreSQL + MongoDB, or PostgreSQL + Redis) dramatically reduces deployment complexity and operational burden. PostgreSQL's JSONB is powerful enough to avoid a dedicated document database.

5. **Referential integrity is maintained where it matters.** The critical relationships -- user-to-credential, user-to-session, session-to-refresh-token -- are enforced with foreign keys. The flexible JSONB columns are attached to these relationally-sound entities, not floating in an untyped document store.

6. **Rich audit event payloads without schema explosion.** Different event types carry different details (a passkey login event has different fields than a SAML assertion event). Storing event details as JSONB in the `auth_events` table avoids either a massive EAV table or dozens of event-type-specific columns.

7. **Tenant configuration is stored as a single document.** The `tenants.config` JSONB column holds all tenant-specific settings (auth method toggles, session TTLs, rate limits, branding) in one place. This matches how the application code consumes configuration and avoids a normalised settings table with hundreds of key-value rows.

### Cons

1. **Schema-within-schema discipline is required.** JSONB columns have no enforced structure at the database level. If the application writes `{"aaguid": null}` instead of omitting the key, or uses `"transports": "internal"` (string) instead of `"transports": ["internal"]` (array), PostgreSQL will not catch the error. The SDK must implement application-level validation (JSON Schema, Zod, or Protobuf) to prevent data corruption.

2. **JSONB queries are slower than relational queries for complex aggregations.** While GIN indexes handle containment queries well, complex analytics queries that aggregate across JSONB fields (e.g., "count distinct authenticator vendors across all tenants") are slower than the equivalent query against normalised columns. The analytics projection mitigates this, but ad hoc queries against raw JSONB remain expensive.

3. **ORM support for JSONB varies.** While PostgreSQL JSONB is mature, not all ORMs handle JSONB columns equally well. Prisma treats JSONB as opaque `Json` types, losing type safety. TypeORM requires manual query builders for JSONB operations. This partially offsets the "single database" deployment simplicity advantage.

4. **Backup and restore of JSONB data is opaque.** When restoring from a backup or migrating between environments, relational columns are inspectable with standard SQL tools. JSONB blobs require application-level interpretation. A DBA troubleshooting a production issue cannot easily read `attestation_data` without understanding the document structure.

5. **GIN index maintenance cost.** GIN indexes on frequently-updated JSONB columns (e.g., `users.auth_metadata`, which updates on every login) incur higher index maintenance overhead than btree indexes on scalar columns. For high-write workloads, this can become a performance concern.

6. **Testing requires JSONB-aware fixtures.** Test data for JSONB columns is more complex to generate, validate, and maintain than simple column values. The test suite must include JSON schema validation for every JSONB column structure.

---

## Technology Recommendations

| Component | Recommendation |
|-----------|---------------|
| **Database** | PostgreSQL 16+ (JSONB performance improvements, native partitioning) |
| **Schema validation** | JSON Schema definitions for every JSONB column; validate in application layer before write |
| **ORM / Query builder** | Drizzle ORM (TypeScript) or sqlc (Go) -- both handle JSONB well with type generation |
| **JSONB type safety** | Zod schemas (TypeScript) or struct tags (Go) matching each JSONB column's structure |
| **Migrations** | golang-migrate or Prisma -- migrate relational schema; version JSONB schemas in application code |
| **Monitoring** | Track GIN index size relative to table size; alert if > 2x table size |
| **Connection pooling** | PgBouncer in transaction mode |
| **Rate limiting** | Redis (primary) with SQL fallback; the `rate_limit_buckets` table is the fallback |
| **Partition management** | pg_partman for automated `auth_events` partition creation |

---

## Migration and Scaling Considerations

### Initial Deployment (< 10K users)

Single PostgreSQL instance. JSONB columns are small and GIN indexes fit entirely in memory. No partitioning needed. This is the simplest deployment target -- one database, one connection string.

### Growth Phase (10K - 500K users)

- **Partition `auth_events`** by month (already defined in the schema above).
- **Add read replicas** for analytics queries. The admin dashboard reads from a replica; authentication writes go to the primary.
- **Monitor GIN index sizes.** If `users.profile` GIN index grows disproportionately due to large custom SCIM attributes, consider moving rarely-queried custom attributes to a separate `user_custom_attributes` table.
- **Add Redis** for session caching and rate limiting. Keep the SQL tables as persistent fallback.

### Scale Phase (500K - 10M users)

- **Shard by tenant_id** using Citus. JSONB columns distribute naturally with Citus because the shard key is a relational column, not inside the JSONB.
- **Extract analytics to a columnar store.** Export `auth_events` daily to a columnar format (Parquet on S3, or ClickHouse) for heavy analytics. Keep the PostgreSQL `auth_events` as a 90-day hot store.
- **JSONB column compression.** PostgreSQL TOAST automatically compresses large JSONB values, but consider application-level compression for `saml_assertions.attributes` and `oauth_identities.data` if individual rows exceed 2KB regularly.

### Enterprise Phase (10M+ users)

- **Per-tenant database isolation** for regulated enterprise customers. The same schema runs in each isolated database. The JSONB `config` column in `tenants` makes per-tenant configuration portable.
- **Schema versioning for JSONB.** Add a `_schema_version` field to every JSONB document. Application code includes migration functions that upgrade documents on read (lazy migration) when the version is outdated. This avoids a bulk UPDATE of millions of JSONB rows.
- **Multi-region deployment.** PostgreSQL logical replication handles the relational tables. JSONB columns replicate as part of their parent rows -- no special handling needed. This is simpler than multi-region event store replication.

### JSONB to Relational Migration Path

If a JSONB field stabilises and becomes critical for query performance, it can be "promoted" to a relational column:

```sql
-- Example: promoting AAGUID from JSONB to a relational column
ALTER TABLE webauthn_credentials ADD COLUMN aaguid_v2 CHAR(36);
UPDATE webauthn_credentials SET aaguid_v2 = attestation_data->>'aaguid';
ALTER TABLE webauthn_credentials ALTER COLUMN aaguid_v2 SET NOT NULL;
ALTER TABLE webauthn_credentials ALTER COLUMN aaguid_v2 SET DEFAULT '00000000-0000-0000-0000-000000000000';
CREATE INDEX idx_webauthn_aaguid_v2 ON webauthn_credentials (aaguid_v2);
-- Application code reads from aaguid_v2; JSONB field remains for backward compat
```

This promotion path means the hybrid model is not a permanent commitment to JSONB for any given field. As the data model stabilises, high-value fields migrate to relational columns, and the JSONB columns retain only genuinely variable data.
