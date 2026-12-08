## Description

Brief description of changes and motivation.

Fixes #(issue number)

## Type of Change

- [ ] Bug fix (non-breaking change which fixes an issue)
- [ ] New feature (non-breaking change which adds functionality)
- [ ] Breaking change (fix or feature that would cause existing functionality to not work as expected)
- [ ] Documentation update
- [ ] Refactoring (no functional changes)
- [ ] Performance improvement
- [ ] Security enhancement
- [ ] Test coverage improvement
- [ ] Dependency update
- [ ] New stack addition
- [ ] Template improvement

## Affected Stack(s)

- [ ] Core template
- [ ] Go (Chi/JWT-Go)
- [ ] Java (Spring Security 6)
- [ ] Python (FastAPI/python-jose)
- [ ] Node.js (Fastify/@fastify/jwt)
- [ ] Rust (Axum/jsonwebtoken)
- [ ] Kubernetes/Helm
- [ ] Docker
- [ ] CI/CD
- [ ] Documentation

## Security Impact Assessment

**Required for all auth-related changes**

- [ ] No security impact
- [ ] Improves security posture
- [ ] Changes cryptographic implementation
- [ ] Changes authentication flow
- [ ] Changes authorization logic
- [ ] Changes rate limiting
- [ ] Changes token handling
- [ ] Changes password handling
- [ ] Changes MFA implementation
- [ ] Changes OAuth2/OIDC flow

If any security impact boxes checked, **security review is required**.

## Testing

### Test Coverage

- [ ] Template validation passes (`make template-validate`)
- [ ] Generated project builds (`make template-test-build`)
- [ ] Unit tests added/updated for affected stack(s)
- [ ] Integration tests added/updated
- [ ] Security tests added/updated (`make test-security`)
- [ ] Manual testing performed

### Test Results

```bash
# Paste relevant test output here
make test-all
```

### Test Scenarios

- [ ] Template renders correctly
- [ ] Generated project compiles/builds
- [ ] Generated project tests pass
- [ ] Docker image builds
- [ ] Kubernetes manifests validate
- [ ] Helm chart lints
- [ ] CI workflow runs successfully
- [ ] Security scan passes
- [ ] Authentication flows work (login, register, refresh, logout, MFA, OAuth2)

## Checklist

### Code Quality

- [ ] Code follows project style guidelines for affected stack(s)
- [ ] No new linter warnings
- [ ] Code is self-documenting with clear naming
- [ ] Complex logic has comments
- [ ] No commented-out code
- [ ] Template variables use consistent `{{PLACEHOLDER}}` syntax

### Security

- [ ] No secrets or credentials in template
- [ ] Generated projects use secure defaults
- [ ] Security scanning considerations addressed
- [ ] Dependencies pinned with hashes where possible
- [ ] Non-root containers maintained
- [ ] Cryptographic implementations use battle-tested libraries
- [ ] Input validation on all endpoints
- [ ] SQL injection prevention (parameterized queries)
- [ ] XSS prevention (output encoding)
- [ ] CSRF protection for stateful flows
- [ ] Security headers configured

### Documentation

- [ ] Root README updated (if needed)
- [ ] Stack README updated (if needed)
- [ ] CONTRIBUTING.md updated (if process changed)
- [ ] SECURITY.md updated (if security posture changed)
- [ ] CHANGELOG.md updated (Unreleased section)
- [ ] Configuration changes documented with security notes
- [ ] Migration guide (if breaking changes)
- [ ] Architecture Decision Record (for significant changes)
- [ ] Security guide updated (docs/security-guide.md)

### Template Quality

- [ ] All placeholder variables documented
- [ ] Secure defaults provided (not development defaults)
- [ ] `.env.example` files updated
- [ ] Generated project structure consistent
- [ ] Cross-stack consistency maintained

### Deployment

- [ ] Kubernetes manifests updated (if needed)
- [ ] Helm chart updated (if needed)
- [ ] Dockerfiles updated (if needed)
- [ ] CI/CD workflows updated (if needed)
- [ ] Backward compatibility maintained
- [ ] Rollback plan considered

## Screenshots / Recordings

If applicable, add screenshots or recordings demonstrating the changes.

## Additional Notes

Any additional information, concerns, or context for reviewers.

---

### For Reviewers

- [ ] Template validation passes
- [ ] Generated project test build passes
- [ ] Security review completed (if required)
- [ ] All CI checks pass
- [ ] Security scan passes
- [ ] Documentation accurate
- [ ] No merge conflicts
- [ ] Cross-stack impact assessed
- [ ] Cryptographic changes reviewed by security expert