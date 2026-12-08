# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Initial template structure with multi-stack auth support
- Community health files (CODE_OF_CONDUCT, CONTRIBUTING, SECURITY, SUPPORT)
- Generic CI workflow with validation
- Comprehensive README with auth feature overview

### Changed
- Enhanced documentation structure

### Security
- Added SECURITY.md with vulnerability reporting process
- Defined cryptographic standards

## [1.0.0] - 2024-01-15

### Added
- Go authentication template (Chi, JWT-Go, bcrypt, TOTP, WebAuthn)
- Java authentication template (Spring Security 6, Nimbus JOSE, TOTP, WebAuthn)
- Python authentication template (FastAPI, python-jose, passlib, authlib, WebAuthn)
- Node.js authentication template (Fastify, @fastify/jwt, bcryptjs, @simplewebauthn, OIDC)
- Rust authentication template (Axum, jsonwebtoken, argon2, oauth2, WebAuthn) - Beta
- Kubernetes manifests with Kustomize overlays
- Helm charts for all stacks
- Docker multi-stage builds
- GitHub Actions CI/CD pipelines with security scanning
- Dependabot configuration for all stacks
- OpenTelemetry instrumentation
- Prometheus metrics and Grafana dashboards
- OpenAPI 3.0 specifications
- Architecture Decision Records (ADRs)
- Operational runbooks (incident response)
- Developer guide
- Security guide
- Dev container configurations
- Makefile with cross-stack commands
- Template validation and testing
- Comprehensive audit logging

### Security
- Argon2id password hashing (m=65536, t=3, p=4)
- BCrypt fallback (cost=12)
- JWT RS256/ES256 asymmetric signing
- Refresh token rotation with reuse detection
- Rate limiting on all auth endpoints
- Account lockout protection
- TOTP MFA (RFC 6238)
- WebAuthn/FIDO2 support
- OAuth2/OIDC with PKCE
- Comprehensive audit logging
- Non-root containers
- Read-only root filesystem
- Dropped capabilities
- Security scanning in CI (Trivy, Grype, Syft, gosec, bandit, cargo-audit)
- SBOM generation
- OPA policy examples
- Secret detection (GitGuardian, TruffleHog)

---

## Release Notes Template

### [Version] - YYYY-MM-DD

#### Added
- New features

#### Changed
- Changes in existing functionality

#### Deprecated
- Soon-to-be removed features

#### Removed
- Removed features

#### Fixed
- Bug fixes

#### Security
- Vulnerability fixes
- Cryptographic updates
- Dependency updates with security fixes

#### Stack Updates
- Go: changes
- Java: changes
- Python: changes
- Node.js: changes
- Rust: changes