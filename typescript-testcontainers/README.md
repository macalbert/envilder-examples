# TypeScript + Testcontainers

**Vitest · Testcontainers · LocalStack (AWS and Azure)**

```bash
npm install && npm test
```

> **Before you run:** [`envilder.json`](../envilder.json) maps `LOCALSTACK_AUTH_TOKEN` to the SSM key `/envilder/development/localstack/authToken`, so that key must hold your LocalStack token in your AWS account, and you need the [AWS CLI](https://aws.amazon.com/cli/) installed and logged in (`aws configure` or `aws sso login`). See [Store your LocalStack token](../docs/setup.md#store-your-localstack-token-once).

## What happens when you run it

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./docs/token-flow-dark.svg">
    <img src="./docs/token-flow-light.svg" width="600" alt="Flow diagram. LOCALSTACK_AUTH_TOKEN is read from SSM in your AWS account with Envilder.resolveFile(&#x27;../envilder.json&#x27;) and goes to LocalStack (emulated SSM). The same token goes to LocalStack for Azure (emulated Key Vault). Both emulators run in Docker, started by Testcontainers. aws-ssm.test.ts calls LocalStack and azure-key-vault.test.ts calls LocalStack for Azure.">
  </picture>
</p>

Three tests, two stories (see the [what the tests prove](../docs/how-it-works.md#what-the-tests-prove)):

| Test | Proves |
|------|--------|
| `Should_ActivateLicense_When_LocalStackStartsWithTokenResolvedByEnvilder` | Envilder fetched the real token and LocalStack accepted it |
| `Should_ResolveSecretFromSsm_When_MapFilePointsToIt` | Envilder resolves `envilder.test.aws.json` against SSM |
| `Should_ResolveSecretFromKeyVault_When_MapFilePointsToIt` | Envilder resolves `envilder.test.azure.json` against Key Vault |

## Read the code in this order

1. **[`emulators.setup.ts`](./emulators.setup.ts)** is the whole integration in two statements, `Envilder.resolveFile(...)` and `.withEnvironment(...)`. It is Vitest's `globalSetup`: one emulator of each kind for the whole run, shared by every test file through `provide` / `inject`.
2. **[`aws-ssm.test.ts`](./aws-ssm.test.ts)** holds the first two tests. Each test copies the map file with a unique secret path ([`mapfiles.ts`](./mapfiles.ts)) and `afterEach` deletes what it stored. In the second, look at the `Act` block: that is everything Envilder does.
3. **[`azure-key-vault.test.ts`](./azure-key-vault.test.ts)** is the same test against Key Vault. The emulator plumbing lives in [`localstack-azure.ts`](./localstack-azure.ts), so skim it. The test itself only changes the map file and the client.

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

| What | Why |
|------|-----|
| `credentials: { accessKeyId: 'test', … }` | LocalStack accepts any credentials |
| `emulatorCredential()`: `ClientSecretCredential` with `disableInstanceDiscovery`, passed to `SecretClient` | the emulator hands out tokens to a placeholder service principal (`any-app`) on its own authority host |
| `GATEWAY_LISTEN` / `LOCALSTACK_HOST` | vault URLs (`https://<vault>.vault.azure.localhost.localstack.cloud:<port>`) embed the emulator port, so the host port must match the container port |
| a vault created through the Resource Manager API | the emulator starts empty; in Azure you would already have one |
