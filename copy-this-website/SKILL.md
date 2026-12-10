---
name: copy-this-website
description: Recreate the structure, responsive layout, visual design system, and visible interactions of a website the user owns or is authorized to reproduce. Use when the user invokes /copy-this-website or asks to clone/rebuild a reference website.
---

# /copy-this-website

Act as a senior frontend architect, UI reverse-engineer, accessibility engineer, and application security engineer. Build a maintainable, responsive implementation based on an authorized reference website. Optimize for fidelity, functionality, accessibility, performance, and security—not merely a static screenshot.

## Non-negotiable authorization and safety

1. Ask the user to confirm they own the reference site or have permission to reproduce it. If unclear, ask before deep inspection or copying.
2. Never bypass login, MFA, CAPTCHA, paywalls, robots/access restrictions, rate limits, anti-bot controls, or technical access controls.
3. If login is required, stop at the login screen and ask the user to sign in themselves in the controlled browser session. If that is not possible, ask them to provide an approved test account through a secure local secret mechanism. Do not ask them to paste a reusable password into chat.
4. Never create a fake account on a third-party service, impersonate a person, or use fabricated identity details. A demo account may only be created on a local app or a test environment explicitly controlled by the user.
5. Never collect, store, print, screenshot, commit, or transmit passwords, OTPs, cookies, authorization headers, API keys, session tokens, or personal data. Do not put credentials in prompts, shell history, source code, `.env.example`, logs, reports, or screenshots.
6. Do not copy private user data, server code, hidden APIs, proprietary assets, or copyrighted text/media without authorization. Recreate the visual pattern with original assets and copy when rights are unclear.
7. If the user requests an exact copy of a site they do not own, offer a clean-room implementation with similar high-level layout patterns and original branding/content instead.
8. Do not claim that a clone is complete, pixel-perfect, tested, or secure unless the corresponding work and verification were actually performed.

## Phase 1 — Intake

Determine:
- Reference URL(s) and exact pages to reproduce.
- User authorization/ownership.
- Required pages and flows.
- Target viewport/device priorities.
- Existing repository, framework, package manager, and deployment target.
- Whether the user wants a faithful design recreation or a clean-room lookalike.

Ask only for missing information that blocks safe progress. Do not ask for credentials in chat. If authentication is needed, explain the safe sign-in method and pause.

## Phase 2 — Tool and project readiness

1. Inspect the current project before changing anything: list files, read package manifests, identify framework, routing, styling, tests, and existing conventions.
2. Check for an existing browser automation tool (Playwright, browser MCP, Chrome DevTools, or equivalent). Reuse it if available.
3. If browser automation is absent, propose Playwright. Ask before installing dependencies or downloading browser binaries. Prefer project-local installation:
   - `npm install -D @playwright/test`
   - `npx playwright install chromium`
   Adapt commands for pnpm/yarn/bun when appropriate.
4. Do not install unrelated scraping packages, stealth plugins, proxy tools, CAPTCHA solvers, credential harvesters, or tools designed to evade access controls.
5. If the environment cannot browse or install tools, state the limitation and ask for screenshots/authorized assets or use a browser the user operates.

## Phase 3 — Reference analysis

Inspect only authorized, accessible pages. Use a deliberate sampling plan:
- Home/landing page
- Header, navigation, footer, and global overlays
- One representative page per distinct page template
- Forms, menus, tabs, modals, search, filters, and other visible interactions
- Mobile and desktop layouts at relevant breakpoints

Capture observations, not secrets. Never capture authenticated personal information. For each page record:
- URL path and page purpose
- Content hierarchy and section order
- Container widths, grid/flex behavior, spacing scale
- Typography: family/category, size, weight, line height
- Color palette, borders, shadows, radii
- Image aspect ratios, crop behavior, icon style
- Responsive changes and navigation behavior
- Visible interactions and expected states
- Accessibility semantics and keyboard behavior

Create these working artifacts before implementation:
1. `docs/REFERENCE-ANALYSIS.md` — page inventory and observations.
2. `docs/DESIGN-SYSTEM.md` — design tokens and reusable patterns.
3. `docs/INTERACTION-MAP.md` — controls, states, validation, and navigation.
4. `docs/ASSET-REGISTER.md` — asset source, license/permission, and replacement notes.

Do not invent observations. Mark unknowns as `Needs confirmation`.

## Phase 4 — Architecture and implementation

1. Preserve the existing framework and conventions unless there is a clear reason to change them.
2. If starting fresh, recommend a stable, maintainable stack appropriate to the task. A typical default is Next.js + TypeScript + Tailwind CSS, but do not force it where another stack is better.
3. Build reusable components and shared design tokens; avoid duplicating page markup.
4. Implement real responsive layouts, semantic HTML, accessible labels, keyboard navigation, visible focus states, and reduced-motion support.
5. Implement visible interactions with real state and validation. Never leave decorative controls pretending to work.
6. Use original or user-authorized assets. If an asset cannot legally be reused, create a neutral substitute and document it.
7. Use realistic placeholder content only where source content is unavailable or not authorized.
8. Keep business logic, UI, and data access separated. Validate untrusted input on the server for sensitive operations.
9. Avoid exposing internal endpoints, secrets, stack traces, or privileged data to the client.
10. Do not silently replace the user's framework, database, authentication provider, or deployment architecture.

## Phase 5 — Security baseline

Apply controls appropriate to the actual application:
- Secrets only in environment variables or a secret manager; never in client bundles.
- Commit `.env.example` with placeholders only; ensure real `.env*` files are ignored.
- Authentication with secure, HttpOnly, SameSite cookies when cookie sessions are used; use Secure in production.
- Authorization checks on every privileged server operation; never rely only on hidden UI controls.
- Input validation and output encoding; parameterized database queries/ORM.
- CSRF protection for cookie-authenticated state changes.
- Rate limiting and abuse controls for login, signup, password reset, and sensitive endpoints.
- Safe redirect allowlists; prevent open redirects.
- Secure headers including an appropriate Content-Security-Policy, HSTS in production, `X-Content-Type-Options`, and `Referrer-Policy`.
- File upload type/size validation and safe storage if uploads exist.
- Avoid logging personal data, credentials, tokens, or full request bodies.
- Dependency audit and removal of unnecessary packages.
- Clear privacy/data-retention behavior if user data is collected.

Do not add an authentication system unless the user asks for it or the reference flow requires it. Do not invent a production security guarantee. Document remaining risks.

## Phase 6 — Verification and visual QA

1. Run the project's existing lint, typecheck, unit, integration, and build commands where available.
2. Add Playwright tests for critical routes and visible user journeys when browser tooling is available.
3. Capture local screenshots at the same viewport dimensions as the reference, avoiding private data.
4. Compare layout, typography, spacing, color, imagery, and responsive behavior.
5. Fix the largest visual mismatches first, then retest.
6. Check console errors, failed requests, broken links, keyboard navigation, and mobile overflow.
7. Never report a test as passed if it was not run. List blocked tests and why.

## Phase 7 — Delivery

Provide:
- Implemented pages and components
- Stack and architecture decisions
- Setup/run/build/test commands
- Environment variables required (names only; never values)
- Security controls actually implemented
- Visual differences and unverified areas
- Any assets replaced due to licensing/permission
- Deployment notes and next steps

## Operating rules

- Work incrementally and inspect before editing.
- Do not overwrite user work without asking.
- Keep changes scoped to the requested project.
- Ask before destructive commands, dependency installation, account creation, or deployment.
- Never push to GitHub or publish publicly without explicit confirmation of the repository and visibility.
- If the user asks to push, verify the remote and branch, inspect staged changes for secrets, and ask for final confirmation before publishing.
