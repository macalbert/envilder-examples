# Python + Testcontainers

**pytest · Testcontainers · uv · LocalStack · LocalStack for Azure**

```bash
uv run pytest
```

> **Before you run:** [`envilder.json`](../envilder.json) maps `LOCALSTACK_AUTH_TOKEN` to the SSM key `/envilder/development/localstack/authToken`, so that key must hold your LocalStack token in your AWS account, and you need the [AWS CLI](https://aws.amazon.com/cli/) installed and logged in (`aws configure` or `aws sso login`). See [Store your LocalStack token](../docs/setup.md#store-your-localstack-token-once).

## What happens when you run it

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./docs/token-flow-dark.svg">
    <img src="./docs/token-flow-light.svg" width="600" alt="Flow diagram. LOCALSTACK_AUTH_TOKEN is read from SSM in your AWS account with Envilder.resolve_file(&#x27;envilder.json&#x27;) and goes to LocalStack (emulated SSM). The same token goes to LocalStack for Azure (emulated Key Vault). Both emulators run in Docker, started by Testcontainers. test_aws_ssm.py calls LocalStack and test_azure_key_vault.py calls LocalStack for Azure.">
  </picture>
</p>

Three tests, two stories (see the [what the tests prove](../docs/how-it-works.md#what-the-tests-prove)):

| Test | Proves |
|------|--------|
| `Should_ActivateLicense_When_LocalStackStartsWithTokenResolvedByEnvilder` | Envilder fetched the real token and LocalStack accepted it |
| `Should_ResolveSecretFromSsm_When_MapFilePointsToIt` | Envilder resolves `envilder.test.aws.json` against SSM |
| `Should_ResolveSecretFromKeyVault_When_MapFilePointsToIt` | Envilder resolves `envilder.test.azure.json` against Key Vault |

## Read the code in this order

1. **[`conftest.py`](./conftest.py)**: the `localstack` fixture is the whole integration in two statements, `Envilder.resolve_file(...)` and `container.env.update(secrets)`. Both emulators are session fixtures: one of each for the whole run, shared by every test. The `stored_paths` and `stored_names` fixtures delete what each test stored once it ends.
2. **[`test_aws_ssm.py`](./test_aws_ssm.py)** holds the first two tests. In the second, look at the `Act` block: that is everything Envilder does. The Arrange copies the map file with a unique secret path ([`mapfiles.py`](./mapfiles.py)), so no test shares data with another.
3. **[`test_azure_key_vault.py`](./test_azure_key_vault.py)** is the same test against Key Vault. The emulator plumbing lives in [`localstack_azure.py`](./localstack_azure.py), so skim it. The test itself only changes the map file and the client.

## The line to look at

Your app resolves a map file in one call, and Envilder builds the cloud client for you:

```python
secrets = Envilder.resolve_file("envilder.test.aws.json")
```

The tests need that client aimed at an emulator, so they build it themselves and hand it to Envilder:

```python
sut = EnvilderClient(AwsSsmSecretProvider(ssm))
secrets = sut.resolve_secrets(map_file)
```

Everything after that line is the same code your app runs.

## Emulator-only bits

You won't need these against real clouds:

| What | Why |
|------|-----|
| `aws_access_key_id="test"`, … | LocalStack accepts any credentials |
| `LOCALSTACK_AUTH_TOKEN` | LocalStack for Azure needs the same token as the AWS emulator, resolved with Envilder |
| a free host port bound to the same container port, `GATEWAY_LISTEN`, `LOCALSTACK_HOST` | vault URLs embed the gateway port, so both ports must match |
| `ClientSecretCredential("any-app", "dummy")` with `disable_instance_discovery=True`, passed to `SecretClient` | the emulator accepts a placeholder service principal (all-zero tenant and subscription) on `https://azure.localhost.localstack.cloud:<port>` |
| resource group and vault created through ARM | the emulator starts empty, so the test creates the vault and uses the returned `vaultUri` |

TLS verification and Key Vault challenge resource verification stay enabled: the emulator serves a trusted certificate on `*.vault.azure.localhost.localstack.cloud`.
