# Support

## Getting Help

### Documentation

- [README](README.md) - Project overview and quick start
- [Stack Templates](templates/) - Language-specific documentation
- [Architecture Docs](docs/architecture/) - ADRs and design decisions
- [API Documentation](docs/api/) - OpenAPI specifications
- [Runbooks](docs/runbooks/) - Operational procedures
- [Security Guide](docs/security-guide.md) - Security configuration
- [CHANGELOG](CHANGELOG.md) - Release history

### Community Support

- **GitHub Discussions**: [Ask questions, share ideas](https://github.com/RasimAghayev/user-auth-service/discussions)
- **GitHub Issues**: [Bug reports and feature requests](https://github.com/RasimAghayev/user-auth-service/issues)
- **Stack Overflow**: Tag `user-auth-service`

### Direct Support

- **Email**: support@rasimaghayev.com
- **Response Time**: 1-2 business days (auth services are critical)

## Commercial Support

For enterprise support, SLA guarantees, and custom template development:

- **Email**: enterprise@rasimaghayev.com
- **Services**: Custom stack development, migration assistance, architecture review, security audit, training workshops, incident response

## Contributing to Support

Help improve support by:

- Improving template documentation
- Answering questions in Discussions
- Triaging issues
- Writing tutorials and guides for specific stacks
- Reporting bugs in generated projects
- Contributing security improvements

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## FAQ

### General Questions

**Q: What is this template for?**
A: Rapid initialization of production-ready authentication services in multiple languages/frameworks.

**Q: Which stacks are supported?**
A: Go (Chi/JWT-Go), Java (Spring Security 6), Python (FastAPI/python-jose), Node.js (Fastify/@fastify/jwt), Rust (Axum/jsonwebtoken).

**Q: How do I use this template?**
A: Click "Use this template" on GitHub, select your stack, and follow the stack-specific README.

**Q: Can I add my own stack?**
A: Yes! See [CONTRIBUTING.md#adding-a-new-stack](CONTRIBUTING.md#adding-a-new-stack).

**Q: Is this production-ready?**
A: Yes, each stack includes production-grade authentication, authorization, observability, security, and CI/CD.

### Authentication Features

**Q: What authentication methods are supported?**
A: JWT, OAuth2/OIDC, API Keys, Sessions, Magic Links, WebAuthn/FIDO2, TOTP.

**Q: Does it support social login?**
A: Yes, Google, GitHub, Microsoft, GitLab, and custom OIDC providers.

**Q: Is MFA supported?**
A: Yes, TOTP (RFC 6238) and WebAuthn/FIDO2 (passwordless).

**Q: What password hashing is used?**
A: Argon2id (preferred) with BCrypt fallback.

**Q: Does it support RBAC/ABAC?**
A: Yes, both RBAC and ABAC (via OPA/Cedar) are supported.

### Template Usage

**Q: How do I customize a generated project?**
A: Modify the generated files directly. The template is a starting point, not a framework.

**Q: How do I update a generated project with template improvements?**
A: This is a copy-paste template, not a dependency. Manually apply improvements or re-generate.

**Q: Can I use just the Kubernetes/Helm parts?**
A: Yes, the `kubernetes/` and `docker/` directories are standalone.

**Q: How do I configure for my cloud provider?**
A: Use Kubernetes overlays (`kubernetes/overlays/`) and Helm values files.

### Security

**Q: Are there any known vulnerabilities?**
A: Check GitHub Security Advisories and Dependabot alerts for the latest information.

**Q: How do I report a security issue?**
A: Email security@rasimaghayev.com - do not create public issues.

**Q: Is the template audited?**
A: We run automated security scans in CI. Third-party audits are welcome.

### Troubleshooting

**Template generation fails**
- Ensure you have all prerequisites installed
- Check stack-specific requirements in `templates/<stack>/README.md`
- Run `make template-validate` to check template syntax

**Generated project doesn't build**
- Verify Docker is running
- Check stack-specific build instructions
- Ensure all dependencies are available

**CI pipeline fails**
- Check GitHub Actions logs
- Verify secrets are configured
- Ensure Docker registry access

**Kubernetes deployment fails**
- Verify kubectl context
- Check namespace exists
- Validate Helm values

**Database migration fails**
- Check PostgreSQL connectivity
- Verify migration files are valid
- Check for conflicting migrations

## Release Information

- **Release Cycle**: Monthly (security-focused)
- **Versioning**: [Semantic Versioning](https://semver.org/)
- **Announcements**: GitHub Releases, Discussions, Security Advisories
- **Migration Guides**: Provided for all breaking changes

## Stack-Specific Support

| Stack | Documentation | Issues |
|-------|---------------|--------|
| Go | [templates/go-auth/README.md](templates/go-auth/README.md) | [Go Issues](https://github.com/RasimAghayev/user-auth-service/issues?q=label%3Ago) |
| Java | [templates/java-auth/README.md](templates/java-auth/README.md) | [Java Issues](https://github.com/RasimAghayev/user-auth-service/issues?q=label%3Ajava) |
| Python | [templates/python-auth/README.md](templates/python-auth/README.md) | [Python Issues](https://github.com/RasimAghayev/user-auth-service/issues?q=label%3Apython) |
| Node.js | [templates/node-auth/README.md](templates/node-auth/README.md) | [Node Issues](https://github.com/RasimAghayev/user-auth-service/issues?q=label%3Anode) |
| Rust | [templates/rust-auth/README.md](templates/rust-auth/README.md) | [Rust Issues](https://github.com/RasimAghayev/user-auth-service/issues?q=label%3Arust) |

## License

This project is licensed under the MIT License - see [LICENSE](LICENSE) for details.