# Morpheus HashiCorp Vault Plugin

This plugin provides secret and credential store integration between [HashiCorp Vault](https://www.hashicorp.com/products/vault) and [Morpheus](https://morpheusdata.com). It enables Vault-backed Morpheus credentials, Vault-backed Cypher secrets, and selectable KV v1 or KV v2 secret engines from within the Morpheus platform.

## Requirements

| Component | Minimum Version |
|-----------|----------------|
| Morpheus | 9.0.0 |

## Installation

1. Download the latest `.jar` from the [Releases](https://github.com/HewlettPackard/morpheus-vault-plugin/releases) page, or [build it yourself](#building).
2. In Morpheus, navigate to **Administration → Integrations → Plugins**.
3. Click **Browse** and upload the `.jar` file.
4. The **Hashicorp Vault Credentials** credential store integration and **vault** Cypher mount will appear after the plugin loads.

## Configuration

Configure the plugin settings in Morpheus (**Administration → Integrations → Plugins**) with the default Vault connection values:

| Field | Description |
|-------|-------------|
| **HashiCorp Vault Url** | Full URL of the HashiCorp Vault server, e.g. `http://example.vault.server:8200`. |
| **HashiCorp Vault Token** | Vault token used for API authentication. |
| **Supported Engines** | Read-only list of supported secret engines exposed by the plugin. |

When adding a HashiCorp Vault credential store integration in Morpheus, the integration can override the plugin defaults:

| Field | Description |
|-------|-------------|
| **API Url** | Vault API endpoint URL. Overrides the plugin value when set. |
| **Token** | Vault token used for API authentication. Overrides the plugin value when set. |
| **HashiCorp Vault Secret Engine** | Secret engine type used for this integration. The plugin provides KV Version 1 and KV Version 2 options. |
| **Engine Mount** | Vault secret engine mount path. Defaults to `secret` for KV v1 and KV v2 when left blank. |
| **Secret Path** | Path prefix for Morpheus-managed credentials. Defaults to `morpheus-credentials/`. |

## Features

### Credential Store

The plugin registers a `CredentialProvider` named **Hashicorp Vault Credentials**. Supported operations include:

- Validate Vault connectivity and token authentication with `auth/token/lookup-self`.
- Create Morpheus credential data as Vault secrets.
- Load credential data from Vault on demand.
- Update credential data in Vault.
- Delete credential secrets from Vault.
- Use integration-level connection settings or inherit defaults from the plugin settings.

### Cypher Secrets

The plugin registers a `CypherModuleProvider` with the **vault** mount point. Supported operations include:

- Read secrets from Vault through Morpheus Cypher paths mounted under `vault`.
- Write JSON Cypher secret values to Vault.
- Delete Vault secrets through Cypher delete operations.
- Avoid persisting Vault-backed values in the Morpheus datastore on read.
- Resolve Vault URL and token from plugin settings, with Cypher config paths as a fallback.

### Secret Engine Selection

The plugin registers an `OptionSourceProvider` for Vault engine options. Supported engines include:

- **KV Version 1** — standard key/value engine paths.
- **KV Version 2** — `data/` API paths with Vault KV v2 payload wrapping.

## Building

```bash
./gradlew shadowJar
```

The plugin JAR will be written to `build/libs/`.

## License

Copyright 2024 Morpheus Data, LLC. Licensed under the [Apache License, Version 2.0](LICENSE).
