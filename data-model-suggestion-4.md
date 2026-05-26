# Data Model Suggestion 4: Graph Database (Neo4j) + Time-Series (TimescaleDB)

## Overview

This model uses a polyglot persistence architecture that pairs a **graph database (Neo4j)** for identity, credential, and trust relationships with a **time-series database (TimescaleDB)** for authentication events, risk scoring, and analytics. The graph database is not a general-purpose alternative to relational storage -- it is chosen specifically because the passwordless auth SDK's domain has a naturally graph-shaped core: users are connected to credentials, credentials are connected to devices, devices are connected to sessions, sessions are connected to IP addresses and geolocations, and the relationship patterns between these entities (trust chains, anomaly detection, fraud ring identification) are precisely what graph databases excel at.

The time-series component handles the high-volume, append-mostly event stream that powers the admin dashboard analytics, risk scoring ML pipeline, and the A/B testing infrastructure. TimescaleDB is chosen over a standalone time-series database because it runs on PostgreSQL, sharing the same operational tooling and connection libraries as the rest of the stack.

This is the most architecturally complex of the four data model suggestions. It is appropriate for deployments where:

- The AI-native risk scoring and anomaly detection features described in the README are a primary differentiator
- Fraud ring detection and cross-user correlation analysis are required
- The system must detect account takeover patterns that involve shared devices or IPs across multiple accounts
- The authentication event volume justifies a dedicated time-series store (> 1M events/day)

---

## Graph Model (Neo4j): Identity and Trust Relationships

### Node Types

```cypher
// ============================================================
// TENANT NODE
// ============================================================
CREATE CONSTRAINT tenant_id IF NOT EXISTS FOR (t:Tenant) REQUIRE t.id IS UNIQUE;

// Tenant properties:
// {
//     id: UUID,
//     name: String,
//     slug: String,
//     domain: String,
//     plan: String,  // 'free', 'starter', 'pro', 'enterprise'
//     config: Map,   // nested tenant configuration
//     created_at: DateTime,
//     updated_at: DateTime
// }

// ============================================================
// USER NODE
// ============================================================
CREATE CONSTRAINT user_id IF NOT EXISTS FOR (u:User) REQUIRE u.id IS UNIQUE;
CREATE INDEX user_email IF NOT EXISTS FOR (u:User) ON (u.tenant_id, u.email);

// User properties:
// {
//     id: UUID,
//     tenant_id: UUID,
//     email: String,
//     email_verified: Boolean,
//     phone: String,
//     phone_verified: Boolean,
//     display_name: String,
//     status: String,  // 'active', 'suspended', 'deactivated', 'pending'
//     given_name: String,
//     family_name: String,
//     organization: String,
//     department: String,
//     locale: String,
//     timezone: String,
//     external_id: String,  // SCIM externalId
//     has_passkey: Boolean,
//     has_totp: Boolean,
//     has_password: Boolean,
//     preferred_auth_method: String,
//     login_count: Integer,
//     last_login_at: DateTime,
//     created_at: DateTime,
//     updated_at: DateTime
// }

// ============================================================
// PASSKEY CREDENTIAL NODE
// ============================================================
CREATE CONSTRAINT passkey_id IF NOT EXISTS FOR (p:Passkey) REQUIRE p.id IS UNIQUE;
CREATE INDEX passkey_credential_id IF NOT EXISTS FOR (p:Passkey) ON (p.credential_id);

// Passkey properties:
// {
//     id: UUID,
//     credential_id: String,      // base64url
//     public_key: String,         // base64url COSE key
//     public_key_alg: Integer,    // COSE algorithm ID
//     sign_count: Long,
//     aaguid: String,
//     authenticator_name: String,
//     transports: List<String>,
//     backup_eligible: Boolean,
//     backup_state: Boolean,
//     is_discoverable: Boolean,
//     attestation_type: String,
//     attestation_object: String,
//     device_name: String,
//     use_count: Integer,
//     last_used_at: DateTime,
//     created_at: DateTime,
//     revoked_at: DateTime
// }

// ============================================================
// TOTP CREDENTIAL NODE
// ============================================================
CREATE CONSTRAINT totp_id IF NOT EXISTS FOR (t:TOTP) REQUIRE t.id IS UNIQUE;

// TOTP properties:
// {
//     id: UUID,
//     secret_encrypted: String,   // base64 of AES-256-GCM ciphertext
//     algorithm: String,
//     digits: Integer,
//     period: Integer,
//     verified: Boolean,
//     recovery_codes_hash: List<String>,
//     use_count: Integer,
//     last_used_at: DateTime,
//     created_at: DateTime,
//     revoked_at: DateTime
// }

// ============================================================
// DEVICE NODE
// ============================================================
CREATE CONSTRAINT device_id IF NOT EXISTS FOR (d:Device) REQUIRE d.id IS UNIQUE;
CREATE INDEX device_fingerprint IF NOT EXISTS FOR (d:Device) ON (d.fingerprint_hash);

// Device properties:
// {
//     id: UUID,
//     fingerprint_hash: String,
//     device_type: String,       // 'mobile', 'desktop', 'tablet'
//     os_family: String,
//     os_version: String,
//     browser_family: String,
//     browser_version: String,
//     screen_resolution: String,
//     trust_level: String,       // 'trusted', 'known', 'unknown', 'blocked'
//     friendly_name: String,
//     canvas_hash: String,
//     webgl_hash: String,
//     first_seen_at: DateTime,
//     last_seen_at: DateTime
// }

// ============================================================
// SESSION NODE
// ============================================================
CREATE CONSTRAINT session_id IF NOT EXISTS FOR (s:Session) REQUIRE s.id IS UNIQUE;

// Session properties:
// {
//     id: UUID,
//     auth_method: String,
//     ip_address: String,
//     country_code: String,
//     city: String,
//     risk_score: Float,
//     step_up_verified_at: DateTime,
//     last_active_at: DateTime,
//     expires_at: DateTime,
//     revoked_at: DateTime,
//     revoke_reason: String,
//     created_at: DateTime
// }

// ============================================================
// IP ADDRESS NODE
// ============================================================
CREATE CONSTRAINT ip_id IF NOT EXISTS FOR (i:IPAddress) REQUIRE i.address IS UNIQUE;

// IPAddress properties:
// {
//     address: String,
//     is_tor: Boolean,
//     is_vpn: Boolean,
//     is_proxy: Boolean,
//     is_datacenter: Boolean,
//     isp: String,
//     asn: String,
//     first_seen_at: DateTime,
//     last_seen_at: DateTime,
//     reputation_score: Float,
//     blocked: Boolean,
//     block_reason: String,
//     block_expires_at: DateTime
// }

// ============================================================
// GEOLOCATION NODE
// ============================================================
CREATE CONSTRAINT geo_id IF NOT EXISTS FOR (g:GeoLocation) REQUIRE g.id IS UNIQUE;

// GeoLocation properties:
// {
//     id: String,               // 'US:NY:NewYork' or similar composite key
//     country_code: String,
//     region: String,
//     city: String,
//     latitude: Float,
//     longitude: Float
// }

// ============================================================
// OAUTH PROVIDER NODE
// ============================================================
CREATE CONSTRAINT oauth_provider_id IF NOT EXISTS FOR (op:OAuthProvider) REQUIRE op.id IS UNIQUE;

// OAuthProvider properties:
// {
//     id: UUID,
//     tenant_id: UUID,
//     provider_type: String,
//     client_id: String,
//     config: Map,              // provider-specific configuration
//     is_enabled: Boolean,
//     created_at: DateTime,
//     updated_at: DateTime
// }

// ============================================================
// OAUTH IDENTITY NODE
// ============================================================
CREATE CONSTRAINT oauth_identity_id IF NOT EXISTS FOR (oi:OAuthIdentity) REQUIRE oi.id IS UNIQUE;

// OAuthIdentity properties:
// {
//     id: UUID,
//     provider_user_id: String,
//     profile_data: Map,
//     access_token_encrypted: String,
//     refresh_token_encrypted: String,
//     token_expires_at: DateTime,
//     created_at: DateTime,
//     updated_at: DateTime
// }

// ============================================================
// SAML IDP NODE
// ============================================================
CREATE CONSTRAINT saml_idp_id IF NOT EXISTS FOR (si:SAMLIdP) REQUIRE si.id IS UNIQUE;

// SAMLIdP properties:
// {
//     id: UUID,
//     tenant_id: UUID,
//     entity_id: String,
//     sso_url: String,
//     slo_url: String,
//     certificate_pem: String,
//     name_id_format: String,
//     attribute_mapping: Map,
//     sign_requests: Boolean,
//     is_enabled: Boolean,
//     created_at: DateTime,
//     updated_at: DateTime
// }

// ============================================================
// SCIM GROUP NODE
// ============================================================
CREATE CONSTRAINT scim_group_id IF NOT EXISTS FOR (sg:SCIMGroup) REQUIRE sg.id IS UNIQUE;

// SCIMGroup properties:
// {
//     id: UUID,
//     tenant_id: UUID,
//     directory_id: UUID,
//     external_id: String,
//     display_name: String,
//     created_at: DateTime,
//     updated_at: DateTime
// }

// ============================================================
// AUTHENTICATOR MODEL NODE (AAGUID registry)
// ============================================================
CREATE CONSTRAINT authenticator_aaguid IF NOT EXISTS FOR (a:Authenticator) REQUIRE a.aaguid IS UNIQUE;

// Authenticator properties:
// {
//     aaguid: String,
//     name: String,            // 'iCloud Keychain', 'Google Password Manager', 'YubiKey 5'
//     vendor: String,
//     type: String,            // 'platform', 'cross-platform'
//     transports: List<String>,
//     icon_url: String
// }
```

### Relationship Types

```cypher
// ============================================================
// CORE IDENTITY RELATIONSHIPS
// ============================================================

// Tenant ownership
// (User)-[:BELONGS_TO]->(Tenant)
// (OAuthProvider)-[:CONFIGURED_FOR]->(Tenant)
// (SAMLIdP)-[:CONFIGURED_FOR]->(Tenant)
// (SCIMGroup)-[:BELONGS_TO]->(Tenant)

// Credential ownership
// (User)-[:HAS_PASSKEY {registered_at: DateTime, is_primary: Boolean}]->(Passkey)
// (User)-[:HAS_TOTP {enrolled_at: DateTime}]->(TOTP)

// Passkey-to-Authenticator linkage
// (Passkey)-[:CREATED_BY]->(Authenticator)

// Device associations
// (User)-[:USES_DEVICE {trust_level: String, first_used_at: DateTime, last_used_at: DateTime, session_count: Integer}]->(Device)
// (Passkey)-[:REGISTERED_ON]->(Device)

// Session relationships
// (User)-[:HAS_SESSION]->(Session)
// (Session)-[:ON_DEVICE]->(Device)
// (Session)-[:FROM_IP]->(IPAddress)
// (Session)-[:FROM_LOCATION]->(GeoLocation)
// (Session)-[:AUTHENTICATED_WITH_PASSKEY]->(Passkey)
// (Session)-[:AUTHENTICATED_WITH_TOTP]->(TOTP)

// OAuth relationships
// (User)-[:LINKED_OAUTH {linked_at: DateTime}]->(OAuthIdentity)
// (OAuthIdentity)-[:VIA_PROVIDER]->(OAuthProvider)

// SAML relationships
// (User)-[:AUTHENTICATED_VIA_SAML {last_at: DateTime, assertion_count: Integer}]->(SAMLIdP)

// SCIM group membership
// (User)-[:MEMBER_OF {since: DateTime, provisioned_by: String}]->(SCIMGroup)

// ============================================================
// TRUST AND RISK RELATIONSHIPS
// ============================================================

// IP address to geolocation
// (IPAddress)-[:LOCATED_IN]->(GeoLocation)

// Device sharing detection (fraud ring)
// Implicit: when multiple users share the same Device node,
// the graph naturally reveals device sharing
// Query: MATCH (u1:User)-[:USES_DEVICE]->(d:Device)<-[:USES_DEVICE]-(u2:User)
//        WHERE u1 <> u2 RETURN u1, d, u2

// IP sharing detection
// Implicit: when multiple users share the same IPAddress node
// Query: MATCH (s1:Session)-[:FROM_IP]->(ip:IPAddress)<-[:FROM_IP]-(s2:Session)
//        WHERE s1.user_id <> s2.user_id RETURN DISTINCT ip, count(DISTINCT s1.user_id)

// Impossible travel detection
// Done by comparing consecutive sessions' GeoLocation nodes and timestamps

// ============================================================
// CROSS-PLATFORM PASSKEY SYNC RELATIONSHIPS
// ============================================================

// (Passkey)-[:SYNCED_VIA {sync_provider: String}]->(Passkey)
// Represents two passkey credentials that are backed-up copies of each other
// (e.g., same passkey on iPhone and MacBook via iCloud Keychain)
```

### Key Graph Queries for Authentication and Risk

```cypher
// ============================================================
// AUTHENTICATION FLOW: Find user's active passkeys
// ============================================================
MATCH (u:User {email: $email, tenant_id: $tenant_id})-[:HAS_PASSKEY]->(p:Passkey)
WHERE p.revoked_at IS NULL
RETURN p.credential_id, p.public_key, p.public_key_alg, p.sign_count,
       p.transports, p.backup_eligible, p.device_name
ORDER BY p.last_used_at DESC;

// ============================================================
// RISK: Detect shared devices across users (fraud ring indicator)
// ============================================================
MATCH (u1:User)-[:USES_DEVICE]->(d:Device)<-[:USES_DEVICE]-(u2:User)
WHERE u1.tenant_id = $tenant_id AND u1 <> u2
WITH d, collect(DISTINCT u1) + collect(DISTINCT u2) AS users
WHERE size(users) > 1
RETURN d.fingerprint_hash, d.device_type, d.os_family,
       [u IN users | {id: u.id, email: u.email}] AS shared_users,
       size(users) AS user_count
ORDER BY user_count DESC;

// ============================================================
// RISK: Impossible travel detection
// ============================================================
MATCH (u:User {id: $user_id})-[:HAS_SESSION]->(s1:Session)-[:FROM_LOCATION]->(g1:GeoLocation),
      (u)-[:HAS_SESSION]->(s2:Session)-[:FROM_LOCATION]->(g2:GeoLocation)
WHERE s1.created_at < s2.created_at
  AND g1.id <> g2.id
  AND duration.between(s1.created_at, s2.created_at).hours < 4
WITH s1, s2, g1, g2,
     point.distance(
       point({latitude: g1.latitude, longitude: g1.longitude}),
       point({latitude: g2.latitude, longitude: g2.longitude})
     ) / 1000 AS distance_km,
     duration.between(s1.created_at, s2.created_at).minutes AS time_minutes
WHERE distance_km / (time_minutes / 60.0) > 1000  // > 1000 km/h = impossible
RETURN s1, s2, g1, g2, distance_km, time_minutes;

// ============================================================
// RISK: Identify users logging in from known-bad IPs
// ============================================================
MATCH (u:User)-[:HAS_SESSION]->(s:Session)-[:FROM_IP]->(ip:IPAddress)
WHERE ip.blocked = true OR ip.is_tor = true OR ip.reputation_score > 80
  AND s.created_at > datetime() - duration('P7D')
RETURN u.id, u.email, ip.address, ip.is_tor, ip.reputation_score,
       count(s) AS session_count
ORDER BY session_count DESC;

// ============================================================
// ADMIN: User's complete identity graph
// ============================================================
MATCH path = (u:User {id: $user_id})-[*1..2]-(connected)
RETURN path;
// Returns the user's passkeys, devices, sessions, OAuth identities,
// SCIM groups, IP addresses, and geolocations in one query

// ============================================================
// ANALYTICS: Authentication method adoption by tenant
// ============================================================
MATCH (t:Tenant {id: $tenant_id})<-[:BELONGS_TO]-(u:User)
WITH t,
     count(u) AS total_users,
     count(CASE WHEN u.has_passkey THEN 1 END) AS passkey_users,
     count(CASE WHEN u.has_totp THEN 1 END) AS totp_users,
     count(CASE WHEN u.has_password AND NOT u.has_passkey THEN 1 END) AS password_only
RETURN total_users, passkey_users, totp_users, password_only,
       toFloat(passkey_users) / total_users AS passkey_adoption_rate;

// ============================================================
// MIGRATION: Find users who should be nudged to adopt passkeys
// ============================================================
MATCH (u:User {tenant_id: $tenant_id})
WHERE u.has_password = true
  AND u.has_passkey = false
  AND u.status = 'active'
  AND u.login_count > 5  // engaged users
OPTIONAL MATCH (u)-[:USES_DEVICE]->(d:Device)
WHERE d.device_type IN ['mobile', 'desktop']
  AND d.os_family IN ['iOS', 'macOS', 'Android', 'Windows']  // platforms with passkey support
WITH u, collect(DISTINCT d.os_family) AS supported_platforms
WHERE size(supported_platforms) > 0
RETURN u.id, u.email, u.login_count, supported_platforms
ORDER BY u.login_count DESC
LIMIT 1000;

// ============================================================
// RISK: Account takeover detection -- new device + new location + high-value action
// ============================================================
MATCH (u:User {id: $user_id})-[:USES_DEVICE]->(known_d:Device)
WHERE known_d.trust_level IN ['trusted', 'known']
WITH u, collect(known_d.fingerprint_hash) AS known_fingerprints
MATCH (u)-[:HAS_SESSION]->(s:Session)-[:ON_DEVICE]->(new_d:Device)
WHERE NOT new_d.fingerprint_hash IN known_fingerprints
  AND s.created_at > datetime() - duration('PT1H')
OPTIONAL MATCH (s)-[:FROM_LOCATION]->(geo:GeoLocation)
RETURN s.id, new_d.fingerprint_hash, new_d.os_family, new_d.browser_family,
       geo.country_code, geo.city, s.risk_score;
```

---

## Time-Series Model (TimescaleDB): Events and Analytics

TimescaleDB runs as a PostgreSQL extension, so it shares the same connection, tooling, and query language. The time-series tables are hypertables that partition data by time automatically.

### Authentication Events Hypertable

```sql
-- ============================================================
-- AUTHENTICATION EVENTS (TimescaleDB hypertable)
-- ============================================================
CREATE TABLE auth_events (
    time            TIMESTAMPTZ NOT NULL,
    event_id        UUID NOT NULL DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    user_id         UUID,
    session_id      UUID,
    event_type      VARCHAR(64) NOT NULL,
    auth_method     VARCHAR(32),
    credential_id   VARCHAR(1023),
    device_id       UUID,
    ip_address      INET,
    country_code    CHAR(2),
    city            VARCHAR(128),
    risk_score      REAL,
    latency_ms      REAL,
    success         BOOLEAN NOT NULL DEFAULT TRUE,
    error_code      VARCHAR(64),
    user_agent      TEXT,
    details         JSONB DEFAULT '{}'::jsonb
);

-- Convert to hypertable with 1-day chunks
SELECT create_hypertable('auth_events', 'time', chunk_time_interval => INTERVAL '1 day');

-- Indexes on the hypertable
CREATE INDEX idx_events_tenant ON auth_events (tenant_id, time DESC);
CREATE INDEX idx_events_user ON auth_events (user_id, time DESC) WHERE user_id IS NOT NULL;
CREATE INDEX idx_events_type ON auth_events (event_type, time DESC);
CREATE INDEX idx_events_ip ON auth_events (ip_address, time DESC);

-- Compression policy: compress chunks older than 7 days
SELECT add_compression_policy('auth_events', INTERVAL '7 days');

-- Retention policy: drop data older than 2 years (configurable per tenant)
SELECT add_retention_policy('auth_events', INTERVAL '2 years');
```

### Risk Signal Events

```sql
-- ============================================================
-- RISK SIGNALS (detailed risk breakdown per authentication event)
-- ============================================================
CREATE TABLE risk_signals (
    time            TIMESTAMPTZ NOT NULL,
    signal_id       UUID NOT NULL DEFAULT gen_random_uuid(),
    event_id        UUID NOT NULL,           -- references auth_events.event_id
    tenant_id       UUID NOT NULL,
    user_id         UUID,
    signal_type     VARCHAR(64) NOT NULL,
    signal_score    REAL NOT NULL,
    confidence      REAL,
    details         JSONB DEFAULT '{}'::jsonb
);

SELECT create_hypertable('risk_signals', 'time', chunk_time_interval => INTERVAL '1 day');

CREATE INDEX idx_risk_tenant ON risk_signals (tenant_id, time DESC);
CREATE INDEX idx_risk_user ON risk_signals (user_id, time DESC) WHERE user_id IS NOT NULL;
CREATE INDEX idx_risk_type ON risk_signals (signal_type, time DESC);

SELECT add_compression_policy('risk_signals', INTERVAL '7 days');
```

### Rate Limiting Events

```sql
-- ============================================================
-- RATE LIMIT EVENTS (for sliding-window rate limiting)
-- ============================================================
CREATE TABLE rate_limit_events (
    time            TIMESTAMPTZ NOT NULL,
    tenant_id       UUID NOT NULL,
    bucket_key      VARCHAR(512) NOT NULL,
    action_type     VARCHAR(32) NOT NULL,
    ip_address      INET,
    was_blocked     BOOLEAN NOT NULL DEFAULT FALSE
);

SELECT create_hypertable('rate_limit_events', 'time', chunk_time_interval => INTERVAL '1 hour');

CREATE INDEX idx_rate_limit_bucket ON rate_limit_events (tenant_id, bucket_key, action_type, time DESC);

-- Aggressive retention: keep only 24 hours
SELECT add_retention_policy('rate_limit_events', INTERVAL '1 day');
```

### Pre-Aggregated Analytics (Continuous Aggregates)

```sql
-- ============================================================
-- HOURLY AUTHENTICATION METRICS (continuous aggregate)
-- ============================================================
CREATE MATERIALIZED VIEW analytics_hourly
WITH (timescaledb.continuous) AS
SELECT
    time_bucket('1 hour', time) AS hour,
    tenant_id,
    auth_method,
    event_type,
    count(*) AS event_count,
    count(DISTINCT user_id) AS unique_users,
    count(*) FILTER (WHERE success = true) AS success_count,
    count(*) FILTER (WHERE success = false) AS failure_count,
    avg(risk_score) AS avg_risk_score,
    max(risk_score) AS max_risk_score,
    percentile_cont(0.5) WITHIN GROUP (ORDER BY latency_ms) AS p50_latency_ms,
    percentile_cont(0.95) WITHIN GROUP (ORDER BY latency_ms) AS p95_latency_ms,
    percentile_cont(0.99) WITHIN GROUP (ORDER BY latency_ms) AS p99_latency_ms
FROM auth_events
GROUP BY hour, tenant_id, auth_method, event_type;

-- Refresh policy: keep the aggregate up to date
SELECT add_continuous_aggregate_policy('analytics_hourly',
    start_offset => INTERVAL '3 hours',
    end_offset => INTERVAL '1 hour',
    schedule_interval => INTERVAL '1 hour');

-- ============================================================
-- DAILY AUTHENTICATION METRICS (continuous aggregate on top of hourly)
-- ============================================================
CREATE MATERIALIZED VIEW analytics_daily
WITH (timescaledb.continuous) AS
SELECT
    time_bucket('1 day', hour) AS day,
    tenant_id,
    auth_method,
    event_type,
    sum(event_count) AS event_count,
    sum(unique_users) AS unique_users,
    sum(success_count) AS success_count,
    sum(failure_count) AS failure_count,
    avg(avg_risk_score) AS avg_risk_score,
    max(max_risk_score) AS max_risk_score,
    avg(p50_latency_ms) AS avg_p50_latency_ms,
    avg(p95_latency_ms) AS avg_p95_latency_ms
FROM analytics_hourly
GROUP BY day, tenant_id, auth_method, event_type;

SELECT add_continuous_aggregate_policy('analytics_daily',
    start_offset => INTERVAL '3 days',
    end_offset => INTERVAL '1 day',
    schedule_interval => INTERVAL '1 day');

-- ============================================================
-- AUTH METHOD ADOPTION DAILY (continuous aggregate)
-- ============================================================
CREATE MATERIALIZED VIEW auth_method_adoption_daily
WITH (timescaledb.continuous) AS
SELECT
    time_bucket('1 day', time) AS day,
    tenant_id,
    count(DISTINCT user_id) FILTER (WHERE auth_method = 'passkey' AND success = true) AS passkey_users,
    count(DISTINCT user_id) FILTER (WHERE auth_method = 'magic_link' AND success = true) AS magic_link_users,
    count(DISTINCT user_id) FILTER (WHERE auth_method = 'otp_email' AND success = true) AS otp_email_users,
    count(DISTINCT user_id) FILTER (WHERE auth_method = 'otp_sms' AND success = true) AS otp_sms_users,
    count(DISTINCT user_id) FILTER (WHERE auth_method = 'totp' AND success = true) AS totp_users,
    count(DISTINCT user_id) FILTER (WHERE auth_method = 'social_oauth' AND success = true) AS social_users,
    count(DISTINCT user_id) FILTER (WHERE auth_method = 'saml' AND success = true) AS saml_users,
    count(DISTINCT user_id) FILTER (WHERE auth_method = 'password' AND success = true) AS password_users,
    count(DISTINCT user_id) AS total_active_users
FROM auth_events
WHERE event_type = 'login.success'
GROUP BY day, tenant_id;

SELECT add_continuous_aggregate_policy('auth_method_adoption_daily',
    start_offset => INTERVAL '3 days',
    end_offset => INTERVAL '1 day',
    schedule_interval => INTERVAL '1 day');

-- ============================================================
-- RISK SIGNAL TRENDS (continuous aggregate)
-- ============================================================
CREATE MATERIALIZED VIEW risk_signal_trends_hourly
WITH (timescaledb.continuous) AS
SELECT
    time_bucket('1 hour', time) AS hour,
    tenant_id,
    signal_type,
    count(*) AS signal_count,
    avg(signal_score) AS avg_score,
    max(signal_score) AS max_score,
    count(DISTINCT user_id) AS affected_users
FROM risk_signals
GROUP BY hour, tenant_id, signal_type;

SELECT add_continuous_aggregate_policy('risk_signal_trends_hourly',
    start_offset => INTERVAL '3 hours',
    end_offset => INTERVAL '1 hour',
    schedule_interval => INTERVAL '1 hour');
```

### A/B Test Event Tracking

```sql
-- ============================================================
-- AB TEST EVENTS (tracked in time-series for conversion analysis)
-- ============================================================
CREATE TABLE ab_test_events (
    time            TIMESTAMPTZ NOT NULL,
    tenant_id       UUID NOT NULL,
    experiment_id   UUID NOT NULL,
    user_id         UUID NOT NULL,
    variant         VARCHAR(64) NOT NULL,
    event_type      VARCHAR(32) NOT NULL,    -- 'assigned', 'started', 'completed', 'dropped_off'
    auth_method     VARCHAR(32),
    latency_ms      REAL,
    details         JSONB DEFAULT '{}'::jsonb
);

SELECT create_hypertable('ab_test_events', 'time', chunk_time_interval => INTERVAL '1 day');

CREATE INDEX idx_ab_experiment ON ab_test_events (experiment_id, variant, time DESC);
CREATE INDEX idx_ab_tenant ON ab_test_events (tenant_id, time DESC);

-- ============================================================
-- AB TEST RESULTS (continuous aggregate)
-- ============================================================
CREATE MATERIALIZED VIEW ab_test_results_daily
WITH (timescaledb.continuous) AS
SELECT
    time_bucket('1 day', time) AS day,
    tenant_id,
    experiment_id,
    variant,
    count(*) FILTER (WHERE event_type = 'assigned') AS assignments,
    count(*) FILTER (WHERE event_type = 'started') AS starts,
    count(*) FILTER (WHERE event_type = 'completed') AS completions,
    count(*) FILTER (WHERE event_type = 'dropped_off') AS drop_offs,
    avg(latency_ms) FILTER (WHERE event_type = 'completed') AS avg_completion_latency_ms,
    percentile_cont(0.95) WITHIN GROUP (ORDER BY latency_ms)
        FILTER (WHERE event_type = 'completed') AS p95_completion_latency_ms
FROM ab_test_events
GROUP BY day, tenant_id, experiment_id, variant;

SELECT add_continuous_aggregate_policy('ab_test_results_daily',
    start_offset => INTERVAL '3 days',
    end_offset => INTERVAL '1 day',
    schedule_interval => INTERVAL '1 day');
```

---

## Supplementary PostgreSQL Tables

Some data is better served by a standard relational table alongside the graph and time-series stores. These tables handle transactional, short-lived, or highly sensitive data.

```sql
-- ============================================================
-- VERIFICATION TOKENS (magic links and OTP -- short-lived, transactional)
-- ============================================================
CREATE TABLE verification_tokens (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    user_id         UUID,
    token_type      VARCHAR(16) NOT NULL,
    token_hash      VARCHAR(128) NOT NULL,
    destination     VARCHAR(320) NOT NULL,
    purpose         VARCHAR(32) NOT NULL DEFAULT 'login',
    attempts        SMALLINT NOT NULL DEFAULT 0,
    max_attempts    SMALLINT NOT NULL DEFAULT 5,
    ip_address      INET,
    expires_at      TIMESTAMPTZ NOT NULL,
    consumed_at     TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_vtokens_hash ON verification_tokens (token_hash) WHERE consumed_at IS NULL;
CREATE INDEX idx_vtokens_expiry ON verification_tokens (expires_at) WHERE consumed_at IS NULL;

-- ============================================================
-- REFRESH TOKENS (sensitive, transactional)
-- ============================================================
CREATE TABLE refresh_tokens (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    session_id      UUID NOT NULL,           -- references Session node in Neo4j
    token_hash      VARCHAR(128) NOT NULL UNIQUE,
    family_id       UUID NOT NULL,
    generation      INTEGER NOT NULL DEFAULT 1,
    expires_at      TIMESTAMPTZ NOT NULL,
    consumed_at     TIMESTAMPTZ,
    revoked_at      TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_refresh_family ON refresh_tokens (family_id);
CREATE INDEX idx_refresh_hash ON refresh_tokens (token_hash) WHERE revoked_at IS NULL;

-- ============================================================
-- WEBAUTHN CHALLENGES (ephemeral, transactional)
-- ============================================================
CREATE TABLE webauthn_challenges (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    user_id         UUID,
    challenge       VARCHAR(512) NOT NULL,
    ceremony_type   VARCHAR(16) NOT NULL,
    options         JSONB NOT NULL DEFAULT '{}',
    expires_at      TIMESTAMPTZ NOT NULL,
    consumed_at     TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_challenges_lookup ON webauthn_challenges (challenge) WHERE consumed_at IS NULL;

-- ============================================================
-- OAUTH AUTHORIZATION CODES (ephemeral, transactional)
-- ============================================================
CREATE TABLE oauth_authorization_codes (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    user_id         UUID NOT NULL,
    code_hash       VARCHAR(128) NOT NULL UNIQUE,
    redirect_uri    TEXT NOT NULL,
    scopes          TEXT[] NOT NULL,
    params          JSONB NOT NULL DEFAULT '{}',
    expires_at      TIMESTAMPTZ NOT NULL,
    consumed_at     TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_oauth_codes ON oauth_authorization_codes (code_hash) WHERE consumed_at IS NULL;
```

---

## Data Flow Architecture

```
                       +--------------+
                       |   Client     |
                       |  (Browser/   |
                       |   Mobile)    |
                       +------+-------+
                              |
                              v
                   +----------+----------+
                   |    Auth SDK API      |
                   |   (Go / Rust)       |
                   +---+-----+------+----+
                       |     |      |
            +----------+  +--+--+   +-----------+
            |             |     |               |
            v             v     v               v
     +------+------+ +----+----+-----+  +-------+--------+
     |   Neo4j     | | PostgreSQL    |  | TimescaleDB    |
     |  (Graph)    | | (Transactional|  | (Events &      |
     |             | |  tokens,      |  |  Analytics)    |
     | - Users     | |  challenges,  |  |                |
     | - Passkeys  | |  refresh      |  | - auth_events  |
     | - Devices   | |  tokens)      |  | - risk_signals |
     | - Sessions  | |               |  | - rate_limits  |
     | - IPs       | +---------------+  | - ab_tests     |
     | - Geos      |                    | - aggregates   |
     | - OAuth     |                    +----------------+
     | - SAML      |
     | - SCIM      |
     +-------------+
```

### Write Path (Login with Passkey)

1. Client submits authenticator response to API
2. API reads WebAuthn challenge from PostgreSQL (transactional)
3. API reads user + passkey + credential from Neo4j (graph)
4. API validates signature against stored public key
5. API creates/updates session node and relationships in Neo4j
6. API issues refresh token, stores in PostgreSQL (transactional)
7. API writes `auth_events` row to TimescaleDB (time-series)
8. API asynchronously writes risk signals to TimescaleDB
9. API returns JWT + refresh token to client

### Read Path (Admin Dashboard)

1. Dashboard requests analytics from API
2. API reads continuous aggregates from TimescaleDB (pre-computed)
3. Dashboard requests user detail
4. API reads user identity graph from Neo4j (single traversal returns all related entities)
5. Dashboard requests risk analysis
6. API queries Neo4j for fraud patterns (shared devices, impossible travel)
7. API queries TimescaleDB for risk signal trends

---

## Pros and Cons for Passwordless Auth SDK

### Pros

1. **Fraud ring detection is a first-class query, not a batch job.** The graph query "find all users who share a device or IP address" is a simple traversal in Neo4j, returning results in milliseconds. In a relational database, this requires self-joins across millions of session rows. For the AI-native anomaly detection features in the README, this is transformative -- the graph enables real-time fraud detection that relational databases cannot match.

2. **User identity graph is a single query.** The admin dashboard's "show me everything about this user" view -- their credentials, devices, sessions, linked social accounts, SCIM groups, recent login locations -- is one Cypher query (`MATCH path = (u:User {id: $id})-[*1..2]-(connected) RETURN path`). In a relational model, this is 6+ JOINs. The graph model makes the admin experience feel instant.

3. **Impossible travel detection is native.** Neo4j's built-in spatial functions calculate distances between GeoLocation nodes. Combined with temporal comparisons between Session nodes, impossible travel detection is a pattern-match query, not a custom batch computation.

4. **Cross-platform passkey sync relationships are modelled naturally.** The SYNCED_VIA relationship between Passkey nodes explicitly represents the relationship between a passkey on an iPhone and the same passkey synced to a MacBook via iCloud Keychain. Understanding sync topology helps the SDK guide users ("this passkey is available on 3 of your devices").

5. **TimescaleDB continuous aggregates eliminate analytics ETL.** The admin dashboard reads from pre-computed materialized views that update automatically. There is no separate analytics pipeline, no nightly batch jobs, no stale dashboards. Authentication method adoption rates, risk trends, and A/B test results are always current.

6. **Time-series compression and retention are automatic.** TimescaleDB compresses old event chunks by 10-20x and drops expired data per the retention policy. The auth_events table does not grow unboundedly, and operational teams do not need to manually manage partitions.

7. **ML feature extraction from the graph is powerful.** Graph features (degree centrality, community detection, PageRank on device-sharing networks) provide rich inputs for the anomaly detection ML models. These features are expensive to compute from relational tables but native to graph databases.

### Cons

1. **Three databases to operate.** Neo4j + PostgreSQL + TimescaleDB means three connection strings, three backup strategies, three monitoring dashboards, three upgrade cycles. For a self-hosted SDK targeting mid-market teams, this is a significant operational burden. It directly conflicts with the README's emphasis on self-hosted simplicity.

2. **Neo4j is not open-source for production use.** Neo4j Community Edition is GPLv3 (copyleft), and Neo4j Enterprise Edition requires a commercial licence. For an SDK that emphasises open-source core with a permissive licence, using Neo4j introduces a licensing dependency that constrains the SDK's own licensing options. Alternative: Memgraph (Apache 2.0) or FalkorDB (BSD).

3. **Transactional consistency across databases is not guaranteed.** If the Neo4j write succeeds but the TimescaleDB write fails (or vice versa), the system is in an inconsistent state. The SDK must implement compensating transactions, saga patterns, or accept eventual consistency between stores. This is complex to implement correctly and even harder to test.

4. **No foreign key enforcement between Neo4j and PostgreSQL.** The refresh_tokens table in PostgreSQL references a session_id that is a node in Neo4j. There is no referential integrity enforcement across databases. Orphaned tokens or dangling references are possible if nodes are deleted without cleaning up the corresponding PostgreSQL rows.

5. **Neo4j Cypher query performance is less predictable.** Cypher query plans are harder to analyse and optimise than SQL EXPLAIN plans. A graph traversal that touches unexpected node counts can cause latency spikes. The team needs Neo4j-specific expertise that is harder to hire for than PostgreSQL expertise.

6. **TimescaleDB adds dependency complexity.** While TimescaleDB runs as a PostgreSQL extension, it requires specific PostgreSQL builds and versions. Some managed PostgreSQL providers (e.g., basic RDS PostgreSQL) do not support TimescaleDB. Self-hosted deployments need to compile or obtain TimescaleDB-enabled PostgreSQL builds.

7. **Testing requires three database environments.** Integration tests need a Neo4j instance, a PostgreSQL instance, and a TimescaleDB instance. CI/CD pipelines are more complex. Developer laptops need all three databases running for local development. Docker Compose mitigates this but does not eliminate the complexity.

---

## Technology Recommendations

| Component | Recommendation |
|-----------|---------------|
| **Graph database** | Memgraph (Apache 2.0 licence, Cypher-compatible) or FalkorDB (BSD) for open-source compatibility. Neo4j Enterprise if commercial licensing is acceptable. |
| **Time-series database** | TimescaleDB (Apache 2.0 licence, PostgreSQL extension) |
| **Transactional database** | PostgreSQL 16+ (for challenges, tokens, authorization codes) |
| **Graph query language** | Cypher (supported by Neo4j, Memgraph, FalkorDB) or GQL (ISO standard, emerging) |
| **Data sync** | Change Data Capture from PostgreSQL to Neo4j using Debezium or custom sync service |
| **Caching** | Redis for session lookups and rate limiting (supplements the graph and time-series stores) |
| **Graph visualisation** | Neo4j Bloom or custom D3.js force-directed graph for admin dashboard |
| **ML pipeline** | Neo4j Graph Data Science library for graph features; feed into scikit-learn or PyTorch for anomaly detection models |
| **Backup** | Neo4j: neo4j-admin dump. TimescaleDB: pg_dump with timescaledb_pre_restore. PostgreSQL: pg_basebackup. |
| **Container orchestration** | Docker Compose for development; Kubernetes with StatefulSets for production |

---

## Migration and Scaling Considerations

### Initial Deployment (< 10K users)

For initial deployment, consider starting with PostgreSQL-only (matching Suggestion 1 or 3) and adding Neo4j and TimescaleDB when the AI-native features and analytics requirements justify the complexity. The graph model should be designed from day one (in the domain model and API layer) even if the initial storage is relational, so the migration to Neo4j is a storage-layer swap, not a domain model rewrite.

If starting with the full polyglot stack from day one, use Docker Compose with:
- Neo4j Community Edition (development only; evaluate Memgraph for production)
- TimescaleDB (single PostgreSQL instance with the extension)
- PostgreSQL (same instance as TimescaleDB, separate schemas)

### Growth Phase (10K - 500K users)

- **Separate the PostgreSQL and TimescaleDB instances.** TimescaleDB's compression and continuous aggregate workload benefits from dedicated resources.
- **Neo4j read replicas** for fraud detection queries that should not impact authentication latency.
- **Implement saga pattern** for cross-database consistency. Use an outbox table in PostgreSQL to publish events that are consumed by Neo4j and TimescaleDB asynchronously.
- **Add Redis** for session validation caching. The graph is authoritative; Redis is the fast path.

### Scale Phase (500K - 10M users)

- **Neo4j clustering** (Enterprise or Memgraph cluster) for high-availability graph reads.
- **TimescaleDB multi-node** for distributed time-series storage if event volume exceeds single-node capacity.
- **Shard Neo4j by tenant.** Large enterprise tenants get their own Neo4j instance for data isolation.
- **Graph Data Science workloads** run on a dedicated read replica to avoid impacting transactional graph operations.

### Enterprise Phase (10M+ users)

- **Per-region deployment** with a Neo4j instance, TimescaleDB instance, and PostgreSQL instance in each region. Inter-region replication is handled at the application layer (event forwarding) rather than database-native replication.
- **Graph federation** for cross-region fraud detection. A central analytics Neo4j instance receives anonymised graph data from regional instances for global fraud ring analysis.
- **Data lake export.** TimescaleDB events export to S3/Parquet for long-term storage and ML training. Neo4j subgraphs export to a graph analytics platform (Apache TinkerPop, Amazon Neptune) for batch processing.

### Migration Path from Relational

If the SDK starts with Suggestion 1 (normalised PostgreSQL) and later needs the graph and time-series capabilities:

1. **Phase 1:** Add TimescaleDB as a PostgreSQL extension. Migrate `auth_events` to a hypertable. Add continuous aggregates. This is non-disruptive.
2. **Phase 2:** Deploy Neo4j/Memgraph alongside PostgreSQL. Run a migration script that reads users, credentials, devices, and sessions from PostgreSQL and creates corresponding nodes and relationships in the graph.
3. **Phase 3:** Dual-write: the SDK writes to both PostgreSQL (for backward compatibility) and Neo4j (for graph queries). Read from Neo4j for fraud detection and admin dashboard.
4. **Phase 4:** Once Neo4j is proven in production, deprecate relational reads for identity data. PostgreSQL retains transactional token storage.
