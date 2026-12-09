# Accessibility Statement

## Commitment

We are committed to making the User Auth Service Template accessible to all users, including those with disabilities. We strive to conform to WCAG 2.1 Level AA standards for all documentation and generated project templates.

## Standards Compliance

This project aims to meet:

- **WCAG 2.1 Level AA** - Web Content Accessibility Guidelines
- **Section 508** - US Federal Accessibility Standards
- **EN 301 549** - European Accessibility Standard

## Documentation Accessibility

Our documentation follows:

- Semantic HTML structure when rendered
- Sufficient color contrast (4.5:1 minimum)
- Keyboard-navigable documentation site
- Alt text for all images and diagrams
- Captions for video content
- Responsive design for all screen sizes
- Clear heading hierarchy
- Descriptive link text

## Template Accessibility

Generated projects from this template include:

### Authentication UI Accessibility (if UI templates included)
- Semantic HTML forms with proper labels
- ARIA attributes for dynamic content
- Focus management for modals/dialogs
- Error announcements for screen readers
- Sufficient color contrast for error/success states
- Keyboard-accessible all interactive elements

### API Accessibility
- Consistent, predictable endpoint naming
- Clear, descriptive error messages with error codes
- Comprehensive OpenAPI/Swagger documentation
- Versioned APIs to prevent breaking changes

### Developer Experience
- Well-documented SDKs and client libraries
- Clear authentication and authorization flows
- Detailed integration guides
- Example implementations in multiple languages
- Accessible CLI tools with --help and autocomplete

### CLI Accessibility
- Descriptive command names and flags
- Comprehensive help text
- Color-blind safe output (optional colors)
- Progress indicators for long operations
- Structured output formats (JSON, YAML)

### MFA Accessibility
- TOTP: Text-based backup codes, QR code alt text
- WebAuthn: Platform authenticator support (TouchID, Windows Hello, Android)
- SMS/Email fallback for users without smartphones

## Testing

We validate accessibility through:

- Automated testing with axe-core on documentation site
- Manual testing with screen readers (NVDA, JAWS, VoiceOver)
- Keyboard-only navigation testing
- Color contrast analysis
- Regular accessibility audits of generated projects

## Known Limitations

- Some third-party OAuth2 provider UIs may not meet our standards
- Generated dashboard UIs (Grafana, etc.) depend on upstream accessibility
- CLI color output may not be accessible to all users (disable with `--no-color`)
- WebAuthn requires platform support (not all devices/browsers)

## Feedback

We welcome accessibility feedback:

- **Email**: accessibility@rasimaghayev.com
- **GitHub**: [Create an issue](https://github.com/RasimAghayev/user-auth-service/issues/new?template=docs.md)
- **Discussions**: [Accessibility category](https://github.com/RasimAghayev/user-auth-service/discussions/categories/accessibility)

## Roadmap

- [ ] Complete WCAG 2.1 AA audit of documentation site
- [ ] Add accessibility testing to CI pipeline
- [ ] Provide accessible generated project examples
- [ ] Regular third-party accessibility reviews
- [ ] Accessibility checklist for new stack contributions
- [ ] Screen reader testing for MFA flows

## Resources

- [WCAG 2.1 Guidelines](https://www.w3.org/WAI/standards-guidelines/wcag/)
- [WAI-ARIA Authoring Practices](https://www.w3.org/WAI/ARIA/apg/)
- [Section 508 Checklist](https://www.section508.gov/create/checklist/)
- [FIDO Alliance Accessibility](https://fidoalliance.org/accessibility/)