# TypeScript + Aspire

**Aspire [TypeScript AppHost](https://devblogs.microsoft.com/aspire/aspire-typescript-apphost/) · Vitest · LocalStack (AWS and Azure)**

```bash
npm install && npm test
```

Needs the [Aspire CLI](https://aspire.dev/get-started/install-cli/) 13.5+. Or run the AppHost alone with `aspire run` and watch both emulators in the Aspire dashboard.

> **Before you run:** [`envilder.json`](../envilder.json) maps `LOCALSTACK_AUTH_TOKEN` to the SSM key `/envilder/development/localstack/authToken`, so that key must hold your LocalStack token in your AWS account, and you need the [AWS CLI](https://aws.amazon.com/cli/) installed and logged in (`aws configure` or `aws sso login`). See [Store your LocalStack token](../docs/setup.md#store-your-localstack-token-once).

## What happens when you run it

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./docs/token-flow-dark.svg">
    <img src="./docs/token-flow-light.svg" width="600" alt="Flow diagram. LOCALSTACK_AUTH_TOKEN is read from SSM in your AWS account with Envilder.fromMapFile(&#x27;../envilder.json&#x27;).withContractValidation() and goes to LocalStack (localhost:4566). It also goes to LocalStack for Azure (localhost:4577). Both emulators run in the AppHost (apphost.ts). aws-ssm.test.ts calls LocalStack and azure-key-vault.test.ts calls LocalStack for Azure.">
  </picture>
</p>

There's no TypeScript `Aspire.Hosting.Testing` yet. Instead, [`aspire.setup.ts`](./aspire.setup.ts) runs `aspire run` once for the whole test run, waits until both emulators answer, and stops it at the end.

| Test | Proves |
|------|--------|
| `Should_ActivateLicense_When_AspireStartsLocalStackWithTokenResolvedByEnvilder` | Envilder fetched the real token and LocalStack accepted it |
| `Should_ResolveSecretFromSsm_When_MapFilePointsToIt` | Envilder resolves `envilder.test.aws.json` against SSM |
| `Should_ResolveSecretFromKeyVault_When_MapFilePointsToIt` | Envilder resolves `envilder.test.azure.json` against Key Vault |

## Read the code in this order

1. **[`apphost.ts`](./apphost.ts)** shows the whole integration: `Envilder.fromMapFile('../envilder.json').withContractValidation().resolve()`, then `.withEnvironment('LOCALSTACK_AUTH_TOKEN', token)`. `withContractValidation()` first checks that the token exists in SSM, without reading it, and stops the AppHost with `ContractValidationError` (naming `LOCALSTACK_AUTH_TOKEN` and its path) if it does not. That check needs `ssm:GetParameters` on top of the `ssm:GetParameter` the resolve uses. LocalStack for Azure gets the same token and a fixed port (`4577`, host and container), because vault URLs embed it.
2. **[`aws-ssm.test.ts`](./aws-ssm.test.ts)** holds the first two tests. In the second, look at the `Act` block: that is everything Envilder does.
3. **[`azure-key-vault.test.ts`](./azure-key-vault.test.ts)** is the same test against Key Vault. Only the map file and the client change.
4. **[`aspire.setup.ts`](./aspire.setup.ts)** starts and stops the AppHost. Skim it.

## The line to look at

Your app resolves a map file in one call, and Envilder builds the cloud client for you:

```typescript
const secrets = await Envilder.resolveFile('envilder.test.aws.json');
```

The tests need that client aimed at an emulator, so they build it themselves and hand it to Envilder:

```typescript
const sut = new EnvilderClient(new AwsSsmSecretProvider(ssm));
const secrets = await sut.resolveSecrets(mapFile);
```

Everything after that line is the same code your app runs.

## Emulator-only bits

You won't need these against real clouds:

| Where | What | Why |
|-------|------|-----|
| `apphost.ts` | `GATEWAY_LISTEN` / `LOCALSTACK_HOST` with the same host and container port | vault URLs embed the gateway port |
| `aws-ssm.test.ts` | `credentials: { accessKeyId: 'test', … }` | LocalStack accepts any credentials |
| `azure-key-vault.test.ts` | `ClientSecretCredential` with a `dummy` secret, then a resource group and vault created through the emulated Resource Manager | the emulator accepts any placeholder service principal and starts with no vault |
| `azure-key-vault.test.ts` | `ClientSecretCredential` with `disableInstanceDiscovery`, passed to `SecretClient` | the emulator hands out tokens to a placeholder service principal on its own authority host |

TLS verification and challenge resource verification stay enabled. The Azure emulator also needs the LocalStack token, and its image has no versioned tags yet (`latest`). See [ADR-0014](https://github.com/macalbert/envilder/blob/main/docs/adr/0014-localstack-azure-key-vault-emulator.md).

The first run generates `.modules/` and `.aspire/` (both git-ignored).
