# Security Policy

## Reporting a Vulnerability

Do not disclose vulnerabilities publicly or open a public issue.

Report privately via [GitHub Security Advisories](https://github.com/txsure/txsure/security/advisories/new) and include:

- Affected component (`apps/api`, `apps/application`, `packages/sdk`, `packages/banks`, Docker image, or install script)
- Version, image tag, or commit hash
- Steps to reproduce or a proof of concept
- Potential impact and any suggested mitigation

We will respond within 72 hours. Once confirmed, we will release a patch as soon as possible and coordinate public disclosure after the fix ships (or after 90 days if unresolved). You will be credited unless you ask otherwise.

## Supported Versions

txsure is pre-1.0. Security fixes land on `main` and ship in the next tagged release and Docker image. Self-hosted operators should pin an image tag and upgrade promptly on security releases.

## Scope

In scope:

- Authentication, sessions, and `better-auth` configuration
- API key issuance, storage, and verification
- Webhook signing, verification, replay protection, and SSRF controls
- Public checkout (`/c/:id`): session isolation, uploads, and enumeration
- Bank receipt verification logic and outbound request handling
- Secret handling in the Docker image, `scripts/install.sh`, and `.env` generation
- Cross-tenant or cross-merchant data exposure

Out of scope:

- Self-hosted misconfigurations (exposed Postgres/Redis ports, weak or shared secrets, missing TLS)
- Social engineering, spam, physical access, or volumetric DoS
- Public dependency advisories without a txsure-specific exploit path
- Automated scanner output without a working reproduction

## A Note on Funds

txsure never processes, holds, or transfers money—funds go directly from payer to merchant bank account. A compromise cannot drain funds directly, but it can approve fraudulent submissions or expose payer data.
