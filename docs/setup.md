# Set up and run the examples

[← Back to the examples](../README.md) · Next: [How the examples work](./how-it-works.md)

The `*-custom-provider` examples need only their language's tools: skip to [Run an example](#run-an-example). The rest also need Docker and a LocalStack token stored in your own cloud, which is what this page sets up.

## What to install

Install only what the folders you want need:

| Tool | Version | Used by |
|------|---------|---------|
| [Docker](https://www.docker.com/) | any recent | all except `*-custom-provider` |
| [AWS CLI](https://aws.amazon.com/cli/), logged in | v2 | all except `*-custom-provider` (to read the LocalStack token from SSM) |
| [Node.js](https://nodejs.org/) | 24 LTS or newer (see [`.nvmrc`](../.nvmrc)) | `typescript-*` |
| [uv](https://docs.astral.sh/uv/) | any recent; it installs Python 3.14 for you | `python-*` |
| [.NET SDK](https://dotnet.microsoft.com/download) | 10.0 (see [`global.json`](../global.json)) | `dotnet-*` |
| [Aspire CLI](https://aspire.dev/get-started/install-cli/) | 13.5+ | `typescript-aspire` |

## Store your LocalStack token (once)

You need a [LocalStack auth token](https://docs.localstack.cloud/aws/getting-started/auth-token/) in your own cloud. Envilder resolves it from AWS SSM or Azure Key Vault. Pick one and push the token with one command from the repo root: a single push stores the secret **and** records the mapping in [`envilder.json`](../envilder.json), so you don't write the map file by hand.

### Option A: AWS SSM Parameter Store (default)

Needs the [AWS CLI](https://aws.amazon.com/cli/) installed and logged in (`aws configure` or `aws sso login`), so Envilder can read and write `/envilder/development/localstack/authToken`.

```bash
npx envilder --push --key=LOCALSTACK_AUTH_TOKEN --value=<your-token> --secret-path=/envilder/development/localstack/authToken
```

The committed `envilder.json` already maps `LOCALSTACK_AUTH_TOKEN` to that path, so the push leaves it as it is. Without the file, the push creates it:

```json
{
  "LOCALSTACK_AUTH_TOKEN": "/envilder/development/localstack/authToken"
}
```

Using a named AWS profile? Pass `--profile=my-profile` to the push. The push never writes the profile into the map file, so add it to `$config` once, and the tests and AppHosts use it too:

```json
{
  "$config": { "provider": "aws", "profile": "my-profile" },
  "LOCALSTACK_AUTH_TOKEN": "/envilder/development/localstack/authToken"
}
```

### Option B: Azure Key Vault

Needs an Azure login (`az login`) with permission to read and write secrets in your vault. Key Vault secret names allow only letters, digits and dashes, so the identifier is a name, not a path.

The committed `envilder.json` targets AWS, and a push to Azure won't add its mapping to a map file that points at another provider. Delete it first, then push with the provider and the vault:

```bash
rm envilder.json
npx envilder --push --provider=azure --vault-url=https://<your-vault>.vault.azure.net --key=LOCALSTACK_AUTH_TOKEN --value=<your-token> --secret-path=localstack-auth-token
```

The push creates a new `envilder.json` with the Azure `$config`:

```json
{
  "$config": {
    "provider": "azure",
    "vaultUrl": "https://<your-vault>.vault.azure.net"
  },
  "LOCALSTACK_AUTH_TOKEN": "localstack-auth-token"
}
```

### Check it

```bash
npx envilder validate
```

It confirms that `envilder.json` is valid and that the token exists, without reading or printing it (see [Check before you run](../cli/README.md#the-commands)).

Nothing else changes. The tests call `Envilder.resolveFile('envilder.json')`, the AppHosts call `Envilder.fromMapFile('envilder.json').withContractValidation()`, and the `$config` block decides where the token comes from. See [providers](https://envilder.com/#providers) and the [push docs](https://github.com/macalbert/envilder/blob/main/docs/push-command.md#map-file-update).

## Run an example

| Folder | Stack | Run it (from the folder) |
|--------|-------|--------|
| [`typescript-testcontainers/`](../typescript-testcontainers) | Vitest + Testcontainers | `npm install && npm test` |
| [`python-testcontainers/`](../python-testcontainers) | pytest + Testcontainers (uv) | `uv run pytest` |
| [`dotnet-testcontainers/`](../dotnet-testcontainers) | xUnit v3 + Testcontainers | `dotnet test` |
| [`dotnet-aspire/`](../dotnet-aspire) | Aspire AppHost + `Aspire.Hosting.Testing` | `cd AppHost.Tests && dotnet test` |
| [`typescript-aspire/`](../typescript-aspire) | Aspire [TypeScript AppHost](https://devblogs.microsoft.com/aspire/aspire-typescript-apphost/) | `npm install && npm test` * |
| [`typescript-custom-provider/`](../typescript-custom-provider) | Vitest, custom provider over a local encrypted vault (no cloud, no Docker) | `npm install && npm test` |
| [`python-custom-provider/`](../python-custom-provider) | pytest (uv), same custom provider | `uv run pytest` |
| [`dotnet-custom-provider/`](../dotnet-custom-provider) | xUnit v3, same custom provider | `dotnet test` |
| [`ai-agent-dotnet/`](../ai-agent-dotnet) | .NET 10 API, built with an AI coding agent | follow the [README](../ai-agent-dotnet/README.md) |
| [`cli/`](../cli) | `npx envilder` push, validate, pull and exec, from a computer with nothing installed | follow the [README](../cli/README.md) |

Each folder has its own README with the order to read its files in. Each folder is self-contained: there is no `package.json` at the repo root, so run the command inside the folder. The .NET examples also share a solution, so `dotnet test` from the repo root runs all of them.

Testcontainers and Aspire are alternative orchestrators; pick the folder that matches your project. (Aspire AppHosts can also orchestrate [Python](https://aspire.dev/integrations/frameworks/python/) and JavaScript apps.)

\* Needs the [Aspire CLI](https://aspire.dev) 13.5+. There's no TypeScript `Aspire.Hosting.Testing` yet, so the tests spawn `aspire run` and wait for the emulators to answer. The first run generates `.modules/` and `.aspire/` (both git-ignored).
