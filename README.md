# Copy This Website — Claude Code Skill

A security-first Claude Code skill for recreating the **structure, layout, visual language, and interaction patterns** of websites that you own or are authorized to reproduce.

It does not bypass authentication, paywalls, CAPTCHAs, anti-bot controls, or access restrictions. It does not copy private data, proprietary assets, or backend secrets. When a reference site requires login, Claude must ask the operator to sign in through the browser or provide credentials through a secure, local-only flow. Credentials must never be written to project files, prompts, logs, screenshots, commits, or reports.

## Slash command

Install the skill and invoke it in Claude Code with:

```text
/copy-this-website https://example.com
```

If no URL is supplied, Claude asks for the reference URL.

## Installation

### Project-level

Copy this folder into the target project:

```text
.claude/skills/copy-this-website/SKILL.md
```

Then restart Claude Code if needed and run `/copy-this-website`.

### User-level

Copy the skill folder to:

```text
~/.claude/skills/copy-this-website/SKILL.md
```

### Browser tooling

The skill first inspects available tools and the project package manager. It prefers existing browser automation. If needed, it can install Playwright as a development dependency after asking for approval:

```bash
npm install -D @playwright/test
npx playwright install chromium
```

It must not install packages globally or modify unrelated projects without approval.

## Workflow

1. Confirm the target URL and authorization to reproduce it.
2. Check whether the site is publicly accessible. If login is required, request user-led sign-in; never invent accounts or use someone else's credentials.
3. Inspect representative pages, responsive breakpoints, navigation, forms, and visible interactions.
4. Produce a page inventory, design tokens, component map, interaction map, and asset inventory.
5. Build an original implementation using the existing stack where practical. Otherwise propose a maintainable stack before making major changes.
6. Add security controls, accessibility, responsive behavior, and tests.
7. Compare screenshots at matching viewport sizes and iterate.
8. Deliver setup instructions, limitations, and a completion report.

## Security

- Never hardcode secrets or credentials.
- Never commit `.env`, browser profiles, cookies, tokens, session storage, or downloaded private data.
- Keep `.env*`, Playwright auth state, traces, and local captures out of Git.
- Use `.env.example` with placeholders only.
- Use server-side validation for privileged operations.
- Apply secure headers, CSRF protection where applicable, rate limiting, safe redirects, and least-privilege access.
- Do not claim a site is secure merely because these controls are listed; test and report what was actually implemented.
- Do not reproduce a third-party brand's logo, copyrighted copy, or proprietary imagery unless the user has rights or permission. Use original substitutes or user-provided licensed assets.

## Repository contents

- `.claude/skills/copy-this-website/SKILL.md` — main skill instructions
- `docs/SECURITY.md` — security policy
- `docs/WORKFLOW.md` — detailed workflow
- `.gitignore` — excludes secrets and browser state
- `LICENSE` — MIT
- `CONTRIBUTING.md` — contribution guide
