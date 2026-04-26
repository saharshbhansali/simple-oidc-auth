# OIDC/OAuth 2.0 Authorization Server

A learning project to implement an OpenID Connect (OIDC) and OAuth 2.0 authorization server from scratch in Go.

## Project Structure

- `cmd/auth-server/` - Main authorization server application
- `internal/` - Private implementation code
  - `auth/` - Authentication logic
  - `handler/` - HTTP request handlers
  - `middleware/` - HTTP middleware (logging, auth, etc.)
  - `model/` - Domain models and data structures
  - `repository/` - Data access layer (database, storage)
  - `service/` - Business logic layer
- `pkg/oidc/` - Public OIDC protocol types and utilities
- `api/` - API specifications (OpenAPI/Swagger)
- `config/` - Configuration files
- `migrations/` - Database migrations

## Getting Started

```bash
# Run the authorization server
go run cmd/auth-server/main.go
```

## Learning Goals

This project implements:
- OAuth 2.0 Authorization Code flow
- OpenID Connect (OIDC) on top of OAuth 2.0
- JWT ID tokens and access tokens
- Client authentication
- User authentication
- Token introspection and revocation
- PKCE (Proof Key for Code Exchange)

## References

- [RFC 6749 - OAuth 2.0](https://datatracker.ietf.org/doc/html/rfc6749)
- [RFC 7519 - JSON Web Token (JWT)](https://datatracker.ietf.org/doc/html/rfc7519)
- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html)
- [RFC 7636 - PKCE](https://datatracker.ietf.org/doc/html/rfc7636)
