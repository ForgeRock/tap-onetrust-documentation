# Installation

How to get the OneTrust Consent Node into your PingAM or PingOne Advanced Identity Cloud (AIC) tenant.

## Prerequisites

Before deploying the node, make sure you have:

- **Platform access** — a PingAM 8.x or PingOne Advanced Identity Cloud tenant.
- **OneTrust tenant** — an active OneTrust license with API access.
- **OneTrust OAuth client** — an OAuth 2.0 client-credentials client created in OneTrust (Global Settings → API Integrations). Note its **client ID** and **client secret**.
- **Collection Point** — a OneTrust Collection Point with notice text and at least one purpose configured. Note its **Collection Point ID**.
- **User schema attributes** — the three consent profile attributes (see [User profile attributes](#user-profile-attributes)) must exist in your user schema.

## Deploy the node

1. **Get the JAR.** Either:
   - Obtain the released node JAR (`onetrust-consent-node-<version>.jar`) from your Ping Identity / ForgeRock representative or internal artifact repository (CI publishes build artifacts to the ForgeRock internal repositories), or
   - Build it yourself: [`mvn package`](#building-from-source) produces `target/onetrust-consent-node-<version>.jar`.

   The JAR is self-contained — it is the only file you need to deploy.

2. **Copy the JAR into the AM/AIC classpath.** For self-managed PingAM, copy it into the web application's `WEB-INF/lib` (for example in a custom `AM.war` extension or your custom-node deployment directory). For Advanced Identity Cloud, follow your tenant's custom-node deployment process.

3. **Restart** the AM/AIC instance (or complete your deployment pipeline's restart step).

4. **Verify** — open the admin console, edit a journey, and check that **OneTrust Consent Node** appears in the node palette (under the *Marketplace* tag category).

## User profile attributes

On acceptance the node writes three attributes to the authenticated user's profile. The attribute names are configurable per node instance (see [Configuration reference](configuration.md#user-profile-attributes)); these are the defaults:

| Default attribute name | Value written |
|------------------------|---------------|
| `onetrustConsentAccepted` | `true` |
| `onetrustConsentTimestamp` | UTC timestamp of the interaction (ISO-8601 instant) |
| `onetrustConsentReceiptId` | The OneTrust receipt ID (written only when the receipt response carries an ID) |

These are tenant/schema decisions: create attributes with these names (or your own names, overridden in the node config) in your user schema — custom attributes are fine. The defaults must exist in the schema for the write-back to succeed; a profile write failure routes the journey to `error`.

> **Note** — the identifier used for the OneTrust receipt is taken from shared state (default key `username`), so an identity/username-capturing node must run earlier in the journey. See [Journey integration](journey-integration.md).

## Network endpoints

The node calls the following OneTrust API paths on the configured tenant host (all over HTTPS, authenticated with the OAuth client-credentials bearer token):

| Purpose | Path |
|---------|------|
| OAuth 2.0 token | `POST {host}/api/access/v1/oauth/token` |
| Disclosure fetch | `GET {host}/api/consentmanager/v1/collectionpoints/{id}` |
| Collection-point token (SCRIPT mode and receipt creation) | `GET {host}/api/consentmanager/v1/collectionpoints/{id}/token` |
| Consent receipt | `POST {receiptHost}/request/v1/consentreceipts` |

`{host}` is the **OneTrust Host** config value (for example `https://acme.my.onetrust.com`). The consent-receipt request is sent to the **Consent Receipt Host** — see the [configuration reference](configuration.md#connection).

## Building from source

```bash
git clone https://github.com/ForgeRock/tap-onetrust.git
cd tap-onetrust
mvn package
```

The deployable node JAR is produced at `target/onetrust-consent-node-<version>.jar`; `mvn test` runs the unit-test suite (mocked HTTP — no live OneTrust tenant needed).

Requirements: Java 11+ and Maven 3.6+.

**ForgeRock repository credentials.** The AM SDK artifacts are not on Maven Central; they are served from the authenticated ForgeRock repository, which requires ForgeRock/Ping Backstage credentials. Add a `<server>` entry to `~/.m2/settings.xml` whose `<id>` is `forgerock-internal-releases`:

```xml
<settings>
  <servers>
    <server>
      <id>forgerock-internal-releases</id>
      <username>YOUR_BACKSTAGE_USERNAME</username>
      <password>YOUR_BACKSTAGE_PASSWORD</password>
    </server>
  </servers>
</settings>
```

**AM SDK version.** The SDK version is controlled by the `am.version` property in the root `pom.xml` (default `8.0.1`). Override per build with `-Dam.version=<version>` if your AM build is different.

## Upgrading

Replace the JAR with the new version and restart. Verify existing node instances still show their configuration in Journey Builder.
