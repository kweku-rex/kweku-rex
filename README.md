# Elvis Rexford

**IT Support Engineer moving into Identity & Access Management.**
Building in the open: a personal Microsoft Entra ID lab tenant, everything
scripted, everything documented, nothing touching an employer's directory.

Currently working towards **SC-300: Microsoft Identity and Access Administrator**
(scheduled November 2026).

---

### 📁 [IAM RoadMap](https://github.com/kweku-rex/iam-roadmap) — 24 weeks, in public

One folder per week: what I learned, the scripts I ran, the evidence, and what
broke.

| | |
|---|---|
| [Week 1](https://github.com/kweku-rex/iam-roadmap/tree/main/week-01-fundamentals) | Lab tenant, break-glass account design, Zero Trust |
| [Week 2](https://github.com/kweku-rex/iam-roadmap/tree/main/week-02-protocols) | OAuth 2.0, OIDC, SAML and SCIM — with traces from my own tenant |
| [Week 3](https://github.com/kweku-rex/iam-roadmap/tree/main/week-03-directory-objects) | A 25-person directory built from code: users, groups, dynamic membership, roles |
| [Week 4](https://github.com/kweku-rex/iam-roadmap/tree/main/week-04-graph-api) | Unattended Graph reporting: app-only, certificate auth, least privilege |

*Ahead:* Conditional Access as code · entitlement management · PIM just-in-time
access · an event-driven joiner-mover-leaver engine · Entra → AWS federation.

---

### Where I'm coming from

Support work is where you find out that identity is not an abstraction. Most
tickets that look like "I can't get in" are really an access model nobody wrote
down: permissions granted for one project and never removed, a shared account
with a password in a team chat, a leaver whose SaaS logins outlived their badge.

I'm moving into IAM to work on that from the other side — designing the access
model instead of resetting passwords against it.

---

### Toolkit

`Microsoft Entra ID` · `Microsoft Graph (PowerShell SDK + REST)` · `Conditional Access`
`PowerShell` · `Git` · `KQL` · `SAML / OIDC / OAuth 2.0 / SCIM`

---

<sub>Everything is built in a personal lab tenant. Tenant identifiers, object IDs
and credentials are redacted per REDACTION.md, enforced with a gitleaks
pre-commit hook.</sub>
