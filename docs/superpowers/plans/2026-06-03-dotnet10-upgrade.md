# .NET 10 LTS Upgrade Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Upgrade the TodoApp solution from .NET 9 (STS, EOL May 2026) to .NET 10 LTS by updating the SDK pin, target framework moniker, and all `9.0.x` Microsoft NuGet packages.

**Architecture:** Three configuration files change — `global.json` (SDK version), `Directory.Build.props` (TFM), and `Directory.Packages.props` (15 package versions). No application code changes are expected. The existing integration test suite in `Todo.Api.Tests` is the validation gate.

**Tech Stack:** .NET 10 SDK (`10.0.300`), ASP.NET Core 10, EF Core 10, xunit (unchanged)

**Spec:** `docs/superpowers/specs/2026-06-03-dotnet10-upgrade-design.md`

---

## File Map

| File | Change |
|------|--------|
| `global.json` | SDK version `9.0.100` → `10.0.300` |
| `Directory.Build.props` | `<TargetFramework>net9.0</TargetFramework>` → `net10.0` |
| `Directory.Packages.props` | 15 `Microsoft.*` package version bumps |

---

### Task 1: Create the feature branch

- [ ] **Step 1: Create and switch to feature branch**

```bash
cd <repo-root>
git checkout -b feature/upgrade-to-dotnet10
```

Expected output:
```
Switched to a new branch 'feature/upgrade-to-dotnet10'
```

---

### Task 2: Update `global.json`

**Files:**
- Modify: `global.json`

- [ ] **Step 1: Update SDK version**

Replace the entire file content with:

```json
{
  "sdk": {
    "version": "10.0.300",
    "rollForward": "latestFeature",
    "allowPrerelease": true
  }
}
```

- [ ] **Step 2: Verify SDK resolves**

```bash
dotnet --version
```

Expected output: `10.0.300` (or a later `10.0.x` if a newer patch is installed).

- [ ] **Step 3: Commit**

```bash
git add global.json
git commit -m "chore: pin SDK to .NET 10.0.300"
```

---

### Task 3: Update target framework

**Files:**
- Modify: `Directory.Build.props`

- [ ] **Step 1: Change TFM from net9.0 to net10.0**

Replace `<TargetFramework>net9.0</TargetFramework>` with:

```xml
<TargetFramework>net10.0</TargetFramework>
```

Full file after change:

```xml
<?xml version="1.0" encoding="utf-8"?>
<Project>
  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <LangVersion>preview</LangVersion>
  </PropertyGroup>
</Project>
```

- [ ] **Step 2: Commit**

```bash
git add Directory.Build.props
git commit -m "chore: target net10.0"
```

---

### Task 4: Update Microsoft package versions

**Files:**
- Modify: `Directory.Packages.props`

- [ ] **Step 1: Apply all package version bumps**

Replace the contents of `Directory.Packages.props` with the following (only the `Version` attributes change for the 15 Microsoft packages; all other packages are left untouched):

```xml
<Project>
  <PropertyGroup>
    <ManagePackageVersionsCentrally>true</ManagePackageVersionsCentrally>
  </PropertyGroup>
  <ItemGroup>
    <PackageVersion Include="Microsoft.AspNetCore.Mvc.Testing" Version="10.0.8" />
    <PackageVersion Include="Microsoft.EntityFrameworkCore.InMemory" Version="10.0.8" />
    <PackageVersion Include="Microsoft.NET.Test.Sdk" Version="17.14.1" />
    <PackageVersion Include="xunit" Version="2.9.3" />
    <PackageVersion Include="xunit.runner.visualstudio" Version="3.1.3" />
    <PackageVersion Include="coverlet.collector" Version="6.0.4" />
  </ItemGroup>
  <ItemGroup>
    <PackageVersion Include="Microsoft.AspNetCore.Identity.EntityFrameworkCore" Version="10.0.8" />
    <PackageVersion Include="Microsoft.AspNetCore.OpenApi" Version="10.0.8" />
    <PackageVersion Include="Microsoft.EntityFrameworkCore.Design" Version="10.0.8" />
    <PackageVersion Include="Microsoft.EntityFrameworkCore.Sqlite" Version="10.0.8" />
    <PackageVersion Include="Microsoft.OpenApi" Version="1.6.22" />
    <PackageVersion Include="MiniValidation" Version="0.9.2" />
    <PackageVersion Include="AspNet.Security.OAuth.GitHub" Version="9.4.0" />
    <PackageVersion Include="Auth0.AspNetCore.Authentication" Version="1.5.0" />
    <PackageVersion Include="Microsoft.AspNetCore.Authentication.Google" Version="10.0.8" />
    <PackageVersion Include="Microsoft.AspNetCore.Authentication.MicrosoftAccount" Version="10.0.8" />
    <PackageVersion Include="Microsoft.AspNetCore.Components.WebAssembly.Server" Version="10.0.8" />
    <PackageVersion Include="Yarp.ReverseProxy" Version="2.3.0" />
    <PackageVersion Include="Microsoft.AspNetCore.Components.WebAssembly" Version="10.0.8" />
    <PackageVersion Include="Microsoft.AspNetCore.Components.WebAssembly.DevServer" Version="10.0.8" />
    <PackageVersion Include="Microsoft.Extensions.Http" Version="10.0.8" />
    <PackageVersion Include="Microsoft.Extensions.Http.Resilience" Version="10.6.0" />
    <PackageVersion Include="Microsoft.Extensions.ServiceDiscovery" Version="10.6.0" />
    <PackageVersion Include="Microsoft.Extensions.ServiceDiscovery.Yarp" Version="10.6.0" />

    <PackageVersion Include="Scalar.AspNetCore" Version="2.6.8" />
  </ItemGroup>
  <!-- OpenTelemetry -->
  <ItemGroup>
    <PackageVersion Include="OpenTelemetry.Exporter.OpenTelemetryProtocol" Version="1.12.0" />
    <PackageVersion Include="OpenTelemetry.Extensions.Hosting" Version="1.12.0" />
    <PackageVersion Include="OpenTelemetry.Instrumentation.AspNetCore" Version="1.12.0" />
    <PackageVersion Include="OpenTelemetry.Instrumentation.Http" Version="1.12.0" />
    <PackageVersion Include="OpenTelemetry.Instrumentation.Runtime" Version="1.12.0" />
  </ItemGroup>
</Project>
```

- [ ] **Step 2: Commit**

```bash
git add Directory.Packages.props
git commit -m "chore: bump Microsoft packages to .NET 10 versions"
```

---

### Task 5: Restore and build

- [ ] **Step 1: Restore NuGet packages**

```bash
dotnet restore TodoApp.sln
```

Expected: No errors. If you see `NU1202` (package not compatible with net10.0), that package needs its version verified — check https://www.nuget.org for a `10.0.x` release.

- [ ] **Step 2: Build the solution**

```bash
dotnet build TodoApp.sln -c Release --no-restore
```

Expected: 
```
Build succeeded.
    0 Warning(s)
    0 Error(s)
```

If there are compile errors, fix them before proceeding. Common causes:
- A namespace or API removed/renamed in .NET 10 — check the upgrade docs at https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-10/
- A package that still needs a manual version bump

- [ ] **Step 3: Commit any code fixes** (if needed)

```bash
git add -A
git commit -m "fix: resolve .NET 10 breaking changes"
```

---

### Task 6: Run the test suite

- [ ] **Step 1: Run all tests**

```bash
dotnet test TodoApp.sln -c Release --no-build
```

Expected:
```
Passed! - Failed: 0, Passed: <N>, Skipped: 0, Total: <N>
```

- [ ] **Step 2: If any tests fail, run with verbose output to diagnose**

```bash
dotnet test Todo.Api.Tests -c Release --no-build --logger "console;verbosity=detailed"
```

Fix any failures before proceeding. Test failures here indicate a real regression caused by the upgrade.

- [ ] **Step 3: Run a single test to verify the filter works**

```bash
dotnet test Todo.Api.Tests --filter "FullyQualifiedName~GetTodos" -c Release
```

Expected: `Passed! - Failed: 0, Passed: 1`

---

### Task 7: Update issue #1 and open PR

- [ ] **Step 1: Push the feature branch**

```bash
git push -u origin feature/upgrade-to-dotnet10
```

- [ ] **Step 2: Create PR linked to issue #1**

```bash
gh pr create \
  --title "chore: upgrade to .NET 10 LTS" \
  --body "Upgrades the solution from .NET 9 (STS, EOL May 2026) to .NET 10 LTS.

## Changes
- \`global.json\`: SDK pinned to \`10.0.300\`
- \`Directory.Build.props\`: TFM changed to \`net10.0\`
- \`Directory.Packages.props\`: 15 Microsoft packages bumped to \`10.0.8\` / \`10.6.0\`

Closes #1" \
  --base main \
  --head feature/upgrade-to-dotnet10
```

- [ ] **Step 3: Verify CI passes**

```bash
gh pr checks
```

Expected: All checks pass (build + test). If CI fails, check the workflow run:

```bash
gh run list --branch feature/upgrade-to-dotnet10
gh run view <run-id> --log-failed
```
