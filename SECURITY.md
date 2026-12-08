# Security Policy

## Supported Versions

We actively support the following template versions with security updates:

| Version | Supported          |
| ------- | ------------------ |
| 1.x.x   | :white_check_mark: |
| < 1.0   | :x:                |

## Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub issues.**

Instead, please report them via email to: **security@rasimaghayev.com**

### What to Include

Please include the following information in your report:

- Type of issue (e.g., authentication bypass, authorization flaw, injection, weak cryptography)
- Affected stack(s): Go, Java, Python, Node.js, Rust, or core template
- Full paths of source file(s) related to the manifestation of the issue
- The location of the affected source code (tag/branch/commit or direct URL)
- Any special configuration required to reproduce the issue
- Step-by-step instructions to reproduce the issue
- Proof-of-concept or exploit code (if possible)
- Impact of the issue, including how an attacker might exploit it
- Suggested fix or mitigation (if any)

### Response Timeline

- **Initial response**: Within 24 hours (auth services are high-value targets)
- **Status update**: Within 3 business days
- **Fix timeline**: Depends on severity, typically within 14 days for critical auth issues

### Disclosure Policy

- We follow responsible disclosure practices
- We will coordinate with you on public disclosure timing
- Credit will be given for responsible disclosure (unless you prefer anonymity)
- Fixed versions will be released with security advisories
- CVE requested for significant vulnerabilities

## Template Security Considerations

### Generated Projects

Projects generated from this template inherit security characteristics from:

- Cryptographic implementations (use battle-tested libraries only)
- Authentication flows (OAuth2/OIDC, JWT, sessions)
- Password handling (Argon2id, BCrypt)
- Rate limiting and brute force protection
- Audit logging for security events

### Template Security Features

- Secure-by-default configurations
- Argon2id password hashing (memory-hard)
- JWT with asymmetric keys (RS256/ES256)
- Refresh token rotation with reuse detection
- Rate limiting on all auth endpoints
- Account lockout protection
- Multi-factor authentication (TOTP, WebAuthn)
- OAuth2/OIDC with PKCE
- Comprehensive audit logging
- Security headers (CSP, HSTS, etc.)
- Non-root containers
- Read-only root filesystem
- Dropped capabilities
- Security scanning in CI (Trivy, Grype, Syft, gosec, bandit, cargo-audit)
- Dependency scanning (Dependabot, OWASP Dependency Check, npm audit, cargo-audit)
- SBOM generation (Syft)
- Policy-as-code (OPA/Rego examples)
- Secret detection (GitGuardian, TruffleHog)

### Known Security Considerations

- Template variables must be sanitized before use
- Generated secrets must be rotated immediately after project creation
- Default configurations are development-oriented; review for production
- Third-party OAuth2 providers have their own security considerations
- Regular template updates required to pick up security fixes
- WebAuthn requires HTTPS in production (localhost exception for dev)

## Security Best Practices for Template Users

### For Template Consumers

1. **Audit generated code** before deploying to production
2. **Update dependencies** immediately after project generation
3. **Review and customize** all security configurations
4. **Enable security scanning** in your CI/CD pipeline
5. **Monitor Dependabot alerts** for your generated project
6. **Use external secret management** (Vault, AWS Secrets Manager, etc.)
7. **Implement network policies** in Kubernetes
8. **Run regular penetration tests** focused on authentication
9. **Monitor audit logs** for anomalous activity
10. **Implement SIEM integration** for audit log aggregation

### For Template Maintainers

1. **Pin dependency versions** with known-good hashes
2. **Scan base images** weekly for vulnerabilities
3. **Test security features** in CI for each stack
4. **Update templates** within 7 days of critical CVEs
5. **Document security assumptions** clearly
6. **Provide migration guides** for security updates
7. **Run OWASP Authentication Cheat Sheet** compliance checks
8. **Participate in security research** programs

## Third-Party Dependencies

We regularly scan template dependencies for vulnerabilities using:

- GitHub Dependabot (all stacks)
- OWASP Dependency Check (Java, Python)
- Trivy/Grype (container images)
- Syft (SBOM generation)
- gosec (Go)
- bandit (Python)
- cargo-audit/cargo-deny (Rust)
- npm audit/Snyk (Node.js)
- Renovate/Dependabot (automated updates)

## Compliance

This template aims to help generated projects align with:

- OWASP Authentication Cheat Sheet
- OWASP Application Security Verification Standard (ASVS) Level 2/3
- NIST Cybersecurity Framework
- NIST SP 800-63B (Digital Identity Guidelines)
- CIS Kubernetes Benchmarks
- SOC 2 Type II controls (for managed deployments)
- GDPR data protection principles
- PSD2/SCA (for payment-related auth)

## Cryptographic Standards

| Purpose | Algorithm | Parameters |
|---------|-----------|------------|
| Password Hashing | Argon2id | m=65536, t=3, p=4 |
| Password Hashing (fallback) | BCrypt | cost=12 |
| JWT Signing | RS256 / ES256 | 2048-bit RSA / P-256 |
| JWT Encryption | A256GCM / dir | AES-256-GCM |
| Key Derivation | HKDF-SHA256 | - |
| Symmetric Encryption | XChaCha20-Poly1305 / AES-256-GCM | - |
| Key Exchange | X25519 | - |
| Digital Signatures | Ed25519 | - |
| TOTP | HMAC-SHA1 | RFC 6238 |
| WebAuthn | ES256 / RS256 | COSE algorithms |

## Contact

For security-related questions or concerns:
- Email: security@rasimaghayev.com
- PGP Key: Available on request
- Security Advisories: GitHub Security Advisories tab
- Bug Bounty: See GitHub Security Policy for scope