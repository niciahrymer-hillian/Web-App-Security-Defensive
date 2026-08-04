# 📖 Lesson Plan — Web-App-Security-Defensive

> **Chain L — Cybersecurity (Simulation Only)** | Defending web applications: injection, XSS, CSRF, broken access control, and secrets handling — written from the defender's side.

## What This Project Is

Work through the vulnerability classes that affect every web application you build, and learn to prevent each one structurally rather than patch it reactively.

> **Scope:** this lesson is **defensive and simulation-only**. It builds no offensive tooling and targets no real system. Everything is practised in an isolated environment against systems I own.

## Learning Objectives

By the end I can:

1. Prevent SQL injection with parameterized queries, not escaping.
2. Prevent XSS with output encoding and a content security policy.
3. Defend state-changing requests against CSRF.
4. Enforce **authorization server-side on every request**.
5. Manage secrets so keys never enter version control.
6. Apply TLS, correct password hashing, and encryption at rest.

## Software You Will Use

- A deliberately vulnerable app (OWASP Juice Shop / WebGoat) in an isolated environment.
- Your own application, as the thing being hardened.
- OWASP Top 10 and cheat sheets.

## Build Order

1. Read the OWASP Top 10 and map each item to your own app.
2. Reproduce injection in the isolated practice app; then fix it properly.
3. Do the same for XSS and CSRF.
4. Audit your own app for broken access control on every endpoint.
5. Audit for secrets in git history.
6. Verify hashing, TLS, and at-rest encryption.

## Common Mistakes to Avoid

- Escaping input by hand instead of using parameterized queries.
- Hiding a UI element and treating that as authorization.
- Checking permissions once at login rather than per request.
- Committing a key and assuming deletion removes it from history.
- Rolling your own crypto or password hashing.

## Check Your Understanding

The quiz covers injection prevention, output encoding, CSRF tokens, server-side authorization, and secret handling.

## Why This Matters (Industry Application)

The OWASP Top 10 is the shared vocabulary of application security, and these vulnerabilities remain the
most commonly exploited in real breaches. Any backend or full-stack role expects you to write code that
doesn't introduce them, and code review increasingly means looking for exactly these patterns.

## Reflection Questions

- Which endpoint in your own application is most likely to have broken access control, and how would you prove otherwise?
- If a key leaked today, what is your rotation plan and how long would it take?
