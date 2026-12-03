# Configuration reference

The node is configured per instance in the Journey Builder node panel. All fields below appear there with these labels.

## Connection

| Attribute (UI label) | Required | Default | Notes |
|----------------------|----------|---------|-------|
| OneTrust Collection Point ID | Yes | — | The Collection Point whose disclosure/consent content is presented. |
| OneTrust Host | Yes | — | Tenant/environment base URL, e.g. `https://acme.my.onetrust.com`. |
| Consent Receipt Host | No | *(blank)* | Base URL for consent-receipt requests. Always set this — see the note below. |
| OneTrust Client ID | Yes | — | OAuth 2.0 client-credentials client ID. |
| OneTrust Client Secret | Yes | — | OAuth 2.0 client-credentials secret. Masked in the UI and stored encrypted. |
| Connect Timeout (ms) | No | `2000` | TCP connect timeout in milliseconds. |
| Read Timeout (ms) | No | `2000` | Per-request read/response timeout in milliseconds. |

> **Note — always set Consent Receipt Host.** Consent-receipt requests are sent to this base URL; a blank value breaks every receipt request (the journey routes to `error`). In the common case set it to the same URL as the OneTrust Host — use a different host only if your tenant records receipts elsewhere.

## Credentials

The **OneTrust Client Secret** is masked in the UI, stored encrypted, and never written to shared state or logs. The OAuth access token is cached in memory and reused until shortly before expiry.

## User profile attributes

On acceptance the node writes the consent state to the authenticated user's profile using these configurable attribute names:

| Attribute (UI label) | Required | Default | Value written |
|----------------------|----------|---------|---------------|
| Consent Accepted Attribute | No | `onetrustConsentAccepted` | `true` |
| Consent Timestamp Attribute | No | `onetrustConsentTimestamp` | The UTC interaction timestamp (ISO-8601 instant, e.g. `2026-12-03T12:34:56Z`) |
| Consent Receipt ID Attribute | No | `onetrustConsentReceiptId` | The OneTrust receipt ID — omitted when the receipt response carries no ID |

All three must exist in your user schema (custom attributes are fine). A profile write-back failure routes the journey to `error` — even though the receipt was already recorded in OneTrust, the journey never proceeds as though consent fully succeeded.

## Identifier and presentation

| Attribute (UI label) | Required | Default | Notes |
|----------------------|----------|---------|-------|
| Identifier Shared-State Key | No | `username` | Shared-state key whose value maps to the OneTrust receipt `identifier`. Must be populated by an upstream node before this node runs. |
| Presentation Mode | No | `NATIVE` | `NATIVE` = native AM callbacks with server-fetched text. `SCRIPT` = inject OneTrust's collection-point JavaScript SDK so OneTrust renders the language-correct disclosure in the browser. Both modes record the receipt server-side. See [Presentation modes](presentation-modes.md). |
| Language Override | No | *(blank)* | `SCRIPT` mode only. Blank = detect the language from the browser (`<html lang>` → `navigator.languages[0]` → `navigator.language`); or set an ISO code (`en`, `fr-CA`, …) to force one. The detected/forced language is recorded on the consent receipt as the data-subject language. |

The shared-state keys the node publishes are documented in [Journey integration → Shared-state contract](journey-integration.md#shared-state-contract).
