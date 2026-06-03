# Design: Upgrade to .NET 10 LTS

**Date:** 2026-06-03  
**Issue:** [#1 — Outdated .NET version, update to latest LTS version](https://github.com/nf-t1/TodoApp/issues/1)  
**Scope:** Minimum viable upgrade (Scope A) — update only what must change for .NET 10. Third-party packages are left at current versions.

---

## Context

The project currently targets .NET 9 (STS), which reached end-of-life in May 2026. The latest LTS release is .NET 10 (released November 2025, supported until November 2028). SDK `10.0.300` is available on the development machine.

---

## Changes

### 1. `global.json`

| Property | From | To |
|----------|------|----|
| `sdk.version` | `9.0.100` | `10.0.300` |

`rollForward: latestFeature` and `allowPrerelease: true` remain unchanged.

### 2. `Directory.Build.props`

| Property | From | To |
|----------|------|----|
| `<TargetFramework>` | `net9.0` | `net10.0` |

`Nullable`, `ImplicitUsings`, and `LangVersion` remain unchanged.

### 3. `Directory.Packages.props` — package version bumps

All 15 Microsoft packages are updated to their .NET 10-aligned stable releases:

| Package | From | To |
|---------|------|----|
| `Microsoft.AspNetCore.Mvc.Testing` | `9.0.8` | `10.0.8` |
| `Microsoft.EntityFrameworkCore.InMemory` | `9.0.8` | `10.0.8` |
| `Microsoft.AspNetCore.Identity.EntityFrameworkCore` | `9.0.8` | `10.0.8` |
| `Microsoft.AspNetCore.OpenApi` | `9.0.8` | `10.0.8` |
| `Microsoft.EntityFrameworkCore.Design` | `9.0.8` | `10.0.8` |
| `Microsoft.EntityFrameworkCore.Sqlite` | `9.0.8` | `10.0.8` |
| `Microsoft.AspNetCore.Authentication.Google` | `9.0.8` | `10.0.8` |
| `Microsoft.AspNetCore.Authentication.MicrosoftAccount` | `9.0.8` | `10.0.8` |
| `Microsoft.AspNetCore.Components.WebAssembly.Server` | `9.0.8` | `10.0.8` |
| `Microsoft.AspNetCore.Components.WebAssembly` | `9.0.8` | `10.0.8` |
| `Microsoft.AspNetCore.Components.WebAssembly.DevServer` | `9.0.0` | `10.0.8` |
| `Microsoft.Extensions.Http` | `9.0.8` | `10.0.8` |
| `Microsoft.Extensions.Http.Resilience` | `9.7.0` | `10.6.0` |
| `Microsoft.Extensions.ServiceDiscovery` | `9.5.0` | `10.6.0` |
| `Microsoft.Extensions.ServiceDiscovery.Yarp` | `9.5.0` | `10.6.0` |

**Packages not changed (third-party, out of scope):**
- `Microsoft.NET.Test.Sdk`, `xunit`, `xunit.runner.visualstudio`, `coverlet.collector`
- `Microsoft.OpenApi`, `MiniValidation`, `Scalar.AspNetCore`
- `AspNet.Security.OAuth.GitHub`, `Auth0.AspNetCore.Authentication`
- `Yarp.ReverseProxy`
- All OpenTelemetry packages

---

## Branch & PR Strategy

- Branch: `feature/upgrade-to-dotnet10`
- PR references issue #1 with `Closes #1`
- CI (`dotnet build` + `dotnet test`) must pass before merge

---

## Validation

No new tests are required. The existing `Todo.Api.Tests` integration test suite covers:
- CRUD operations on todos
- User ownership enforcement
- Admin override access
- Validation error responses
- Auth/bearer token flow

All tests must be green on the feature branch before the PR is merged.

---

## No Application Code Changes Expected

This is a TFM-only bump. The packages being updated are all minor/patch releases within their respective major lines, and no breaking API changes affect this codebase.
