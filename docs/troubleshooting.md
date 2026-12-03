# Troubleshooting

Common symptoms, causes, and fixes. All node logs are written to AM's log infrastructure (non-sensitive metadata only — never credentials or tokens).

## Node setup and discovery

**The node does not appear in the Journey Builder palette.**
- Confirm the JAR is on the classpath (`WEB-INF/lib` or your custom-node deployment location) and AM was restarted.
- The node registers under the *Marketplace* tag — check that category filter in the palette.

## Runtime failures (journey routed to `error`)

The node routes to `error` on any integration failure — check the AM logs for the corresponding entry. Frequent causes:

**Missing identifier.**
- Symptom: log entry mentioning a missing OneTrust consent identifier; an `ACCEPT_FAILED` audit event.
- Cause: no value under the configured **Identifier Shared-State Key** (default `username`) when the node ran.
- Fix: place the node after a username/identity-capturing node, or set **Identifier Shared-State Key** to a key an upstream node populates.

**OneTrust HTTP errors.**
- `401`/`403` on any call — the OAuth client credentials are wrong, or the client lacks API access in OneTrust.
- `404` on the disclosure fetch — the **Collection Point ID** is wrong.
- Connection or read timeouts — the OneTrust host is unreachable from AM/AIC (egress/proxy) or slow; raise **Read Timeout (ms)** and verify network egress.

**Malformed host.**
- Symptom: log entry "OneTrust host must be an absolute http(s) URL".
- Fix: set **OneTrust Host** (and **Consent Receipt Host** if used) to a full base URL including scheme, e.g. `https://acme.my.onetrust.com`.

**Consent receipt fails while disclosure works.**
- A blank **Consent Receipt Host** breaks receipt requests — set it (usually the same URL as the OneTrust Host). See [Configuration → Connection](configuration.md#connection).

**Profile write-back failure.**
- Symptom: log entry "Profile write-back failed" or "Could not resolve data subject"; journey routed to `error` even though OneTrust recorded the receipt (check the audit trail — the `ACCEPTED` event with receipt reference is emitted before the write-back).
- Cause: the consent profile attributes do not exist in the user schema, or the user could not be resolved.
- Fix: create the three attributes (see [Configuration → User profile attributes](configuration.md#user-profile-attributes)); verify the user exists in the realm the journey runs in.

## Presentation issues

**The disclosure shows fallback text ("Consent is required to continue…").**
- The collection point returned no notice text. Check the Collection Point's notice configuration in OneTrust.

**Purpose lines are missing.**
- Purposes without any display text (name or description) are intentionally skipped. Configure display text for the purposes in OneTrust.

**HTML markup visible in NATIVE mode.**
- OneTrust stores rich text; the node flattens it to plain text. Residual markup indicates an unexpected response shape — check the disclosure response against the node's open questions in the repository.

**SCRIPT mode routes to `error` instead of accepting/declining.**
- The hidden callback carried no usable decision payload (script blocked, page JS failure, or tampering). Check the browser console and that the journey page is not rendering callbacks in a way that swallows hidden inputs.
- The SDK script is loaded from the tenant host (`/consent-receipt-scripts/otconsent-1.0.js`) — verify it is reachable from the user's browser.

**SCRIPT mode shows the wrong language.**
- Blank **Language Override** detects from the browser (`<html lang>` → `navigator.languages[0]` → `navigator.language`). Force a language by setting an ISO code (`en`, `fr-CA`).

## Audit questions

**No audit event on a failed accept.**
- A failed accept is audited as `ACCEPT_FAILED`. If AM's audit publisher is unavailable, events fall back to structured SLF4J logging — check both the audit activity topic and AM debug logs.

**Two audit events for one interaction.**
- Not expected — exactly one event is emitted per decision (`ACCEPTED`, `DECLINED`, or `ACCEPT_FAILED`). If you see two, check for duplicate journey paths re-entering the node.

## Still stuck?

- Search or open an issue in the [tap-onetrust repository](https://github.com/ForgeRock/tap-onetrust/issues).
