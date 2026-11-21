# Getting Started

## Requirements

- .NET 8 SDK (`global.json` rolls forward to newer SDKs)
- Windows, Linux or macOS. CI runs on Windows and Linux.

## Build and test

```sh
git clone https://github.com/mattscott/normalbake.git
cd normalbake
dotnet build
dotnet test
```

## Install the CLI as a .NET tool

NormalBake is not on NuGet yet, so install it from a local build:

```sh
dotnet pack -c Release -o artifacts
dotnet tool install --global --add-source ./artifacts NormalBake.Tool
```

## Next

- [[CLI Reference]]
- [[Library API]]
