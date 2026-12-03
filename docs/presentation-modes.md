# Presentation modes

The node's **Presentation Mode** configuration controls *how the disclosure is shown to the user*. The decision capture, receipt recording, profile write-back, and auditing are server-side and identical in both modes — the injected script never records consent itself.

## NATIVE (default)

The node fetches the disclosure over OneTrust's API and presents it through native AM callbacks:

- the notice text (OneTrust stores rich text; the node flattens it to plain text), followed by
- one line per purpose that has display text, and
- an **Accept / Decline** prompt.

A collection point whose notice text is empty is still presentable — the node substitutes a neutral fallback message.

## SCRIPT

The node still fetches the disclosure server-side, then injects a script into the journey page that renders the notice text, loads OneTrust's collection-point SDK from the tenant host, hydrates OneTrust's localized purpose labels, and returns the decision and detected language to the node through a hidden callback.

A blank, malformed, or tampered decision payload routes to **`error`** — it is never interpreted as a decline.

### Language detection and override

In `SCRIPT` mode the data-subject language is captured with the decision and recorded on the consent receipt:

| Language Override config | Behavior |
|--------------------------|----------|
| *(blank, default)* | Detect from the browser: `<html lang>` → `navigator.languages[0]` → `navigator.language`. |
| ISO code (`en`, `fr-CA`, …) | Force this language; the detected value is ignored. |

The detected/forced language is published in shared state as `onetrustConsentLanguage` and carried on the consent receipt as the data-subject language. In `NATIVE` mode no language is captured, so the receipt omits the language field.

## Choosing a mode

| Consideration | NATIVE | SCRIPT |
|---------------|--------|--------|
| Setup | Minimal — no browser dependencies | Requires the tenant's collection-point SDK to be reachable from the user's browser |
| Disclosure language | Server-fetched text as configured in OneTrust | OneTrust serves the language-correct text and localized purpose labels for the browser locale |
| Data-subject language on receipt | Not recorded | Recorded (detected or forced) |
| Failure surface | OneTrust API + identity store | Above, plus script execution and the hidden-callback payload |
| Render fidelity | Plain text (HTML flattened) | OneTrust-rendered localized labels |
