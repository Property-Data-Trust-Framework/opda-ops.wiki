# ADR-0012: Self-hosted auth stub replaces the Raidiam directory; DISCONNECTED_MODE flag

- **Status:** Accepted (implemented 2026-07-15; deployment pending — see RAIDIAM_DECOUPLING.md Pass 2 in the sandbox workspace)
- **Date recorded:** 2026-07-15

## Context

Every runtime dependency on the Raidiam trust framework is perimeter-shaped: the
per-API Lambda authorizer introspects bearer tokens against Raidiam
([[ADR-0011-security-model-mtls-oauth-introspection|ADR-0011]]), and consumers (BFF,
Bruno) mint tokens from the Raidiam directory using Raidiam-issued transport certs
([[ADR-0005-private-key-jwt-rs256|ADR-0005]]). The service apps themselves make no
Raidiam calls. Raidiam access is sponsor-gated and the transport certs expire on
their own clock, so the sandbox needs to outlive the Raidiam relationship — and
ideally demo with zero external dependencies at all.

## Decision

Two independent layers:

1. **Auth stub** (`opda-shared-services/cmd/authstub/`, deployed by
   `opda-ops/terraform/auth-stub/` as a **private API Gateway routed through the
   shared mTLS proxy under `/auth`** — public Lambda Function URLs on this
   account need an extra grant that Terraform cannot express, see Key-Learnings; the proxy exempts `/auth/`
   from its bearer-presence check since these endpoints are where tokens come
   from): a `/token` endpoint minting **stateless HMAC opaque tokens**
   (`base64url(client_id|scope|exp) . base64url(HMAC-SHA256)`) for clients
   registered in one SSM JSON parameter, and an RFC 7662 `/token/introspection`
   endpoint. It **never returns `cnf`**, so the
   authorizer's RFC 8705 certificate binding self-disables. Decoupling any API is a
   GitHub-variable flip (`OAUTH_ISSUER` → stub URL) + redeploy — **zero authorizer
   code changes**. Client-assertion signatures are deliberately not validated
   (sandbox-grade; the registry constrains `client_id` + scopes, and every mint is
   logged).
2. **`DISCONNECTED_MODE`** (per-repo GitHub variable → Terraform → env): forces
   authorizer bypass on the APIs, and in the BFF skips token minting (static bearer)
   and wraps every upstream client in a fixture-serving fallback decorator (canned
   PDTF v3.5 fragments in live response shapes, fixture-marked provenance, loud
   CloudWatch warnings). The demo then works with no Raidiam, no partner APIs, and
   no OPDA APIs reachable.

## Consequences

- The Raidiam cert-expiry deadline disappears; tokens get sandbox-friendly TTLs
  (default 1h vs Raidiam's 5min).
- The security *model* still demos end-to-end (mint → introspect → scope
  enforcement) against the stub; only the trust anchor is weakened, and only to
  sandbox grade. Hardening options are documented in the stub README.
- PDI / ViewMyChain / Sprift authenticate us via Raidiam and cannot be decoupled
  unilaterally — the BFF therefore mints partner tokens from a separate
  `PARTNER_TOKEN_ENDPOINT` (pinned to Raidiam) so partner features survive the stub
  switch; they run on fixtures under DISCONNECTED_MODE and die naturally when the
  Raidiam registration/certs lapse.
- Smoove event simulation (webhooks) inherently needs the live Smoove service;
  disconnected demos replay whatever events are already stored.
- The `/auth` route is public (via the shared proxy): possessing a registered
  `client_id` yields stub tokens for our sandbox APIs — comparable exposure to
  BYPASS_AUTH demo mode, with better ergonomics and audit logging.
- One issuer URL for every consumer: `https://dev.api.smartpropdata.org.uk/auth`
  (authorizers reach it via NAT exactly as they reached Raidiam).
- **Fully reversible per repo** while the Raidiam registrations + transport certs
  remain valid — the operational switch matrix (all three modes, both directions,
  hostname trap, prerequisites) lives in [[Runbook]] § "Auth modes".
