# .NET + Aspire

**Aspire AppHost · `Aspire.Hosting.Testing` · xUnit v3 · LocalStack · LocalStack for Azure**

```bash
cd AppHost.Tests && dotnet test
```

Or run the AppHost alone with `dotnet run --project AppHost` and watch both emulators in the Aspire dashboard.

> **Before you run:** [`envilder.json`](../envilder.json) maps `LOCALSTACK_AUTH_TOKEN` to the SSM key `/envilder/development/localstack/authToken`, so that key must hold your LocalStack token in your AWS account, and you need the [AWS CLI](https://aws.amazon.com/cli/) installed and logged in (`aws configure` or `aws sso login`). See [Store your LocalStack token](../docs/setup.md#store-your-localstack-token-once).

## What happens when you run it

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./docs/token-flow-dark.svg">
    <img src="./docs/token-flow-light.svg" width="600" alt="Flow diagram. LOCALSTACK_AUTH_TOKEN is read from SSM in your AWS account with Env.FromMapFile(&#x27;envilder.json&#x27;).WithContractValidation() and goes to LocalStack (emulated SSM). The same token goes to LocalStack for Azure (emulated Key Vault). Both emulators run in the AppHost (Program.cs). AwsSsmTests calls LocalStack and AzureKeyVaultTests calls LocalStack for Azure.">
  </picture>
</p>

The tests boot the real AppHost once (`AspireAppFixture`, an assembly fixture), wait until both emulators are healthy, and run against them in parallel. Each test copies the map file with a unique secret name ([`TestMapFiles.cs`](./AppHost.Tests/TestMapFiles.cs)), stores its own value, and deletes it when it ends:

| Test | Proves |
|------|--------|
| `Should_ActivateLicense_When_AppHostStartsLocalStackWithTokenResolvedByEnvilder` | Envilder fetched the real token and LocalStack accepted it |
| `Should_ResolveSecretFromSsm_When_MapFilePointsToIt` | Envilder resolves `envilder.test.aws.json` against SSM |
| `Should_ResolveSecretFromKeyVault_When_MapFilePointsToIt` | Envilder resolves `envilder.test.azure.json` against Key Vault |

## Read the code in this order

1. **[`AppHost/Program.cs`](./AppHost/Program.cs)** shows the whole integration: a `foreach` over `Env.FromMapFile("envilder.json").WithContractValidation().ResolveAsync()` that calls `localstack.WithEnvironment(key, value)`. LocalStack for Azure sits next to it and gets the same token. `WithContractValidation()` first checks that the token exists in SSM, without reading it, and stops the AppHost with `ContractValidationException` (naming `LOCALSTACK_AUTH_TOKEN` and its path) if it does not, instead of starting LocalStack without a license. That check needs `ssm:GetParameters` on top of the `ssm:GetParameter` the resolve uses.
2. **[`AppHost.Tests/AwsSsmTests.cs`](./AppHost.Tests/AwsSsmTests.cs)** holds the first two tests. In the second, look at the `Act` block: that is everything Envilder does.
3. **[`AppHost.Tests/AzureKeyVaultTests.cs`](./AppHost.Tests/AzureKeyVaultTests.cs)** is the same test against Key Vault. Only the map file and the client change.
4. **[`AppHost.Tests/AspireAppFixture.cs`](./AppHost.Tests/AspireAppFixture.cs)** starts the AppHost and builds clients aimed at the emulators. Skim it.

## The line to look at

Your app resolves a map file in one call, and Envilder builds the cloud client for you:

```csharp
var secrets = await Env.ResolveFileAsync("envilder.test.aws.json");
```

The tests need that client aimed at an emulator, so they build it themselves and hand it to Envilder:

```csharp
var sut = new EnvilderClient(new AwsSsmSecretProvider(app.Ssm));
var secrets = await sut.ResolveSecretsAsync(mapFile);
```

Everything after that line is the same code your app runs.

## Emulator-only bits

You won't need these against real clouds:

| Where | What | Why |
|-------|------|-----|
| `Program.cs` | `LOCALSTACK_AUTH_TOKEN` on the Azure container | LocalStack for Azure needs the token too, like the AWS one |
| `Program.cs` | `GATEWAY_LISTEN` / `LOCALSTACK_HOST` and a free host port equal to the container port | vault URLs embed the gateway port, so both ports must match |
| `Program.cs` | `WithHttpHealthCheck("/_localstack/health", endpointName: "gateway")` | lets Aspire know when the emulator is ready |
| `AspireAppFixture` | `BasicAWSCredentials("test", "test")` | LocalStack accepts any credentials |
| `AspireAppFixture` | `ClientSecretCredential` with placeholder tenant, client and secret, passed to `SecretClient` | the emulator accepts any service principal and issues its tokens |
| `AspireAppFixture` | ARM calls creating a resource group and a vault | a real vault already exists; here the returned `vaultUri` is the vault URL |

TLS verification stays on: `*.localhost.localstack.cloud` resolves to `127.0.0.1` and is served with a valid certificate.
