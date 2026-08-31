# ADR-0013: BFF-hosted OpenID4VP wallet credential verification

- **Status:** Accepted (scaffolded 2026-08-13: code + Terraform in `opda-demo-bff`; not
  deployed, and not tested against a real wallet, since none was available. See
  Consequences for exactly what is and isn't real.)
- **Date recorded:** 2026-08-13

## Context

`verifiable_credentials_scope.md` (the mortgage-offer VC hackathon scoping document)
describes a PoC for issuing and presenting verifiable credentials: SD-JWT VC over
OpenID4VCI/OpenID4VP, with a self-custodial customer wallet, an OpenID Federation
trust registry (Raidiam), and three credential types (Mortgage Offer, Property
Identity, Person Identity; see its Attachment A).

The ask that produced this ADR was deliberately narrower than a general-purpose VC
issuer service: extend `opda-demo-bff`, which already plays the *verifying
recipient* role in the existing demo (Scenario B/C's conveyancer/intermediary), with
BFF methods that request and verify a wallet presentation, rather than building a new
issuer/trust-registry service. Issuance and the wallet itself are explicitly out of
scope; a set of Raidiam demo apps that might have supplied a reference wallet turned
out, on download, to contain only the scoping document, so nothing here has been
exercised against a real wallet.

## Decision

Add four endpoints to `opda-demo-bff` implementing the verifier side of OpenID4VP,
correlated by `state` rather than `transactionDid`:

| Endpoint | Role |
|---|---|
| `POST /demo-api/wallet/presentation-request/{transactionDid}` | Creates a pending presentation, returns `state` + `requestUri` for the SPA to render as a QR/deep link |
| `GET /demo-api/wallet/request/{state}` | The OpenID4VP request object the wallet fetches |
| `POST /demo-api/wallet/callback` | `direct_post` target: wallet posts `vp_token` + `state` |
| `GET /demo-api/wallet/result/{state}` | SPA polls this for the outcome |

This is structurally the same *shape* as the existing Smoove webhook flow (an async
external callback, correlated back to a pending record, polled by the SPA), but it
is **not** built on `IWebhookStore`/`DynamoWebhookStore`. That store's `StoreAsync`
hard-codes Smoove's JWT claim shape (`data.transactionDid` / `event`) to derive its
keys; a wallet `vp_token` doesn't carry our transaction id at all (only the `state`
we generated at request time does), so a new `IWalletPresentationStore` /
`DynamoWalletPresentationStore` pair was added instead, against a new
`wallet_presentations` DynamoDB table (hash key `state`, 1h TTL; an abandoned
presentation isn't resumed).

Verification (`IWalletVerifier` / `SdJwtWalletVerifier`) does real work, not a canned
fixture:

- **`SdJwtVc`** structurally parses the SD-JWT VC wire format (`<issuer JWT>~<disclosure>~…~<optional KB-JWT>`),
  recomputing each disclosure's SHA-256 digest and checking it against the issuer
  JWT's `_sd` array: a genuine integrity check, independent of who signed it.
- **Signature verification is real RS256**, via the already-installed
  `System.IdentityModel.Tokens.Jwt`, whenever the credential's issuer is present in
  a trusted-issuer registry (`IIssuerKeyResolver` / `StaticIssuerKeyResolver`): a
  JSON map of issuer (`iss` HTTPS URL) → PEM public key, loaded from one SSM
  parameter (`WALLET_TRUSTED_ISSUERS_PATH`). This is deliberately the same shape as
  ADR-0012's auth-stub client registry: one JSON parameter, no real PKI, no OpenID
  Federation. The registry defaults to empty, so **every presentation fails
  verification until an operator registers at least one issuer**; fail-closed, not
  fail-open.
- **Holder binding is best-effort**: if a Key Binding JWT is present, its `nonce`
  claim is checked against the nonce issued with the request. `aud` and `sd_hash`
  are not checked (see Open questions).
- **Subject correlation** (Attachment A: the offer and the person-identity
  credential are tied together by matching given name / family name / date of
  birth, not by who presents them) is enforced when more than one credential is
  presented together.

## Consequences

**Real:** SD-JWT structural parsing and tamper detection; RS256 signature
verification against a registered key; subject correlation across credentials;
the four endpoints and their DI wiring; 53 passing tests including several that
build a genuine signed SD-JWT VC fixture and verify it end-to-end (see
`SdJwtWalletVerifierTests.cs` for a worked example of the wire format).

**Stubbed, on purpose, and named as such in code:**
- The trust registry is a flat SSM JSON parameter, not OpenID Federation: nothing
  in the scope doc's federation model is implemented.
- Holder binding doesn't check `aud` or recompute `sd_hash`, so it only catches a
  KB-JWT replayed against a different presentation request, not a KB-JWT crafted
  for a different verifier.
- Nothing has been run against a real wallet. The request/response shapes follow
  the OpenID4VP spec as read, not as observed working against an implementation.
- The SPA does not render any of this: the ask was BFF methods only. A verified
  credential is available at `GET /demo-api/wallet/result/{state}` but nothing
  displays it yet.
- Only top-level `_sd` digests are resolved (no recursive/nested disclosure), and
  `_sd_alg` other than `sha-256` is rejected rather than supported.

**For whoever picks this up next:** the natural place to start is a real wallet,
either the Raidiam reference wallet (once actually located) or any other
OpenID4VP-compliant one, to find out which of the above assumptions about the
request/response shape are wrong. `IWalletVerifier` and `IIssuerKeyResolver` are the
two seams designed for replacement: swap `StaticIssuerKeyResolver` for something
backed by a real trust registry, and `SdJwtWalletVerifier`'s holder-binding check
can be tightened without touching anything upstream of it.

## Alternatives considered

- **A new template repo for generic VC issuance** (the originally-discussed shape,
  mirroring `opda-ops/templates`): rejected in favour of the narrower BFF
  extension actually asked for. The estate can still grow a real issuer template
  later; nothing here forecloses it.
- **Extending `IWebhookStore`** instead of adding `IWalletPresentationStore`,
  rejected: `DynamoWebhookStore.StoreAsync` decodes Smoove's specific JWT claim
  shape to derive its DynamoDB keys, and a `vp_token` doesn't carry a
  `transactionDid` to decode in the first place. Forcing it through would mean
  fabricating a fake JWT wrapper purely to satisfy an unrelated store's parsing
  logic.
- **OpenID4VCI (issuance) hooks**: deferred, not built. `opda-demo-bff` has only
  ever played the verifying-recipient role in the demo; adding an issuance flow
  would mean the BFF minting credentials on someone else's behalf, a materially
  different trust position not asked for here.

## Open questions

- Should holder-binding verification be completed (`aud` + `sd_hash`) before this
  is exercised against a real wallet, or is nonce-only sufficient for a sandbox demo?
- Where does the trusted-issuer registry actually get its keys from in practice,
  a self-signed test issuer for the demo, or coordination with whoever ends up
  issuing real Mortgage Offer / Person Identity credentials?
- Does the SPA get a rendering pass once a real wallet is available to test against,
  or does this stay BFF-only indefinitely?
