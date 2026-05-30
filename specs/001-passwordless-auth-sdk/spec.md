# Feature Specification: Passwordless Auth SDK

**Feature Branch**: `001-passwordless-auth-sdk`
**Created**: 2026-05-26
**Status**: Draft
**Input**: User description: "Open-source, passkey-first authentication SDK providing WebAuthn, magic links, OTP, session management, social login, OIDC provider, enterprise SSO, admin dashboard, and client SDKs"

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Passkey Registration and Login (Priority: P1)

A developer integrates the SDK into their web application. An end
user visits the application, registers a passkey using their device
biometric (Face ID, Touch ID, or Windows Hello), and subsequently
logs in by authenticating with that passkey. The entire flow —
from clicking "Sign up" to landing on the authenticated dashboard —
takes under 60 seconds on a supported device.

**Why this priority**: Passkey authentication is the core
differentiator and the reason this product exists. Without a
working passkey registration and authentication flow, the SDK has
no value proposition.

**Independent Test**: Can be fully tested by registering a passkey
on a WebAuthn-capable browser and authenticating with it. Delivers
a complete passwordless login experience as a standalone MVP.

**Acceptance Scenarios**:

1. **Given** a new user on a WebAuthn-capable device, **When** they
   initiate passkey registration and complete the biometric prompt,
   **Then** a credential is stored and the user receives a session
   token.
2. **Given** a user with a registered passkey, **When** they initiate
   login and complete the biometric prompt, **Then** they are
   authenticated and receive valid session tokens.
3. **Given** a user on a device that does not support WebAuthn,
   **When** they attempt passkey registration, **Then** they receive
   a clear message indicating their device is unsupported and are
   offered alternative authentication methods.
4. **Given** a user with multiple registered passkeys, **When** they
   log in using the discoverable credential flow (no email required),
   **Then** the system identifies them from the credential and
   authenticates successfully.

---

### User Story 2 - Magic Link and OTP Fallback (Priority: P2)

A user whose device does not support passkeys (or who has not yet
registered one) can authenticate via a time-limited magic link
sent to their email, a 6-digit one-time passcode delivered via
email or SMS, or a TOTP code from an authenticator app (Google
Authenticator, Authy, etc.). These methods serve as onboarding
paths before passkey registration and as fallbacks for unsupported
environments.

**Why this priority**: Not all devices or environments support
WebAuthn. Magic links and OTP provide universal coverage,
ensuring no user is locked out. They also serve as the initial
authentication method before a user registers their first passkey.

**Independent Test**: Can be tested by requesting a magic link or
OTP, receiving it via email/SMS, and completing authentication
without any passkey. Delivers standalone value as a passwordless
login method.

**Acceptance Scenarios**:

1. **Given** a user with a registered email, **When** they request
   a magic link, **Then** they receive an email within 30 seconds
   containing a single-use, time-limited link.
2. **Given** a user who clicks a valid magic link, **When** the
   system verifies the token, **Then** the user is authenticated
   and receives session tokens.
3. **Given** a user who clicks an expired magic link (beyond the
   configured time window), **Then** they see a clear expiration
   message and can request a new link.
4. **Given** a user who requests an OTP via email, **When** they
   enter the correct 6-digit code within the time window, **Then**
   they are authenticated.
5. **Given** a user who enters an incorrect OTP code 5 times,
   **Then** further attempts are blocked and they must request a
   new code.
6. **Given** a user who enrolls a TOTP authenticator app, **When**
   they scan the provisioning QR code and enter the 6-digit code
   displayed in their app, **Then** the TOTP factor is activated
   and can be used for future authentication.
7. **Given** a user with an enrolled TOTP factor, **When** they
   enter the current valid code from their authenticator app,
   **Then** they are authenticated.

---

### User Story 3 - Session Management and Token Refresh (Priority: P3)

After authenticating (via any method), a user receives short-lived
access credentials and long-lived refresh credentials. The user
can view their active sessions across devices and revoke any session
remotely. Stolen refresh credentials are detected and all related
sessions are terminated.

**Why this priority**: Session management is the bridge between
authentication and application use. Without secure token issuance
and refresh, authentication has no lasting value. Session listing
and revocation are table-stakes security features.

**Independent Test**: Can be tested by authenticating, using the
access credential until it expires, refreshing it, and verifying
that revoking a session invalidates all associated credentials.

**Acceptance Scenarios**:

1. **Given** an authenticated user, **When** their access credential
   expires, **Then** they can obtain a new one using their refresh
   credential without re-authenticating.
2. **Given** a refresh credential that has been used once, **When**
   the same credential is presented again (replay), **Then** all
   credentials in that session family are revoked immediately.
3. **Given** a user with sessions on multiple devices, **When** they
   view their session list, **Then** they see each session with
   device type, location, and last-active timestamp.
4. **Given** a user who revokes a specific session, **Then** that
   session and all its associated credentials become immediately
   invalid.

---

### User Story 4 - Social Login via OAuth Providers (Priority: P4)

A user can sign in using their existing Google, Apple, or GitHub
account. The social identity is linked to their SDK identity,
allowing them to later register a passkey for faster future logins.
Social login serves as a low-friction onboarding path.

**Why this priority**: Social login reduces sign-up friction for
users who prefer not to use email-based flows. It is an expected
feature in modern authentication and serves as a bridge to passkey
adoption.

**Independent Test**: Can be tested by initiating a social login
flow, completing the provider consent screen, and verifying the
user is authenticated with a linked social identity.

**Acceptance Scenarios**:

1. **Given** a new user, **When** they click "Sign in with Google"
   and authorize the application, **Then** an account is created
   and they are authenticated.
2. **Given** an existing user with the same email as a social
   provider account, **When** they sign in via that provider,
   **Then** the social identity is linked to their existing account.
3. **Given** a user who has previously linked a social provider,
   **When** they sign in via that provider again, **Then** they are
   authenticated using the existing linked identity.

---

### User Story 5 - Enterprise SSO via SAML and Directory Sync (Priority: P5)

An enterprise customer configures their corporate identity provider
(e.g., Okta, Azure AD) for single sign-on. Their employees log in
using their corporate credentials, and user provisioning is
automatically synchronised from their corporate directory. This
enables the SDK to serve regulated industries and large
organisations.

**Why this priority**: Enterprise SSO is the key differentiator
versus open-source competitors (Hanko lacks SAML/SCIM in its
open-source tier). It unlocks the mid-market and enterprise
customer segment.

**Independent Test**: Can be tested by configuring a SAML identity
provider, initiating an SSO login, and verifying the user is
authenticated. Directory sync can be tested by provisioning a user
via the directory sync endpoint and verifying the account is
created.

**Acceptance Scenarios**:

1. **Given** a configured enterprise identity provider, **When** an
   employee initiates login, **Then** they are redirected to their
   corporate login page and, after authenticating there, are
   returned to the application with a valid session.
2. **Given** a directory sync connection, **When** the enterprise
   IdP creates a new employee, **Then** a corresponding user
   account is automatically provisioned in the SDK.
3. **Given** a directory sync connection, **When** the enterprise
   IdP deactivates an employee, **Then** the corresponding user
   account is deactivated and all active sessions are revoked.

---

### User Story 6 - OIDC Provider for Downstream Applications (Priority: P6)

A developer configures a downstream application (e.g., a SaaS
product using next-auth or passport) to authenticate users via
the SDK using standard OpenID Connect discovery. The downstream
application does not need custom API integration — standard OIDC
libraries work out of the box.

**Why this priority**: Acting as an OIDC provider makes the SDK
interoperable with the entire ecosystem of OIDC-aware applications,
greatly expanding its utility without requiring custom integration
code.

**Independent Test**: Can be tested by pointing a standard OIDC
client library at the SDK's discovery endpoint and completing an
authorization code flow.

**Acceptance Scenarios**:

1. **Given** a registered OIDC client application, **When** a user
   authenticates via the SDK's authorization endpoint, **Then** the
   client receives valid identity and access tokens with standard
   claims.
2. **Given** a public OIDC client (SPA), **When** it requests
   tokens without a code challenge, **Then** the request is rejected
   and a clear error indicates that PKCE is required.
3. **Given** a valid access token, **When** the client calls the
   user info endpoint, **Then** it receives the authenticated
   user's profile claims.

---

### User Story 7 - Admin Dashboard and User Management (Priority: P7)

A tenant administrator accesses a web-based dashboard to view
authentication analytics (method adoption rates, failed-attempt
trends, login funnel drop-off), manage users (search, suspend,
delete), and monitor security events. The dashboard provides
actionable visibility into the authentication system's health.

**Why this priority**: Operational visibility is essential for
production deployment. Administrators need tooling to manage users
and diagnose authentication issues without direct database access.

**Independent Test**: Can be tested by logging into the admin
dashboard, viewing the stats overview, searching for a user, and
suspending an account.

**Acceptance Scenarios**:

1. **Given** an admin user, **When** they access the dashboard,
   **Then** they see a summary of total users, daily active users,
   authentication method breakdown, and failed attempts in the last
   24 hours.
2. **Given** an admin user, **When** they search for a user by
   email, **Then** matching results are displayed with status and
   last-active date.
3. **Given** an admin user, **When** they suspend a user account,
   **Then** the user's status changes to suspended and all their
   active sessions are revoked.
4. **Given** a non-admin user, **When** they attempt to access admin
   endpoints, **Then** they receive an authorization error.

---

### User Story 8 - Developer SDK Integration (Priority: P8)

A developer installs the client SDK via their package manager,
configures it with a base URL and tenant identifier, and has a
working passwordless login integrated into their application. The
SDK handles passkey browser interactions, token lifecycle, and
session management transparently.

**Why this priority**: The client SDK is the primary touchpoint for
developers. A clean, well-documented SDK determines adoption. It
must be available for the two most common server-side languages
(JavaScript/TypeScript and Python) and provide browser-side
WebAuthn helpers.

**Independent Test**: Can be tested by installing the SDK package,
initialising the client, and completing a full authentication flow
against a running server instance.

**Acceptance Scenarios**:

1. **Given** a developer, **When** they install the SDK and
   initialise it with a server URL and tenant ID, **Then** they can
   call authentication methods without additional configuration.
2. **Given** a developer using the browser SDK, **When** they call
   the passkey registration method, **Then** the SDK handles the
   WebAuthn browser interaction and server communication
   transparently.
3. **Given** a developer using the server-side SDK, **When** they
   call the magic link method, **Then** the SDK sends the request
   to the correct endpoint and returns a typed response.

---

### Edge Cases

- What happens when a user registers a passkey on one device and
  attempts to authenticate on a different device that does not have
  the synced credential? The system falls back to cross-device
  authentication (QR code / hybrid transport) or offers magic
  link/OTP as an alternative.
- What happens when the email delivery service is unavailable? The
  system returns an error indicating temporary unavailability and
  suggests the user retry or use an alternative method.
- What happens when a tenant's configured identity provider
  certificate expires? SAML assertion validation fails with a clear
  error, the auth event is logged, and the admin is notified.
- What happens when the same email address is used across multiple
  tenants? Each tenant maintains isolated user records; the same
  email can exist independently in different tenants.
- What happens when a user attempts authentication from a blocked
  or rate-limited IP? The system returns a rate-limit response with
  a retry-after indicator.
- What happens when a SAML assertion is replayed (same assertion ID
  submitted twice)? The system rejects the duplicate and logs a
  security event.
- What happens when a user loses all passkeys and no longer has
  access to their registered email? The user can authenticate using
  a one-time backup recovery code generated during registration. If
  the user has also lost their recovery codes, an admin can verify
  the user's identity out-of-band and issue a recovery link to a
  new email address.

## Clarifications

### Session 2026-05-26

- Q: What account recovery mechanism is available when a user loses all passkeys and email access? → A: Both backup recovery codes (self-service) and admin-initiated recovery (escalation path)
- Q: Is TOTP / authenticator app support in scope for initial release? → A: Yes, include TOTP enrollment and verification as an additional authentication factor
- Q: How is the first admin user created and how are admin roles assigned? → A: Admin bootstrap via a pre-shared API key or CLI command during initial deployment
- Q: What is the retention policy for auth events and expired tokens? → A: 90 days default, configurable per tenant
- Q: How is user data export handled for portability and compliance? → A: Both admin-triggered bulk export per tenant and per-user self-service export, in JSON format

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: System MUST support passkey (FIDO2/WebAuthn)
  registration and authentication as the primary login method.
- **FR-002**: System MUST support magic link authentication via
  time-limited, single-use email links with configurable expiration
  (default 10 minutes).
- **FR-003**: System MUST support one-time passcode delivery via
  email and SMS with configurable code length (default 6 digits)
  and attempt limiting (default 5 attempts).
- **FR-003a**: System MUST support TOTP enrollment via QR code
  provisioning (compatible with Google Authenticator, Authy, and
  other RFC 6238-compliant apps) and TOTP code verification as an
  authentication factor.
- **FR-004**: System MUST issue short-lived access credentials
  (default 15 minutes) and long-lived refresh credentials (default
  7 days) with automatic rotation.
- **FR-005**: System MUST detect refresh credential reuse (replay
  attack) and revoke all credentials in the affected session family.
- **FR-006**: System MUST support social login via OAuth 2.0 with
  PKCE for at least Google, Apple, and GitHub providers.
- **FR-007**: System MUST act as an OpenID Connect provider with
  standard discovery, authorization, token, and user info endpoints.
- **FR-008**: System MUST support SAML 2.0 Service Provider
  functionality for enterprise single sign-on, including assertion
  signature verification and replay detection.
- **FR-009**: System MUST support SCIM 2.0 endpoints for user and
  group provisioning from enterprise identity providers.
- **FR-010**: System MUST enforce rate limiting on all
  authentication endpoints to prevent abuse (configurable per
  tenant and action type).
- **FR-011**: System MUST support multi-tenancy with isolated user
  records per tenant, resolved via request headers or subdomain.
- **FR-012**: System MUST provide an admin dashboard showing
  authentication metrics (method adoption, failed attempts, daily
  active users) and user management capabilities (search, suspend,
  delete).
- **FR-013**: System MUST provide client SDKs for JavaScript/
  TypeScript and Python, auto-generated from the API specification
  to ensure consistency.
- **FR-014**: System MUST encrypt all secrets (credential keys,
  provider secrets, certificates) at rest.
- **FR-015**: System MUST log all authentication events (success,
  failure, suspicious activity) with IP address, device information,
  and timestamp for audit purposes. Auth events MUST be retained
  for 90 days by default (configurable per tenant). Expired events,
  consumed magic links, and consumed OTP codes MUST be automatically
  purged after the retention period.
- **FR-016**: System MUST support self-hosted deployment via
  container images with no external service dependencies required.
- **FR-017**: System MUST expose a public key endpoint for
  downstream token verification.
- **FR-018**: System MUST support discoverable credential
  (resident key) flows allowing users to authenticate without
  entering an email address.
- **FR-019**: System MUST allow users to manage their passkeys
  (list, rename, revoke) while preventing removal of the last
  credential to avoid account lockout.
- **FR-020**: System MUST support email verification flows for
  new user accounts.
- **FR-021**: System MUST generate a set of one-time backup recovery
  codes during account setup. Each code is single-use and allows
  authentication when all other methods are unavailable.
- **FR-022**: System MUST allow administrators to initiate account
  recovery for a user by verifying their identity out-of-band and
  issuing a recovery link to a new email address.
- **FR-023**: System MUST support admin bootstrapping via a
  pre-shared API key or CLI command during initial deployment. The
  first admin user is created through this mechanism, not through
  self-registration. Subsequent admin role assignments MUST require
  an existing admin.
- **FR-024**: System MUST enforce role-based access control with at
  least two roles: "user" (default) and "admin". Only admin users
  can access admin endpoints, manage other users, and assign admin
  roles.
- **FR-025**: System MUST allow administrators to export all
  identity data for a tenant in JSON format (users, credentials
  metadata, sessions, auth events, provider configurations).
- **FR-026**: System MUST allow individual users to export their
  own identity data in JSON format (profile, credential metadata,
  session history, linked social identities) via a self-service
  endpoint or SDK method.

### Key Entities

- **Tenant**: An isolated namespace for a customer organisation.
  Each tenant has its own users, authentication configuration,
  and analytics. Identified by a unique slug or domain.
- **User**: An individual identity within a tenant. Has an email,
  verification status, optional phone number, role (user or admin),
  and one or more authentication credentials. Unique by email
  within a tenant. The first admin is bootstrapped via API key or
  CLI; subsequent admins are assigned by existing admins.
- **Credential (Passkey)**: A WebAuthn public-key credential bound
  to a user. Contains the credential ID, public key, sign count,
  transport hints, and backup eligibility status.
- **Session**: A record of an active authentication. Linked to a
  user, device, and authentication method. Has an expiration and
  can be revoked.
- **Device**: A recognised device identified by fingerprint.
  Tracks device type, OS, browser, trust level, and last-seen
  timestamp.
- **Auth Event**: An immutable audit record of an authentication
  action. Captures event type, method, IP, device, risk score, and
  timestamp. Retained for 90 days by default (configurable per
  tenant); automatically purged after expiry.
- **Magic Link**: A single-use, time-limited token delivered via
  email for passwordless authentication or email verification.
- **OTP Code**: A single-use, time-limited numeric code delivered
  via email or SMS for authentication or verification.
- **OAuth Provider**: A configured social login provider (Google,
  Apple, GitHub) with encrypted client credentials, scoped per
  tenant.
- **OAuth Identity**: A link between a user and their social
  provider account, storing the provider-specific user ID.
- **OIDC Client**: A registered downstream application that
  authenticates users via the SDK's OIDC provider functionality.
- **SAML Identity Provider**: A configured enterprise IdP with
  metadata, SSO URL, certificate, and attribute mapping.
- **SCIM Directory**: A configured enterprise directory sync
  connection with bearer token authentication.
- **TOTP Enrollment**: A user's enrolled authenticator app factor,
  storing the encrypted shared secret, algorithm, digit count, and
  period. Linked to a user; at most one active enrollment per user.
- **Backup Recovery Code**: A set of one-time codes generated at
  account setup, stored as hashed values. Each code can be used
  once for authentication when all other methods are unavailable.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A developer can achieve a working passkey login flow
  in their application within 30 minutes using the quickstart
  documentation and client SDK.
- **SC-002**: End users complete passkey registration and first
  login in under 60 seconds on a supported device.
- **SC-003**: Magic link emails are delivered to the user within
  30 seconds of request under normal conditions.
- **SC-004**: The system supports at least 1,000 concurrent
  authentication sessions without degradation in user experience.
- **SC-005**: 99.9% of authentication attempts (passkey, magic
  link, OTP) complete successfully when valid credentials are
  provided and the system is healthy.
- **SC-006**: Enterprise SSO login via SAML completes in under 5
  seconds (excluding time spent on the external IdP login page).
- **SC-007**: The admin dashboard loads and displays summary metrics
  within 3 seconds for tenants with up to 100,000 users.
- **SC-008**: Stolen refresh credential reuse is detected and all
  associated sessions are terminated within 1 second of the replay
  attempt.
- **SC-009**: Self-hosted deployment from container image to
  first successful health check completes in under 5 minutes
  following the quickstart guide.
- **SC-010**: Client SDKs are available for installation via
  standard package managers (npm, pip) with typed interfaces and
  inline documentation.
- **SC-011**: Rate limiting blocks abusive authentication attempts
  (more than 5 failed attempts per 10-minute window per identifier)
  while allowing legitimate users to retry after the window resets.
- **SC-012**: All authentication events are captured in the audit
  log with sufficient detail for post-incident forensic analysis.

## Assumptions

- Users have a modern web browser (Chrome 67+, Safari 14+,
  Firefox 60+, Edge 79+) for WebAuthn/passkey features. Older
  browsers gracefully fall back to magic link or OTP.
- Email delivery infrastructure (SMTP or a supported provider)
  is available and configured by the deploying organisation.
- SMS delivery requires the deploying organisation to configure
  a supported SMS provider; SMS is not included in the core
  self-hosted deployment.
- The SDK targets B2B SaaS companies, platform teams at
  mid-market enterprises, and regulated-industry organisations
  as primary adopters.
- Multi-tenancy is included from the start; single-tenant
  deployments are a special case of multi-tenancy with one tenant.
- Mobile native SDKs (iOS, Android, React Native, Flutter) are
  out of scope for the initial release. The JavaScript/TypeScript
  SDK covers web and hybrid mobile applications.
- The admin dashboard is scoped to a single tenant at a time.
  Cross-tenant super-admin functionality is out of scope for the
  initial release.
- A/B testing for authentication methods, adaptive MFA with ML-based
  risk scoring, and no-code flow builders are out of scope for the
  initial release and planned for future versions.
- Password-based login is not included in the core SDK. An optional,
  separately packaged legacy migration module may be provided for
  organisations transitioning from password-based systems.
- The API specification is defined upfront and client SDKs are
  auto-generated from it to ensure consistency.
