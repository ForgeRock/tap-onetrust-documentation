# OneTrust Consent Node

The **OneTrust Consent Node** is a custom authentication node for PingOne Advanced Identity Cloud and PingAM. In a journey it presents the privacy disclosure of an admin-configured [OneTrust](https://www.onetrust.com/) Collection Point, captures the user's accept/decline decision, and records that decision in OneTrust (consent receipt), in the user profile (flag, timestamp, receipt ID), and in the audit trail.

## How it works

1. **First visit** — the node fetches the disclosure content for the configured Collection Point from OneTrust's API and presents it to the user (native callbacks, or OneTrust's collection-point script for language-correct rendering — see [Presentation modes](docs/presentation-modes.md)).
2. **Second visit** — on **accept**, the node records a consent receipt in OneTrust, writes the consent attributes to the user profile, and routes to **`accepted`**. On **decline**, nothing is recorded and the node routes to **`declined`**.

Any integration failure or missing identifier routes to **`error`** — the journey never proceeds as though consent succeeded.

## Outcomes

| Outcome | When |
|---------|------|
| `accepted` | User accepted; receipt recorded and profile written. |
| `declined` | User declined; nothing recorded. |
| `error` | Any OneTrust failure, profile write-back failure, or missing identifier. |

## Quick start

1. Get a OneTrust tenant with API access, an OAuth 2.0 client-credentials client, and a Collection Point with notice text and purposes.
2. Deploy the node JAR into your AM/AIC instance and restart — see [Installation](docs/installation.md).
3. Add the consent profile attributes to your user schema — see [Installation](docs/installation.md#user-profile-attributes).
4. Add the node to a journey after an identity-capturing node — see [Journey integration](docs/journey-integration.md).
5. Configure Collection Point ID, tenant host, and OAuth credentials — see [Configuration reference](docs/configuration.md).

## Documentation

| Document | Contents |
|----------|----------|
| [Installation](docs/installation.md) | Prerequisites, deploying the JAR, building from source, upgrading |
| [Configuration reference](docs/configuration.md) | Every configuration field and default |
| [Journey integration](docs/journey-integration.md) | Using the node in a journey and the sample journey |
| [Presentation modes](docs/presentation-modes.md) | `NATIVE` vs `SCRIPT` presentation, language handling |
| [Security and auditing](docs/security-and-auditing.md) | Credential handling and decision auditing |
| [Troubleshooting](docs/troubleshooting.md) | Common symptoms, causes, and fixes |

## Requirements

| Component | Requirement |
|-----------|-------------|
| Platform | PingAM 8.x or PingOne Advanced Identity Cloud |
| OneTrust | Active license with API access; OAuth 2.0 client; configured Collection Point |
| User schema | The three consent profile attributes must exist (custom attributes are fine) |

## License

The node source is licensed under [CDDL-1.0](https://github.com/ForgeRock/tap-onetrust/blob/main/legal/CDDL-1.0.txt) and is developed in the [tap-onetrust](https://github.com/ForgeRock/tap-onetrust) repository.
