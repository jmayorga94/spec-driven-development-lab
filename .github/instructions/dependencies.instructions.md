---
applyTo: "**/*.cs"
---

# Dependency Rules

## 1. Only official libraries from well-known publishers

Only use NuGet packages published by established, well-known organizations. Acceptable sources include:

- **Microsoft** — anything under `Microsoft.*`, `System.*`, `Azure.*`
- **The .NET Foundation** — projects like `FluentValidation`, `AutoMapper`, `MediatR`, `Serilog`, `NLog`
- **Well-established OSS with large communities** — e.g. `Dapper`, `Npgsql`, `Polly`, `Bogus`, `xUnit`, `NSubstitute`, `Moq`, `Swashbuckle`

**Never introduce:**
- Packages from unknown or individual authors with no organizational backing
- Packages with fewer than 1M total downloads unless explicitly approved
- Abandoned packages (no release in 2+ years)
- Packages that duplicate functionality already available in the .NET BCL or an already-approved library

When in doubt, prefer the Microsoft-provided package over a third-party alternative.

## 2. Only LTS versions of .NET

Always target a .NET Long-Term Support (LTS) release.

- Current approved LTS: **.NET 8** and **.NET 10**
- Do NOT target Standard-Term Support (STS) releases (e.g. .NET 9)
- Do NOT target .NET Framework, .NET Core 3.x, or .NET 5/6/7
- Keep the `<TargetFramework>` in `.csproj` set to `net8.0` or `net10.0`

Check the [.NET release schedule](https://dotnet.microsoft.com/platform/support/policy) when upgrading.
