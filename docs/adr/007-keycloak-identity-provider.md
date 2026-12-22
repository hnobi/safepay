# ADR-007: Keycloak as the only identity provider

- **Status:** Accepted
- **Date:** 2026-12-20

## Context

Merchant staff and platform administrators need to authenticate before
accessing SafePay. Internal services also need to authenticate when
communicating with one another. Customers paying merchants do not
authenticate with SafePay; they pay as guests through the merchant's
checkout.

Implementing authentication from scratch would require managing password
storage, token issuance, refresh tokens, password recovery and signing key
rotation. These responsibilities introduce additional security risks and
maintenance overhead outside the core scope of the project.

## Options considered

1. **Spring Security with custom authentication** — Requires no additional
   infrastructure, but leaves us responsible for password management,
   JWT issuance, token refresh and account recovery.
2. **Spring Authorization Server** — Integrates well with the Spring
   ecosystem, but requires us to configure user storage and implement
   account management and login flows.
3. **Keycloak (OpenID Connect)** — Provides authentication, user management
   and token lifecycle management out of the box, but introduces an
   additional service to deploy and maintain.

## Decision

Use Keycloak as the sole identity provider for SafePay.

Authentication follows two flows:

- **Authorization Code with PKCE** for merchant staff and platform
  administrators.
- **Client Credentials** for service-to-service communication.

Keycloak manages user credentials, token issuance, token refresh and
signing key rotation. SafePay does not store user passwords.

Each protected service is configured as a Spring Security OAuth2 Resource
Server and independently validates incoming access tokens, including
their signature, issuer, audience and expiry.

Application-level authorisation remains within SafePay. Each service
enforces the permissions and merchant membership checks required for
the requested operation.

## Consequences

### Benefits

- Centralises authentication and credential management.
- Reduces the amount of security-sensitive code maintained by SafePay.
- Provides a consistent authentication mechanism across services.
- Using standard OAuth 2.0 and OpenID Connect protocols makes it easier
  to migrate to another identity provider, such as Amazon Cognito.

### Trade-offs

- Keycloak introduces an additional service to deploy, monitor and maintain.
- Realm configuration, client registration and role mappings require
  ongoing management.
- New logins and token refreshes depend on Keycloak's availability.
  Existing access tokens continue to validate during short outages
  because services cache the signing keys.

### Follow-up

- Commit a sanitised Keycloak realm export to the repository for local
  development with Docker Compose.
- Configure separate clients for user-facing applications and internal
  services.
- Define token lifetimes, audience validation and service account
  permissions.
- Add integration tests for authentication, role-based access control
  and cross-merchant access restrictions.