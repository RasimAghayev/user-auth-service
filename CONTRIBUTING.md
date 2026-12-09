# Contributing to User Auth Service Template

Thank you for your interest in contributing! This template aims to be the best starting point for authentication services.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [Development Workflow](#development-workflow)
- [Adding a New Stack](#adding-a-new-stack)
- [Coding Standards](#coding-standards)
- [Testing](#testing)
- [Security Requirements](#security-requirements)
- [Documentation](#documentation)
- [Pull Request Process](#pull-request-process)
- [Issue Reporting](#issue-reporting)
- [Security Issues](#security-issues)

## Code of Conduct

This project adheres to the [Contributor Covenant Code of Conduct](CODE_OF_CONDUCT.md). By participating, you are expected to uphold this code. Please report unacceptable behavior to security@rasimaghayev.com.

## Getting Started

### Prerequisites

- Git
- Make
- Docker & Docker Compose
- At least one stack toolchain (Go, Java, Python, Node.js, Rust)
- kubectl, helm (for Kubernetes work)
- PostgreSQL client

### Setting Up Development Environment

1. Fork the repository
2. Clone your fork:
   ```bash
   git clone https://github.com/YOUR_USERNAME/user-auth-service.git
   cd user-auth-service
   ```
3. Add upstream remote:
   ```bash
   git remote add upstream https://github.com/RasimAghayev/user-auth-service.git
   ```
4. Verify setup:
   ```bash
   make help
   ```

## Development Workflow

### Branch Naming Convention

- Stack addition: `stack/<language>-auth`
- Feature: `feature/description`
- Bug fix: `fix/description`
- Documentation: `docs/description`
- Template improvement: `template/description`
- Security: `security/description`
- CI/CD: `ci/description`

### Commit Message Format

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `ci`, `template`, `security`

Scopes: `go`, `java`, `python`, `node`, `rust`, `k8s`, `docker`, `ci`, `docs`, `core`, `auth`, `mfa`, `oauth`

Examples:
```
feat(go): add WebAuthn/FIDO2 support
fix(java): resolve Spring Security 6.2 session fixation
template(python): add passlib Argon2id configuration
security(core): update password breach check API
docs(oauth): document PKCE implementation
```

### Making Changes

1. Create a new branch from `main`:
   ```bash
   git checkout main
   git pull upstream main
   git checkout -b feat/your-feature-name
   ```

2. Make your changes following coding standards

3. Test your changes:
   ```bash
   # Test specific stack
   make test-go
   
   # Or test all
   make test-all
   ```

4. Run linting:
   ```bash
   make lint-all
   ```

5. Run security scan:
   ```bash
   make security-scan
   ```

6. Commit your changes:
   ```bash
   git add .
   git commit -m "feat(scope): your descriptive message"
   ```

7. Push to your fork:
   ```bash
   git push origin feat/your-feature-name
   ```

8. Create a Pull Request

## Adding a New Stack

To add a new language/framework stack for authentication:

1. **Create stack directory**:
   ```
   templates/<language>-auth/
   ```

2. **Required structure**:
   ```
   templates/<language>-auth/
   ├── README.md                 # Stack-specific docs
   ├── Dockerfile                # Multi-stage build
   ├── docker-compose.yml        # Local development (PostgreSQL, Redis)
   ├── Makefile                  # Stack-specific commands
   ├── .github/workflows/        # CI/CD for this stack
   ├── src/                      # Source code
   ├── tests/                    # Test files
   ├── migrations/               # Database migrations
   ├── config/                   # Configuration examples
   ├── kubernetes/               # K8s manifests
   ├── helm/                     # Helm chart
   ├── docs/                     # Stack-specific docs
   └── .devcontainer/            # Dev container (optional)
   ```

3. **Required authentication features**:
   - [ ] User registration with email verification
   - [ ] Login with JWT access/refresh tokens
   - [ ] Password reset flow
   - [ ] Password hashing (Argon2id preferred, BCrypt fallback)
   - [ ] Rate limiting on auth endpoints
   - [ ] Account lockout protection
   - [ ] TOTP MFA (RFC 6238)
   - [ ] WebAuthn/FIDO2 (recommended)
   - [ ] OAuth2/OIDC provider integration
   - [ ] RBAC with roles and permissions
   - [ ] Audit logging for security events
   - [ ] OpenAPI/Swagger documentation
   - [ ] Unit, integration, contract tests
   - [ ] Docker multi-stage build
   - [ ] Kubernetes manifests with Kustomize
   - [ ] Helm chart
   - [ ] CI/CD workflow with security scanning
   - [ ] Dependabot configuration
   - [ ] README with quick start

4. **Security requirements** (MANDATORY):
   - [ ] No hardcoded secrets
   - [ ] Secure defaults for all configurations
   - [ ] Input validation on all endpoints
   - [ ] SQL injection prevention (parameterized queries)
   - [ ] XSS prevention (output encoding)
   - [ ] CSRF protection for stateful flows
   - [ ] Security headers (CSP, HSTS, etc.)
   - [ ] CORS configuration
   - [ ] Dependency scanning in CI

5. **Update root Makefile** to include new stack targets

6. **Update documentation** in `docs/` and root README

7. **Add CI workflow** for the new stack

8. **Test thoroughly** before submitting PR

## Coding Standards

### General Principles

- Follow each language's official style guide
- Use consistent project structure across stacks
- Prefer composition over inheritance
- Design for testability
- Document public APIs
- Handle errors explicitly
- **Security-first mindset**: validate all inputs, use parameterized queries, never log secrets

### Language-Specific

| Language | Style Guide | Linter | Formatter | Security Tools |
|----------|-------------|--------|-----------|----------------|
| Go | Effective Go | golangci-lint | gofmt | gosec, govulncheck |
| Java | Google Java Style | Checkstyle, SpotBugs | google-java-format | OWASP Dependency Check |
| Python | PEP 8 | ruff, mypy, bandit | black, isort | safety, pip-audit |
| Node.js | StandardJS | ESLint | Prettier | npm audit, Snyk |
| Rust | Rust API Guidelines | Clippy | rustfmt | cargo-audit, cargo-deny |

### Template Standards

- Use `{{PLACEHOLDER}}` syntax for template variables
- Provide secure defaults (not development defaults)
- Include `.env.example` with all required variables
- Document all configuration options with security implications
- Version template with semantic versioning

## Testing

### Test Categories

1. **Unit Tests** - Fast, isolated, no external dependencies
2. **Integration Tests** - Test interactions with databases, Redis, external providers
3. **Contract Tests** - Consumer-driven contracts (Pact)
4. **Security Tests** - Authentication bypass, injection, rate limit bypass
5. **E2E Tests** - Full authentication flows
6. **Load Tests** - Performance benchmarks (k6)

### Running Tests

```bash
# All stacks
make test-all

# Specific stack
make test-go
make test-java
make test-python
make test-node
make test-rust

# Specific test type
make test-unit
make test-integration
make test-contract
make test-security
make test-e2e
make test-load
```

### Coverage Targets

- Unit: ≥ 85% (auth code paths)
- Integration: ≥ 70%
- Security: 100% of OWASP Auth Top 10 scenarios
- Overall: ≥ 80%

### Security Test Requirements

Each stack must test:
- [ ] SQL injection attempts
- [ ] NoSQL injection attempts
- [ ] XSS payloads in inputs
- [ ] Authentication bypass attempts
- [ ] Authorization bypass attempts
- [ ] Rate limit bypass
- [ ] Token replay attacks
- [ ] Password brute force
- [ ] Session fixation
- [ ] CSRF attacks
- [ ] Timing attacks on password comparison
- [ ] Information disclosure in errors

## Security Requirements

### Mandatory for All Stacks

1. **Password Handling**
   - Argon2id with memory ≥ 64MB, iterations ≥ 3, parallelism ≥ 4
   - BCrypt fallback with cost ≥ 12
   - Constant-time comparison
   - Never log passwords or hashes

2. **Token Management**
   - JWT with RS256/ES256 (asymmetric) or HS256 with 256-bit secret
   - Short-lived access tokens (≤ 30 min)
   - Refresh token rotation with reuse detection
   - Token revocation on logout/password change
   - JWKS endpoint for public keys

3. **Rate Limiting**
   - Login: ≤ 5 attempts per 15 min per IP
   - Registration: ≤ 3 attempts per 15 min per IP
   - Password reset: ≤ 2 attempts per hour per email
   - MFA: ≤ 10 attempts per 15 min per user

4. **Account Protection**
   - Account lockout after 5 failed attempts (15 min)
   - Password breach checking (HaveIBeenPwned API)
   - Password history (prevent last 5)
   - Secure password reset tokens (256-bit, 1-hour expiry)

5. **Transport Security**
   - HTTPS only in production
   - Secure cookies (HttpOnly, Secure, SameSite=Strict)
   - HSTS header
   - CSP header

### Recommended

- [ ] WebAuthn/FIDO2 support
- [ ] Device fingerprinting
- [ ] Risk-based authentication
- [ ] Adaptive MFA
- [ ] Anomaly detection
- [ ] SIEM integration

## Documentation

### Required Documentation

Each stack must include:

- `README.md` - Quick start, configuration, API reference
- `docs/architecture/` - ADRs for key security decisions
- `docs/api/openapi.yaml` - OpenAPI 3.0 spec
- `docs/runbooks/` - Operational procedures (incident response)
- `docs/security-guide.md` - Security configuration guide
- `CHANGELOG.md` - Stack-specific changelog

### Documentation Standards

- Use Markdown with consistent formatting
- Include code examples for all features
- Document all environment variables with security notes
- Provide troubleshooting guides
- Keep docs in sync with code
- Include threat model for each stack

## Pull Request Process

### Before Submitting

- [ ] All tests pass (`make test-all`)
- [ ] Security tests pass (`make test-security`)
- [ ] Linting passes (`make lint-all`)
- [ ] Security scan passes (`make security-scan`)
- [ ] No secrets in code (`make secret-scan`)
- [ ] Documentation updated
- [ ] CHANGELOG.md updated (Unreleased section)
- [ ] Conventional commit messages
- [ ] Template variables work correctly

### PR Requirements

1. **Title**: Follow conventional commits format
2. **Description**: Clear description of changes and motivation
3. **Stack Affected**: List affected stacks
4. **Security Impact**: Assess security implications
5. **Breaking Changes**: Clearly marked with migration guide
6. **Screenshots**: For UI/CLI changes

### Review Process

1. Automated checks must pass (CI)
2. Security review required for auth changes
3. At least 1 approval from maintainers
4. All conversations resolved
5. Branch up to date with `main`
6. Template validation passes

### Template Validation

PRs modifying templates must pass:
```bash
# Validate template renders correctly
make template-validate

# Test generated project builds
make template-test-build

# Security scan generated project
make template-security-scan
```

## Issue Reporting

### Bug Reports

Use the [Bug Report Template](.github/ISSUE_TEMPLATE/bug.md).

### Feature Requests

Use the [Feature Request Template](.github/ISSUE_TEMPLATE/feature.md).

### Stack Requests

For new stack requests, use the feature template and include:
- Language and framework justification
- Security feature parity plan
- Maintenance commitment
- Example use cases

### Documentation Issues

Use the [Documentation Template](.github/ISSUE_TEMPLATE/docs.md).

## Security Issues

**Do not create public issues for security vulnerabilities.**

Report security issues privately to: **security@rasimaghayev.com**

Include:
- Description of the vulnerability
- Affected stack(s)
- Steps to reproduce
- Potential impact
- Suggested fix (if any)

See [SECURITY.md](SECURITY.md) for our full security policy.

## Recognition

Contributors recognized in:
- CONTRIBUTORS.md (auto-generated)
- Release notes
- Template README credits
- Security hall of fame (for security contributions)

## Questions?

- Open a [Discussion](https://github.com/RasimAghayev/user-auth-service/discussions)
- Check existing [Issues](https://github.com/RasimAghayev/user-auth-service/issues)
- Email: dev@rasimaghayev.com