# Download & Install

## Release build (recommended)

Self-contained Windows (x64) builds are on the
[**Releases**](https://github.com/Luke-Tomasello/MangoSeal/releases/latest) page. Download the
`MangoSeal-win-x64.zip` asset, unzip it, and run `mangoseal.exe` — no .NET installation required.

> **Not code-signed.** The GitHub release build is not code-signed, so Windows SmartScreen may
> warn on first run. You can verify what you're running by building from source yourself (below).

## Build from source

You'll need the **.NET 8 SDK** (and nothing else — there are no NuGet dependencies; Argon2 is
included as source).

```powershell
git clone https://github.com/Luke-Tomasello/MangoSeal.git
cd MangoSeal
dotnet build MangoSeal.sln -c Release
```

To produce a single self-contained executable like the release:

```powershell
dotnet publish MangoSeal.csproj -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true
```

The source is cross-platform; substitute `linux-x64`, `osx-x64`, or `osx-arm64` for `win-x64`
to build for those platforms.

## Verify it works

```
mangoseal seal   "C:\path\to\a\test\folder" mypassword
mangoseal unseal "C:\path\to\a\test\folder" mypassword
```

The folder should come back exactly as it started. See [Getting Started](Getting-Started) for
the full walkthrough.
