# Security Policy

## Supported Versions

The following versions of this project are currently being supported with security updates:

| Version | Supported          |
| ------- | ------------------ |
| v1.0.x  | :white_check_mark: |

## Reporting a Vulnerability

If you find a security vulnerability, please do not report it publicly. Instead, please email the developer at [tiwariprathmesh28@gmail.com](mailto:tiwariprathmesh28@gmail.com).

## Implemented Security Features

- **HTTPS Only**: Enforced via Vercel and HSTS headers.
- **Security Headers**: Configured in `next.config.mjs` to protect against Clickjacking, MIME sniffing, and cross-site leaks.
- **Dependency Management**: Using `pnpm` for secure and reproducible builds.
