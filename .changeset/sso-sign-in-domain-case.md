---
"@better-auth/sso": patch
---

SSO sign-in now trims and lowercases the domain from `email` or `domain` before looking up a provider, so mixed-case addresses such as `Alice@Acme.com` match providers stored with lowercase domains on case-sensitive databases. The original `email` casing is still preserved for OIDC `login_hint`.
