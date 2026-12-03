# Journey integration

How to use the OneTrust Consent Node inside a PingAM / Advanced Identity Cloud journey.

## How the node works

The node runs as a **two-visit callback state machine**:

1. **First visit.** The node reads the data-subject identifier from shared state, fetches the disclosure content for the configured Collection Point, stashes the purpose IDs in shared state, and presents the disclosure (native callbacks in `NATIVE` mode; an injected script in `SCRIPT` mode — see [Presentation modes](presentation-modes.md)).
2. **Second visit.** On **accept**, the node records a consent receipt in OneTrust, writes the consent attributes to the user profile, publishes the result in shared state, and routes to **`accepted`**. On **decline**, no receipt and no profile write; the decision is audited and the node routes to **`declined`**.

Failure handling is deterministic: an OneTrust integration failure, an identity-store failure, a missing/blank identifier, or (in `SCRIPT` mode) a missing/malformed decision payload routes to **`error`**. The journey never proceeds as though consent succeeded.

## Before the node

Place the node **after** a node that captures the user's identity — the identifier used for the OneTrust receipt and the profile write-back is read from shared state under the configured **Identifier Shared-State Key** (default `username`). Typical upstream nodes:

- a username collector or platform username node,
- a Data Store Decision node (so an unknown user never reaches the consent step), or
- any node that sets the identifier into shared state (for example a registration or SSO node).

## After the node

The node exposes three outcomes for journey branching:

| Outcome | When | Suggested wiring |
|---------|------|------------------|
| `accepted` | User accepted; receipt recorded and profile written. | Continue the journey (Success). |
| `declined` | User declined; nothing recorded. | Per your privacy policy: fail the journey, loop back, or route to a manual-review page. |
| `error` | OneTrust failure, profile write-back failure, or missing identifier. | Fail the journey or route to a retry/diagnostic path. Never continue as if consent succeeded. |

## Sample journey

A ready-to-import sample journey is included in the node repository at [`journeys/OneTrustConsentJourney.json`](https://github.com/ForgeRock/tap-onetrust/blob/main/journeys/OneTrustConsentJourney.json).

The flow:

```
Start
  → Username Collector
  → Password Collector
  → Data Store Decision ──false──→ Failure
        │true
        ▼
  OneTrust Consent Node ──accepted──→ Success
        │  ├──declined──→ Failure
        │  └──error─────→ Failure
```

To use it:

1. Import the JSON into your realm via the Journey Builder import (AM admin console → Journeys → Import).
2. Open the **OneTrust Consent Node** instance and replace the placeholder values:
   - `REPLACE_WITH_ONETRUST_COLLECTION_POINT_ID` — your Collection Point ID,
   - `https://REPLACE_WITH_TENANT.my.onetrust.com` — your OneTrust tenant host,
   - `REPLACE_WITH_ONETRUST_RECEIPT_HOST` — set this to the same URL as your tenant host (a blank value breaks receipt requests — see [Configuration → Connection](configuration.md#connection)),
   - `REPLACE_WITH_ONETRUST_CLIENT_ID` — your OAuth client ID,
   - then set the **OneTrust Client Secret** in the node panel (secrets are not carried in the exported JSON).
3. Adjust the post-consent wiring (the sample routes `declined` and `error` to Failure) to your privacy policy.

## Shared-state contract

The node consumes and publishes shared-state keys as follows:

**Consumed**

| Key | Purpose |
|-----|---------|
| `<Identifier Shared-State Key>` (default `username`) | Mapped to the OneTrust receipt `identifier`; also used to resolve the user for the profile write-back. |

**Published**

| Key | When | Value |
|-----|------|-------|
| `onetrustConsentResult` | Every completion | `ACCEPTED` / `DECLINED` |
| `onetrustConsentTimestamp` | Accept | UTC interaction timestamp |
| `onetrustConsentLanguage` | `SCRIPT` mode, when a language was detected | Language tag |
| `onetrustConsentPurposes` | First visit | JSON array of purpose ID strings (node-internal, but safe to read) |

## Behavior notes

- **Receipts are server-side.** The consent receipt is created by the node in both presentation modes — the injected script never records consent — and a decline never creates a receipt.
- **Partial-success window.** If the profile write-back fails after the receipt was recorded, the journey routes to `error`, but the receipt and the `ACCEPTED` audit event remain — the consent was made; only the profile update failed.
