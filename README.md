# User Auth Service Template

A production-ready authentication service template for rapid project initialization. This template provides a solid foundation for building secure, scalable user authentication and authorization services with industry best practices.

## Features

- **Multi-language Support**: Templates for Go, Java, Python, Node.js, and Rust
- **Authentication Methods**: JWT, OAuth2/OIDC, API Keys, Session/Cookie, Magic Links
- **Authorization**: RBAC, ABAC, Permissions, Scopes
- **Security**: BCrypt/Argon2 password hashing, Rate limiting, Brute force protection
- **Standards**: OpenID Connect, OAuth 2.0, FIDO2/WebAuthn, SAML 2.0
- **Cloud-Native Ready**: Docker, Kubernetes, and Helm configurations
- **Observability Built-in**: Logging, metrics, tracing, audit logs
- **CI/CD Pipeline**: GitHub Actions with test, build, security scan, and deploy stages
- **Developer Experience**: Makefile, dev containers, and local tooling

## Quick Start

### Using as a Template

1. Click **"Use this template"** on GitHub
2. Choose your target stack:
   - `go-auth` - Go with Chi/JWT-Go
   - `java-auth` - Java 21 with Spring Security 6
   - `python-auth` - Python 3.11 with FastAPI/ python-jose
   - `node-auth` - Node.js 20 with Fastify/ @fastify/jwt
   - `rust-auth` - Rust with Axum/ jsonwebtoken
3. Clone your new repository
4. Follow stack-specific README

### Local Development

```bash
# Clone the template
git clone https://github.com/RasimAghayev/user-auth-service.git my-auth-service
cd my-auth-service

# Choose your stack (example: Go)
cp -r templates/go-auth/* .

# Install dependencies
make deps

# Run locally with Docker Compose
docker-compose up -d

# Run tests
make test
```

## Project Structure

```
user-auth-service/
├── .github/
│   ├── workflows/          # CI/CD pipelines
│   ├── ISSUE_TEMPLATE/     # Issue templates
│   ├── PULL_REQUEST_TEMPLATE.md
│   └── dependabot.yml      # Dependency updates
├── templates/
│   ├── go-auth/            # Go template
│   ├── java-auth/          # Java/Spring Security template
│   ├── python-auth/        # Python/FastAPI template
│   ├── node-auth/          # Node.js/Fastify template
│   └── rust-auth/          # Rust/Axum template
├── kubernetes/             # K8s manifests (base + overlays)
├── docker/                 # Dockerfiles and compose
├── docs/
│   ├── architecture/       # ADRs and diagrams
│   ├── api/                # OpenAPI specs
│   └── runbooks/           # Operational procedures
├── Makefile                # Common development tasks
├── .devcontainer/          # VS Code dev container
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── LICENSE
├── SECURITY.md
├── SUPPORT.md
├── CHANGELOG.md
├── ACCESSIBILITY.md
└── CODEOWNERS
```

## Available Stacks

| Stack | Language | Framework | Auth Library | Status |
|-------|----------|-----------|--------------|--------|
| Go | Go 1.22+ | Chi | golang-jwt, bcrypt | ✅ Stable |
| Java | Java 21 | Spring Boot 3 | Spring Security 6, Nimbus JOSE | ✅ Stable |
| Python | Python 3.11+ | FastAPI | python-jose, passlib, authlib | ✅ Stable |
| Node.js | Node.js 20+ | Fastify | @fastify/jwt, bcryptjs, openid-client | ✅ Stable |
| Rust | Rust 1.75+ | Axum | jsonwebtoken, argon2, oauth2 | 🚧 Beta |

Each stack includes:
- User registration, login, logout
- JWT access/refresh token management
- Password reset flow
- Email verification
- Multi-factor authentication (TOTP, WebAuthn)
- OAuth2/OIDC provider integration (Google, GitHub, Microsoft)
- Role-based access control (RBAC)
- Permission/scopes system
- Session management
- Audit logging
- Rate limiting
- Account lockout protection
- Device fingerprinting
- Password strength validation
- OpenAPI/Swagger documentation
- Comprehensive test suite

## Authentication Features

### Core Authentication
- **User Registration**: Email/password, username/password, social login
- **Login**: Username/email + password, remember me
- **JWT Tokens**: Access tokens (15-30min), Refresh tokens (7-30 days)
- **Token Rotation**: Refresh token rotation with reuse detection
- **Logout**: Single device, all devices, token revocation

### Password Security
- **Hashing**: Argon2id (preferred) or BCrypt (cost 12+)
- **Strength**: zxcvbn-based validation, breach checking (HaveIBeenPwned)
- **Reset**: Secure token-based flow, single-use, time-limited
- **History**: Prevent password reuse (last 5-10)

### Multi-Factor Authentication
- **TOTP**: RFC 6238 compatible (Google Authenticator, Authy)
- **WebAuthn/FIDO2**: Passwordless, hardware keys (YubiKey, TouchID)
- **Backup Codes**: Single-use recovery codes
- **SMS/Email OTP**: Optional fallback (less secure)

### OAuth2/OIDC
- **Provider**: Act as OAuth2/OIDC identity provider
- **Client**: Integrate with external providers (Google, GitHub, Microsoft, GitLab)
- **Scopes**: openid, profile, email, offline_access, custom
- **PKCE**: Mandatory for public clients
- **Discovery**: /.well-known/openid-configuration

### Session Management
- **Stateless**: JWT-based (default)
- **Stateful**: Redis-backed sessions (optional)
- **Concurrent**: Limit concurrent sessions per user
- **Inactivity**: Configurable timeout
- **Device Tracking**: Fingerprinting, trusted devices

## Authorization Features

### Role-Based Access Control (RBAC)
- **Roles**: Predefined (admin, user, moderator) + custom
- **Hierarchies**: Role inheritance
- **Assignment**: Direct, group-based, conditional

### Attribute-Based Access Control (ABAC)
- **Policies**: Cedar/OPA/Rego policy language
- **Attributes**: User, resource, environment, action
- **Evaluation**: Real-time policy decisions

### Permissions & Scopes
- **Fine-grained**: Resource-level permissions
- **API Scopes**: OAuth2 scope-based access
- **Delegation**: Impersonation, temporary elevation

## Development Workflow

### Prerequisites

- Docker & Docker Compose
- Make
- Stack-specific tools (Go, Java, Python, Node.js, Rust)
- kubectl (for Kubernetes deployment)
- helm (for Helm charts)
- PostgreSQL client (for migrations)

### Common Commands

```bash
# Show all available commands
make help

# Install dependencies for all stacks
make deps-all

# Run tests for all stacks
make test-all

# Build Docker images for all stacks
make docker-build-all

# Lint all stacks
make lint-all

# Security scan
make security-scan

# Run database migrations
make migrate

# Generate documentation
make docs
```

## CI/CD Pipeline

The template includes a comprehensive GitHub Actions workflow:

1. **Validate** - Lint, format, security scan, secret detection
2. **Test** - Unit, integration, contract, security tests
3. **Build** - Multi-arch Docker images with SBOM
4. **Scan** - Vulnerability scanning (Trivy, Grype, Snyk)
5. **Policy** - OPA/Gatekeeper policy checks
5. **Deploy** - Staging and production deployments
6. **Release** - Automated semantic versioning

### Branch Strategy

- `main` - Protected, production-ready
- `develop` - Integration branch
- `feature/*` - Feature branches
- `release/*` - Release preparation
- `hotfix/*` - Emergency fixes

## Configuration

### Environment Variables

Each stack uses a consistent configuration pattern:

```bash
# Application
SERVICE_NAME=user-auth-service
ENVIRONMENT=development
LOG_LEVEL=debug

# Database
DATABASE_URL=postgresql://user:pass@localhost:5432/auth_db
DATABASE_POOL_SIZE=20
DATABASE_MIGRATIONS_PATH=./migrations

# Redis (sessions, rate limiting, cache)
REDIS_URL=redis://localhost:6379/0

# JWT
JWT_PRIVATE_KEY_PATH=./keys/private.pem
JWT_PUBLIC_KEY_PATH=./keys/public.pem
JWT_ACCESS_TOKEN_TTL=900
JWT_REFRESH_TOKEN_TTL=2592000
JWT_ISSUER=https://auth.example.com
JWT_AUDIENCE=api.example.com

# Password
PASSWORD_HASH_ALGORITHM=argon2id
PASSWORD_ARGON2_MEMORY=65536
PASSWORD_ARGON2_ITERATIONS=3
PASSWORD_ARGON2_PARALLELISM=4
PASSWORD_MIN_LENGTH=12
PASSWORD_BREACH_CHECK=true

# Rate Limiting
RATE_LIMIT_LOGIN=5/15m
RATE_LIMIT_REGISTER=3/15m
RATE_LIMIT_PASSWORD_RESET=2/1h
RATE_LIMIT_MFA=10/15m

# MFA
MFA_TOTP_ISSUER=MyApp
MFA_WEBAUTHN_RP_ID=example.com
MFA_WEBAUTHN_ORIGIN=https://example.com

# OAuth2/OIDC
OIDC_PROVIDERS_GOOGLE_CLIENT_ID=xxx
OIDC_PROVIDERS_GOOGLE_CLIENT_SECRET=yyy
OIDC_PROVIDERS_GITHUB_CLIENT_ID=xxx
OIDC_PROVIDERS_GITHUB_CLIENT_SECRET=yyy

# Email (for verification, password reset)
SMTP_HOST=smtp.example.com
SMTP_PORT=587
SMTP_USER=xxx
SMTP_PASS=yyy
EMAIL_FROM=noreply@example.com

# Observability
OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317
PROMETHEUS_PORT=9090
AUDIT_LOG_ENABLED=true

# Security
CORS_ALLOWED_ORIGINS=https://app.example.com
SECURITY_HEADERS_ENABLED=true
CSRF_PROTECTION_ENABLED=true
```

### Configuration Files

- `.env.example` - Example environment variables
- `config/` - Stack-specific configuration
- `kubernetes/overlays/` - Environment-specific K8s configs

## Deployment

### Docker Compose (Local)

```bash
# Start all services (PostgreSQL, Redis, Auth Service)
docker-compose up -d

# View logs
docker-compose logs -f auth-service

# Stop services
docker-compose down
```

### Kubernetes

```bash
# Deploy to development
kubectl apply -k kubernetes/overlays/dev

# Deploy to production
kubectl apply -k kubernetes/overlays/prod

# Check status
kubectl get pods -n auth-system
```

### Helm

```bash
# Install chart
helm install user-auth-service ./kubernetes/helm/user-auth-service \
  --namespace auth-system \
  --create-namespace \
  --values ./kubernetes/helm/user-auth-service/values-dev.yaml

# Upgrade
helm upgrade user-auth-service ./kubernetes/helm/user-auth-service \
  --namespace auth-system \
  --values ./kubernetes/helm/user-auth-service/values-prod.yaml
```

## Observability

### Metrics

- Prometheus metrics at `/metrics`
- Authentication metrics (login success/failure, registration, MFA)
- Token metrics (issued, refreshed, revoked, expired)
- Rate limiting metrics
- Latency histograms (RED metrics)
- Business metrics (active users, sessions)

### Logging

- Structured JSON logging
- Correlation IDs for request tracing
- Log levels: debug, info, warn, error
- Audit logging for security events
- Centralized logging (ELK/Loki)

### Tracing

- OpenTelemetry instrumentation
- Distributed tracing with Jaeger/Tempo
- W3C Trace Context propagation
- Custom spans for auth operations

### Health Checks

- Liveness probe at `/health/live`
- Readiness probe at `/health/ready`
- Startup probe at `/health/startup`
- Dependency health checks (DB, Redis, external providers)

### Audit Logging

All security-relevant events logged:
- Authentication attempts (success/failure)
- Token operations (issue, refresh, revoke)
- Password changes/resets
- MFA enrollment/disable
- Role/permission changes
- OAuth2 authorization grants
- Admin actions

## Security

- Non-root containers
- Read-only root filesystem
- Dropped capabilities
- Security scanning in CI
- Dependency scanning (Dependabot, Trivy, Grype)
- SBOM generation (Syft)
- Policy enforcement (OPA/Gatekeeper)
- Secret detection (GitGuardian, TruffleHog)
- Cryptographic best practices (Argon2id, Ed25519, X25519)

See [SECURITY.md](SECURITY.md) for vulnerability reporting.

## API Reference

### Authentication Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/auth/register` | Register new user |
| POST | `/api/v1/auth/login` | User login |
| POST | `/api/v1/auth/refresh` | Refresh access token |
| POST | `/api/v1/auth/logout` | Logout (single/all devices) |
| POST | `/api/v1/auth/forgot-password` | Request password reset |
| POST | `/api/v1/auth/reset-password` | Reset password with token |
| POST | `/api/v1/auth/verify-email` | Verify email with token |
| POST | `/api/v1/auth/resend-verification` | Resend verification email |

### MFA Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/mfa/totp/enroll` | Enroll TOTP |
| POST | `/api/v1/mfa/totp/verify` | Verify TOTP |
| POST | `/api/v1/mfa/totp/disable` | Disable TOTP |
| POST | `/api/v1/mfa/webauthn/register/start` | Start WebAuthn registration |
| POST | `/api/v1/mfa/webauthn/register/finish` | Finish WebAuthn registration |
| POST | `/api/v1/mfa/webauthn/authenticate/start` | Start WebAuthn authentication |
| POST | `/api/v1/mfa/webauthn/authenticate/finish` | Finish WebAuthn authentication |
| GET | `/api/v1/mfa/backup-codes` | Generate backup codes |

### OAuth2/OIDC Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/oauth2/authorize` | Authorization endpoint |
| POST | `/oauth2/token` | Token endpoint |
| GET | `/oauth2/userinfo` | UserInfo endpoint |
| GET | `/oauth2/jwks` | JWKS endpoint |
| GET | `/oauth2/revoke` | Token revocation |
| GET | `/oauth2/introspect` | Token introspection |
| GET | `/.well-known/openid-configuration` | Discovery |

### User Management

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/users/me` | Get current user profile |
| PATCH | `/api/v1/users/me` | Update profile |
| POST | `/api/v1/users/me/password` | Change password |
| GET | `/api/v1/users/me/sessions` | List active sessions |
| DELETE | `/api/v1/users/me/sessions/{id}` | Revoke session |
| GET | `/api/v1/users/me/devices` | List trusted devices |

### Admin Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/admin/users` | List users (paginated) |
| GET | `/api/v1/admin/users/{id}` | Get user details |
| PATCH | `/api/v1/admin/users/{id}` | Update user |
| POST | `/api/v1/admin/users/{id}/roles` | Assign roles |
| DELETE | `/api/v1/admin/users/{id}/roles/{role}` | Remove role |
| GET | `/api/v1/admin/audit-logs` | Query audit logs |

## Testing

```bash
# Unit tests
make test-unit

# Integration tests
make test-integration

# Contract tests (Pact)
make test-contract

# Security tests
make test-security

# End-to-end tests
make test-e2e

# Load tests (k6)
make test-load

# All tests
make test-all
```

## Documentation

- **API**: OpenAPI 3.0 specs in `docs/api/`
- **Architecture**: ADRs in `docs/architecture/`
- **Operations**: Runbooks in `docs/runbooks/`
- **Developer Guide**: `docs/developer-guide.md`
- **Security Guide**: `docs/security-guide.md`

Generate docs:
```bash
make docs
```

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

This project is licensed under the MIT License - see [LICENSE](LICENSE).

## Support

See [SUPPORT.md](SUPPORT.md) for support options.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for release history.