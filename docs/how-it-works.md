# How the examples work

[← Back to the examples](../README.md) · Previous: [Set up and run the examples](./setup.md)

- [What the tests prove](#what-the-tests-prove)
- [Fail fast at startup: contract validation](#fail-fast-at-startup-contract-validation)
- [Bring your own secret store: a custom provider](#bring-your-own-secret-store-a-custom-provider)
- [The map files](#the-map-files)
- [The emulators](#the-emulators)

## What the tests prove

Every Testcontainers and Aspire example tells the same two stories (the `*-custom-provider` examples tell a different one, [below](#bring-your-own-secret-store-a-custom-provider)).

### 1. Envilder hands your containers their secrets

LocalStack refuses to start its Pro features without an auth token. Envilder fetches it from your **real** AWS account and passes it straight into the container:

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./token-to-container-dark.svg">
    <img src="./token-to-container-light.svg" width="600" alt="Flow diagram. envilder.json, which maps LOCALSTACK_AUTH_TOKEN to /envilder/…/authToken, tells Envilder which secret to get. The real AWS SSM gives Envilder the token. Envilder passes it to LocalStack as an environment variable, in memory. LocalStack answers the test with is_license_activated: true.">
  </picture>
</p>

Test: `Should_ActivateLicense_When_…StartsLocalStackWithTokenResolvedByEnvilder`. It passes only if Envilder found the real token and LocalStack accepted it.

### 2. Envilder turns a map file into environment variables

The same test, once per cloud. It copies the map file with a secret name no other test uses, stores a random value there, asks Envilder to resolve it, and checks that the value matches:

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./test-round-trip-dark.svg">
    <img src="./test-round-trip-light.svg" width="600" alt="Sequence diagram. Arrange: 1. the test puts a random value in the emulated store (LocalStack for AWS or LocalStack for Azure) at a unique path, built from envilder.test.*.json. Act: 2. the test asks Envilder to resolve envilder.test.*.json, 3. Envilder gets the secret from the store, 4. the store returns the random value, 5. Envilder returns DEMO_SECRET with the random value. Assert: 6. the test checks that DEMO_SECRET equals the random value.">
  </picture>
</p>

Tests: `Should_ResolveSecretFromSsm_When_MapFilePointsToIt` and `Should_ResolveSecretFromKeyVault_When_MapFilePointsToIt`. A fresh random value on every run means a pass can only come from what Envilder just read.

**Every test stands on its own.** Each example is its own test project and starts its own emulators: one of each kind, shared by all the tests of that project only, so they can run in parallel. No example reuses another example's containers (the Testcontainers and Aspire examples of the same language never share one). Each test stores its own uniquely named secrets in its Arrange and deletes them when it ends, so no test depends on another test's data, on the order they run in, or on what a previous run left behind.

> **The one line that differs from production.** In your app you write `Env.ResolveFileAsync("envilder.json")` and Envilder builds the cloud client for you. The tests build that client themselves, aimed at the emulator, and pass it to `EnvilderClient`. Everything after that line is the exact code your app runs.

## Fail fast at startup: contract validation

The Aspire AppHosts resolve `envilder.json` with contract validation on (SDK `1.1.0` or newer). Before reading anything, Envilder checks that the map file is valid and that every secret it declares exists, without reading any value. If the LocalStack token was never pushed, the AppHost stops with an error naming `LOCALSTACK_AUTH_TOKEN` and its path, instead of letting LocalStack exit with a license error:

```csharp
var environment = await Env.FromMapFile("envilder.json")
	.WithContractValidation()
	.ResolveAsync();
```

The same check returns a result instead of failing with `ValidateContractAsync()` (.NET), `validate_contract()` (Python) or `validateContract()` (Node.js), with one status per variable: `exists`, `missing`, `access_denied`, `authentication_failed` or `provider_error`. It needs `ssm:GetParameters` on the token (or permission to list the vault's secrets with Option B), besides the read permission the resolve already uses.

## Bring your own secret store: a custom provider

AWS SSM and Azure Key Vault are the two providers Envilder ships with, but the SDKs (1.2+) accept any provider you write. `withSecretProvider()` (`with_secret_provider()` in Python, `WithSecretProvider()` in .NET) hands the fluent builder your own instance; the map file, contract validation and injection work exactly as before:

```typescript
await Envilder.fromMapFile('envilder.vault.json')
  .withSecretProvider(new LocalVaultProvider(vaultPath, key))
  .withContractValidation()
  .inject();
```

To show it without any cloud, the `*-custom-provider` folders build a deliberately tiny "secret store": a local JSON file whose values are encrypted with AES-256-GCM, and a provider of about 40 lines that reads it. Two methods are all it takes:

| Method | Interface | What Envilder uses it for |
|--------|-----------|---------------------------|
| `getSecrets` / `get_secret` / `GetSecret` | `ISecretProvider` | Resolving the values to inject |
| `checkSecretsExist` / `check_secrets_exist` / `CheckSecretsExistAsync` | `ISecretExistenceChecker` (optional) | Contract validation: checking every key exists **without reading any value** |

The same pattern gives you an in-memory fake for your own tests: no account, no emulator, no environment variables. The local vault is a teaching prop, **not** a secret store to use for real.

## The map files

All examples share the map files at the repo root:

| File | Maps | Points at |
|------|------|-----------|
| [`envilder.json`](../envilder.json) | `LOCALSTACK_AUTH_TOKEN` | your **real** AWS SSM or Azure Key Vault ([options](./setup.md#store-your-localstack-token-once)) |
| [`envilder.test.aws.json`](../envilder.test.aws.json) | `DEMO_SECRET` → an SSM path | LocalStack's SSM |
| [`envilder.test.azure.json`](../envilder.test.azure.json) | `DEMO_SECRET` → a Key Vault secret name | LocalStack for Azure |
| [`envilder.vault.json`](../envilder.vault.json) | `DB_PASSWORD`, `API_KEY` | the local encrypted vault of the `*-custom-provider` examples |

The two `test` files only differ in `$config.provider` and in the shape of the identifier: SSM uses paths (`/a/b`), Key Vault uses names (`a-b`).

## The emulators

| Cloud | Emulator | Needs |
|-------|----------|-------|
| AWS SSM | [LocalStack](https://localstack.cloud) | an auth token (fetched by Envilder, see story 1) |
| Azure Key Vault | [LocalStack for Azure](https://docs.localstack.cloud/azure/) | the same auth token (fetched by Envilder, see story 1) |

LocalStack for Azure starts empty, so the tests create a vault through its Resource Manager API and sign in with a placeholder service principal, through a small local token endpoint. Each folder's README lists the few lines that deal with that. You won't need them against real Azure.
