> Documentation for Qertum **1.3.0**. [Latest documentation](/Qertum/qertum/wiki/Home) · [All versions](/Qertum/qertum/wiki/Versions)

# Local Development

Run the whole stack from source on your own machine, with every service and a Valkey container started for you by .NET Aspire. This is for trying Qertum out or developing against it. For anything that holds real certificates, use [Single Container](/Qertum/qertum/wiki/v1.3.0/Single-Container) or [Multi Container](/Qertum/qertum/wiki/v1.3.0/Multi-Container).

## Prerequisites

| Tool | Version | Why |
|---|---|---|
| [.NET SDK](https://dotnet.microsoft.com/download) | 11.0 or newer | Builds and runs everything |
| Aspire CLI | **17.0.0 or newer**, on your `PATH` | The AppHost needs it: `dotnet tool install --global aspire.cli --version 17.0.2` (an older CLI: `aspire update --self`) |
| Docker | running daemon | The AppHost starts a Valkey container |

Check them:

```bash
dotnet --version
aspire --version
docker info > /dev/null && echo docker ok
```

## Run the stack

From the root of the source tree:

```bash
dotnet run --project Qertum.AppHost/Qertum.AppHost.csproj
```

The Aspire dashboard opens and lists every service with its URL and health. Open the **webfrontend** link and follow the onboarding flow to create or import a root CA.

Development credentials are `admin` / `password`. The identity provider forces a password change before the account can do anything else.

## Build and test

```bash
dotnet build Qertum.sln
dotnet test Qertum.sln
```

The integration tests (`IT-*`) boot the whole stack and fail without a running Docker daemon. A failure with Docker stopped is not a regression; start Docker and run again.

## Use the command-line client

```bash
dotnet run --project Qertum.Cli/Qertum.Cli.csproj -- --help
```

`qca auth login` prints a code and a URL; approve in a browser and the token is cached locally. Then, for example:

```bash
qca requests create -n www.example.com -T WebServer -k ECDSA-P256
qca requests approve <id>
qca cert download-cert <id> -F pfx --pfx-password ...
qca doctor        # read-only health and configuration checks
```

Global options `--api-url`, `--identity-url`, `--token` and `--output table|json` can also be set with the environment variables `QERTUM_API_URL`, `QERTUM_IDENTITY_URL` and `QERTUM_TOKEN`.

## Reset to a clean state

Runtime data (database, CA files, key ring, secret storage, audit logs, identity store) is written beside the AppHost's build output, so it persists between runs. To start again from onboarding, stop the AppHost first (deleting a database a running service holds open leaves it broken), then remove the build output from the repository root:

```bash
find . -type d \( -name bin -o -name obj \) -prune -exec rm -rf {} +
```

The next `dotnet run --project Qertum.AppHost` rebuilds everything and starts uninitialized: CA onboarding runs again and the identity service seeds its administrator again. A service run on its own, outside the AppHost and without a connection string, keeps its data in `~/Library/Application Support/Qertum` (macOS), `~/.local/share/Qertum` (Linux) or `%LOCALAPPDATA%\Qertum` (Windows); that folder also holds the `qca` sign-in (`cli-session.json`). Remove it as well for a complete reset.

## Notes

- Development mode exposes the OpenAPI/Scalar API reference and the health endpoints. Production containers do not.
- The AppHost is for local runs only; it does not publish a deployment.
