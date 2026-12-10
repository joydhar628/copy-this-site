# Security Policy

## Credential handling

This project does not need a shared signup credential. Every operator must use their own authorized access. Credentials must be entered only into the target site's legitimate login UI or a secure local secret manager. Never paste credentials into chat or commit them.

## Never commit

- `.env`, `.env.*` (except explicitly safe templates such as `.env.example`)
- Browser profiles, cookies, Playwright `storageState` files
- API keys, passwords, OTPs, tokens, private certificates
- Authenticated screenshots, traces, HAR files, or personal data

## Reporting

Report security issues privately to the repository maintainer. Do not publish exploitable details before a fix is available.
