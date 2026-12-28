<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="logo-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="logo-light.svg">
    <img src="logo-light.svg" alt="Permesi" width="72">
  </picture>
</p>

<h1 align="center">Permesi</h1>

<p align="center">
  <strong>Your identity, everywhere.</strong><br>
  Open-source, privacy-first digital identity platform and OpenID Connect provider, written in Rust.
</p>

<p align="center">
  <a href="https://www.permesi.com/"><strong>Website &amp; docs</strong></a> ·
  <a href="https://permesi.com/"><strong>Permesi</strong></a> ·
  <a href="https://permesi.dev/"><strong>Dev instance</strong></a> ·
  <a href="https://permesi.github.io/permesi/">API reference</a> ·
  <a href="https://github.com/permesi/permesi">Source</a> ·
  <a href="https://github.com/permesi/permesi-helm">Helm charts</a>
</p>

---

One account for the web — and one self-hosted platform for operators. People
control how they sign in and what they share publicly; operators manage
applications, access rules, and OAuth 2.0 / OpenID Connect clients from one
place.

## Why Permesi

**🔐 Protect user credentials**
Users sign in with discoverable WebAuthn passkeys, client-side OPAQUE password
authentication (the password never leaves the browser), or a connected Google
account. Accounts can add multi-factor authentication with TOTP, hardware
security keys, and recovery codes, and inspect or revoke OAuth grants anytime
under Connected apps.

**🪪 Own your public identity and avatars**
Privacy is the default: nothing is public until you opt in. Accounts can publish
a portable identity card (`/{public_id}` with an optional `/{username}` alias),
machine-readable `profile.json` and RFC 6350 `vcard`, SSH (`.keys`) and PGP
(`.gpg`) public keys, and a universal Gravatar-alternative avatar
(`/a/{public_id}`) without email hashing — delivered as sanitized WebP variants
from private S3-compatible object storage.

**🧩 Manage applications without multi-tenant sprawl**
One Permesi instance is one space of applications managed by platform operators
(need an isolated space? run a second instance, even on shared PostgreSQL and
OpenBao servers). Each application defines who can sign in (`everyone` or
`assigned` with per-person allow/block exceptions), its own token audience,
public or confidential OAuth clients, exact redirect URIs, and
`<resource>:<action>` API scopes. Applications integrate via OAuth 2.0 and
OpenID Connect using Authorization Code + S256 PKCE, rotating refresh-token
families, and OpenBao-signed RS256 tokens.

**🧱 Make the trust boundary explicit**
Public edge traffic stays separate from core identity logic:

| Component | Role |
| --- | --- |
| **Genesis** | Runs at the public edge and mints short-lived PASETO `v4.public` (Ed25519) admission tokens via OpenBao Transit. |
| **Permesi** | Verifies admission tokens locally and handles authentication, public profiles and avatars, applications, consent, and OAuth/OIDC token issuance. |
| **Web console** | Rust/WebAssembly (Leptos) console for personal accounts, public profiles, connected apps, and platform administration. |

Services are stateless and share **PostgreSQL 19** with least-privilege runtime
roles. **OpenBao** provides Transit signing and encryption, KV secrets, internal
PKI, and dynamic database credentials; avatar binaries live in optional
**S3-compatible object storage** (AWS S3, Cloudflare R2, RustFS).

## Get started

| | |
| --- | --- |
| 🌐 **[Website & docs](https://www.permesi.com/)** | Project overview, interactive walkthroughs, and guides |
| 🚪 **[Permesi](https://permesi.com/)** | Production platform (`permesi.dev` for development testing) |
| 📦 **[permesi/permesi](https://github.com/permesi/permesi)** | Source code, architecture docs, and local quickstart |
| ⎈ **[permesi/permesi-helm](https://github.com/permesi/permesi-helm)** | Helm charts for Kubernetes deployments |
| 📖 **[API reference](https://permesi.github.io/permesi/)** | OpenAPI reference for Permesi and Genesis |

## Contributing

Issues and pull requests are welcome. Start with the
[contributing guide](https://github.com/permesi/permesi/blob/main/CONTRIBUTING.md),
the [AI policy](https://github.com/permesi/permesi/blob/main/AI_POLICY.md),
and the [security policy](https://github.com/permesi/permesi/blob/main/.github/SECURITY.md).
Permesi is released under the
[BSD 3-Clause License](https://github.com/permesi/permesi/blob/main/LICENSE).
