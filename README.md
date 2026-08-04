# Web-App-Security-Defensive

### Defending web applications: injection, XSS, CSRF, broken access control, and secrets handling — written from the defender's side.

![Chain L](https://img.shields.io/badge/Chain%20L-DC2626?style=for-the-badge) [![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue?style=for-the-badge)](LICENSE-GPL) [![License: AGPL v3](https://img.shields.io/badge/License-AGPLv3-blue?style=for-the-badge)](LICENSE-AGPL)

[📖 Lesson Plan](docs/LESSON_PLAN.md) · [🎮 Interactive Tour](docs/interactive/index.html)

<!-- SCREENSHOT PLACEHOLDER: docs/screenshots/overview.png -->

> ⬜ **Scaffold pending.** Directory created to portfolio standard; full content (README, lesson plan, tour + quiz, skeleton code) still to be built. Part of **Chain L — Cybersecurity (Simulation Only)**.

## Why This Was Built

This is the Chain L project closest to my daily work. Every application I build has a login, a database,
and forms that accept user input, which means every one of them has the attack surface this project covers.

I want to understand each vulnerability class well enough to *prevent* it structurally rather than patch it
reactively — parameterized queries rather than escaping by hand, authorization checked on the server for
every request, secrets in environment variables and never in a repository. Broken access control in
particular is the one I most want to be rigorous about, since it's the easiest to get subtly wrong.

## Why This Matters (Industry Application)

The OWASP Top 10 is the shared vocabulary of application security, and these vulnerabilities remain the
most commonly exploited in real breaches. Any backend or full-stack role expects you to write code that
doesn't introduce them, and code review increasingly means looking for exactly these patterns.

## Topics Covered

| Area | What this project covers |
|------|--------------------------|
| Injection | SQL injection and why parameterized queries end it |
| XSS | Output encoding, content security policy, and safe templating |
| CSRF | Tokens, SameSite cookies, and state-changing requests |
| Access control | Server-side authorization on every request, not just the UI |
| Secrets | Environment variables, rotation, and keeping keys out of git |
| Transport & storage | TLS, password hashing, and encryption at rest |

## How This Connects

Chain L (Cybersecurity — Simulation Only). Applies directly to every web project I build, including my Chain G work; builds on **Security-Foundations-Threat-Literacy**.

---
Dual licensed — [GPL v3](LICENSE-GPL) and [AGPL v3](LICENSE-AGPL).
