# Security and auditing

How the node handles credentials, what it writes where, and how consent decisions are audited.

## Credential handling

- The **OneTrust Client Secret** is masked in the UI, stored encrypted, and never written to shared state or logs.
- The **OAuth access token** is held in memory and cached until shortly before expiry. It is never written to shared state, the user profile, or logs.
- No credential or token appears in any audit event or log entry.

## What is written where

| Destination | Contents |
|-------------|----------|
| OneTrust | A consent receipt on acceptance only. No receipt on decline. |
| User profile (accept only) | The consent-accepted flag, timestamp, and receipt ID — attribute names configurable. |
| Shared state | The consent result, timestamp, purpose IDs, and (in `SCRIPT` mode) the language. Non-sensitive metadata only. |
| Audit | One event per decision (below). |

## Decision auditing

An audit event is emitted for **every** consent decision, via AM's audit service. If the audit publisher is unavailable, the recorder falls back to structured SLF4J logging so the audit trail is never lost.

| Decision | When emitted | Carries receipt reference? |
|----------|--------------|----------------------------|
| `ACCEPTED` | As soon as the OneTrust receipt is recorded (before the profile write-back) | Yes |
| `DECLINED` | On decline (native or script), no receipt created | No |
| `ACCEPT_FAILED` | When an accept could not be recorded (missing/blank identifier, OneTrust error) — the attempted acceptance is never silent | No |

Each event carries the data-subject identifier (when known), collection point ID, decision, timestamp, and — on acceptance — the OneTrust receipt reference.

## Failure semantics

Every failure routes deterministically to the node's `error` outcome — OneTrust integration failures, timeouts, identity-store failures, missing identifiers, and broken script payloads. The journey never proceeds as though consent succeeded, and no failure is silent: each is logged and, where a decision had been attempted, audited.
