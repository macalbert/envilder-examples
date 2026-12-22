# Envilder Examples

**Clone a project, run it, and let it fetch its own secrets. No `.env` file to ask for, copy or leak.**

This repo shows how, with small projects you can run in **.NET**, **Python** and **TypeScript**.

## Why this repo exists

Almost every project needs a few secrets to run: a database password, an API key, a license token. They usually travel in a `.env` file that someone sends you, that goes stale, and that every tool on your machine can read.

[Envilder](https://envilder.com) is a free, open source tool that replaces that file with one you can commit. It says **where** each secret lives, never what it is:

```json
{
  "LOCALSTACK_AUTH_TOKEN": "/envilder/development/localstack/authToken"
}
```

The values stay in your own **AWS SSM** or **Azure Key Vault**. Envilder reads them when your code starts and hands them over in memory:

```typescript
const secrets = await Envilder.resolveFile('envilder.json');
```

| | With a shared `.env` | With Envilder |
|---|---|---|
| **A new developer joins** | asks around for the file | clones the repo and signs in to the cloud |
| **A secret changes** | everyone updates their copy | change it once; the next run picks it up |
| **A secret is missing** | the app breaks somewhere later | with validation on, it stops at startup and names the secret |
| **What is in Git** | nothing, or a leak | names and paths, reviewed like code |

Don't take our word for it: the examples are real projects, and their tests pass only if the secret arrived.

## Try it now: no cloud account, no Docker

With [Node.js](https://nodejs.org/) 24 or newer:

```bash
git clone https://github.com/macalbert/envilder-examples.git
cd envilder-examples/typescript-custom-provider
npm install && npm test
```

Three tests pass. They create a small encrypted vault in a temporary folder, let Envilder load two secrets from it, and check that a missing secret fails at startup, by name. [See how it works](./typescript-custom-provider/README.md), or run the same example in [Python](./python-custom-provider/README.md) or [.NET](./dotnet-custom-provider/README.md).

## Find your example

Pick what you want to do. Each link opens a guide with the command to run and the order to read the code in.

| I want to... | Guide | You need |
|---|---|---|
| **See Envilder work**, or plug in my own secret store | [TypeScript](./typescript-custom-provider/README.md) · [Python](./python-custom-provider/README.md) · [.NET](./dotnet-custom-provider/README.md) | only the language's tools |
| **Run any command with its secrets**, without touching my code | [Command line](./cli/README.md) | AWS or Azure, Docker, LocalStack token |
| **Give my integration tests their secrets** (Testcontainers) | [TypeScript](./typescript-testcontainers/README.md) · [Python](./python-testcontainers/README.md) · [.NET](./dotnet-testcontainers/README.md) | AWS or Azure, Docker, LocalStack token |
| **Start my whole local stack with its secrets** (Aspire) | [TypeScript](./typescript-aspire/README.md) · [.NET](./dotnet-aspire/README.md) | AWS or Azure, Docker, LocalStack token |
| **Work with an AI coding agent** without pasting secrets into the chat or a file | [.NET API built with an agent](./ai-agent-dotnet/README.md) | .NET for the unit tests; AWS, Docker and a LocalStack token for the rest |

Not sure? Start with the first row, then the command line.

## What it looks like with a real secret

[LocalStack](https://localstack.cloud) runs a copy of AWS on your machine for testing, and it won't start without a private token. That makes it a good test: if Envilder doesn't deliver the token, nothing runs.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./docs/token-to-container-dark.svg">
    <img src="./docs/token-to-container-light.svg" width="600" alt="Flow diagram. envilder.json, which maps LOCALSTACK_AUTH_TOKEN to /envilder/…/authToken, tells Envilder which secret to get. The real AWS SSM gives Envilder the token. Envilder passes it to LocalStack as an environment variable, in memory. LocalStack answers the test with is_license_activated: true.">
  </picture>
</p>

In your tests, that is the whole integration:

```typescript
const env = await Envilder.resolveFile('envilder.json');

const localstack = await new LocalstackContainer('localstack/localstack:stable')
  .withEnvironment(Object.fromEntries(env))
  .start();
```

Or use no code at all. Once the token is [stored in your cloud](./docs/setup.md#store-your-localstack-token-once), this runs from the repo root:

```bash
npx envilder exec docker run --rm --env LOCALSTACK_AUTH_TOKEN localstack/localstack:stable
```

## Go deeper

| Page | What you'll find |
|---|---|
| [Set up and run the examples](./docs/setup.md) | tools to install, how to store the LocalStack token in AWS or Azure, every run command |
| [How the examples work](./docs/how-it-works.md) | what the tests prove, validation at startup, custom providers, map files, emulators |
| [Maintain this repo](./docs/maintaining.md) | how CI protects the token, how to update dependencies |

Articles: [LocalStack in Testcontainers without a `.env` file](https://dev.to/macalbert/localstack-integration-tests-without-env-files-b75) · [Python secrets from AWS SSM](https://dev.to/macalbert/stop-passing-around-env-files-python-secrets-from-aws-ssm-31cn)

## Use it in your project

Go to **[Envilder on GitHub](https://github.com/macalbert/envilder)** or read the **[docs](https://envilder.com/docs/)**. If these examples helped, a star there helps other people find it.
