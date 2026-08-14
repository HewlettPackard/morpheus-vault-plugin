# Morpheus HashiCorp Vault Plugin

The Morpheus HashiCorp Vault Plugin integrates Morpheus with HashiCorp Vault to enable secure secret retrieval and storage. It provides a credential provider for using Vault-managed secrets in Morpheus automation, and a Cypher module that maps Morpheus Cypher paths to Vault secret paths (supporting both KV v1 and KV v2 engines).

## Table of Contents

- [Features](#features)
- [Requirements](#requirements)
- [Repository structure](#repository-structure)
- [Building the plugin](#building-the-plugin)
- [License](#license)
- [Installing](#installing)
- [Detailed Usage Steps](#detailed-usage-steps)
- [API Endpoints](#api-endpoints)

---

## Features

### Vault Credential Provider

Use HashiCorp Vault as a credential store for Morpheus integrations and automation. Credentials are retrieved from Vault at runtime rather than stored in Morpheus.

### Vault Cypher Module

Map Morpheus Cypher key paths to Vault secret paths. Supports read, write, and delete operations on secrets in both KV v1 and KV v2 secret engines, accessible via the `vault/` Cypher prefix in Morpheus.

---

## Requirements

| Requirement | Version |
|-------------|---------|
| Morpheus | 9.0.0 or later |
| Java | 25 or later |
| Gradle | Use the included Gradle wrapper (`./gradlew`) |

Additional prerequisites:

- A running HashiCorp Vault server accessible over HTTPS from the Morpheus appliance
- A Vault token with read (and optionally write/delete) access to the target KV secret paths
- Network access from the Morpheus appliance to the Vault server on the configured port (default: 8200)

---

## Repository structure

```
src/main/groovy/com/morpheusdata/vault/
├── HashiCorpVaultPlugin.groovy             - Plugin entry point; registers providers and plugin-level settings
├── HashiCorpVaultCredentialProvider.groovy - CredentialProvider implementation; retrieves credentials from Vault at runtime
├── HashiCorpVaultCypherProvider.groovy     - CypherModuleProvider implementation; wires the Vault Cypher module
├── HashiCorpVaultCypherModule.groovy       - AbstractCypherModule implementation; read/write/delete secrets via Vault API
├── HashiCorpVaultOptionSourceProvider.groovy - UI option source data
└── util/
    ├── VaultEngineInterface.groovy          - Interface for KV engine operations
    ├── AbstractVaultEngine.groovy           - Base class; token validation and shared API calls
    ├── Kv1VaultEngine.groovy                - KV v1 engine implementation
    ├── Kv2VaultEngine.groovy                - KV v2 engine implementation
    └── HashiCorpVaultPluginUtil.groovy      - Shared utility helpers
build.gradle, gradle.properties             - Build configuration and plugin metadata
```

---

## Building the plugin

Run the following command to compile and package the plugin jar:

```bash
./gradlew clean build
```

The packaged jar will be written to `build/libs/`.

To execute tests, use the following command:

```bash
./gradlew test
```

---

## License

This project is licensed under the Apache License 2.0.

See the [LICENSE](LICENSE) file for details.

---

## Installing

1. Build the plugin (see [Building the plugin](#building-the-plugin)) or download a released jar.
2. In Morpheus, navigate to **Administration > Integrations > Plugins**.
3. Click **Add** and upload the `morpheus-vault-plugin-<version>.jar` from `build/libs/`.
4. Open the HashiCorp Vault plugin settings and configure the Vault URL, token, and KV engine version.

---

## Detailed Usage Steps

### Configuring the Plugin

1. After installing, go to **Administration > Integrations > Plugins**.
2. Open the HashiCorp Vault plugin settings.
3. Provide the Vault server URL and a Vault token with appropriate permissions.
4. Select the KV engine version (v1 or v2) matching your Vault configuration.
5. Save.

### Reading Secrets via Cypher

1. Go to **Services > Cypher > Add**.
2. Use the `vault/` mount prefix followed by the Vault secret path.
3. Morpheus retrieves the secret value from Vault at read time and makes it available in automation.

### Using Vault as a Credential Provider

1. When adding an integration that supports credentials, select **HashiCorp Vault** as the credential type.
2. Provide the Vault secret path containing the credential. Morpheus fetches the credential from Vault at runtime.

---

## API Endpoints

This plugin communicates with the **HashiCorp Vault HTTP API** at the configured Vault URL. All calls use HTTPS and are authenticated with a Vault token via the `X-Vault-Token` header.

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `{vaultUrl}/v1/auth/token/lookup-self` | GET | Validate the configured Vault token |
| `{vaultUrl}/v1/{path}` | GET | Read a secret (KV v1) |
| `{vaultUrl}/v1/{path}` | POST | Write a secret (KV v1) |
| `{vaultUrl}/v1/{path}` | DELETE | Delete a secret (KV v1) |
| `{vaultUrl}/v1/{mount}/data/{path}` | GET | Read a secret (KV v2) |
| `{vaultUrl}/v1/{mount}/data/{path}` | POST | Write a secret (KV v2) |
| `{vaultUrl}/v1/{mount}/metadata/{path}` | DELETE | Delete a secret and all versions (KV v2) |
