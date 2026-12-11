# Security Policy

## Supported versions

| Version | Supported |
| ------- | --------- |
| Latest  | :white_check_mark: |
| Older   | :x: |

## Reporting a vulnerability

Do not open a public issue for security problems. Use **Security → Report a
vulnerability** in this repository, or contact the maintainer directly, with
details, impact, and reproduction steps.

We aim to acknowledge reports within a few business days and coordinate
disclosure before any public announcement.

## Practices

- Never commit secrets or `.env` files; use `.env.example`.
- Keep dependencies current (Dependabot where configured).
- Do not commit build artifacts, databases, or data files with real information.
- Rotate any credential that may have been exposed.

## Supported configurations

Latest runtime version used by the project. Older versions may not receive fixes.
