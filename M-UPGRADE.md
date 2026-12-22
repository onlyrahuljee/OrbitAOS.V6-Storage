# M-UPGRADE: OrbitAOSV6-St

## Job
- Application: OrbitAOSV6-St
- Component: OrbitAOSV6-St
- Stack: .NET
- Build tool: MSBuild (dotnet build)
- Current version: 6.0
- Target version: 10.0

## Analysis summary
- totalIssues 7 (critical 1, high 5, medium 1, low 0)
- estimatedEffort 1-3 hours, upgradeComplexity Simple
- deprecatedApisFound 0, breakingChanges 2, compatibilityScore 80

## Analysis issues
| id | severity | category | title | filePath | line | description | remediation |
|---|---|---|---|---|---|---|---|
| issue-1 | critical | project-configuration | TargetFramework net6.0 must move to net10.0 | OrbitAOS.V6/OrbitAOS.V6.csproj | 4 | The project targets net6.0, below the target. | Change net6.0 to net10.0, leave Nullable and ImplicitUsings as they are. |
| issue-2 | high | package-references | Microsoft.AspNetCore.Diagnostics.EntityFrameworkCore 6.0.19 clashes with net10.0 | OrbitAOS.V6/OrbitAOS.V6.csproj | 11 | 6.0.19 depends on 6.0 assemblies; NU1605 on net10.0. | Move to the newest 10.0.x, same as the other EF Core packages. |
| issue-3 | high | package-references | Microsoft.AspNetCore.Identity.EntityFrameworkCore 6.0.19 clashes with net10.0 | OrbitAOS.V6/OrbitAOS.V6.csproj | 12 | Pulls EF Core 6 / ASP.NET Core 6 dependencies; restore downgrade error. | Move to the newest 10.0.x. |
| issue-4 | high | package-references | Microsoft.AspNetCore.Identity.UI 6.0.19 clashes with net10.0 | OrbitAOS.V6/OrbitAOS.V6.csproj | 13 | Depends on ASP.NET Core 6 assemblies; restore downgrade error. | Move to the newest 10.0.x. |
| issue-5 | high | package-references | Microsoft.EntityFrameworkCore.SqlServer 6.0.19 clashes with net10.0 | OrbitAOS.V6/OrbitAOS.V6.csproj | 14 | EF Core 6 SqlServer conflicts with 10.0 packages. | Move to the newest 10.0.x, same as all EF Core packages. |
| issue-6 | high | package-references | Microsoft.EntityFrameworkCore.Tools 6.0.19 does not match EF Core 10 | OrbitAOS.V6/OrbitAOS.V6.csproj | 15 | Old EF Core line clashes with 10.0 packages. | Move to the same 10.0.x. |
| issue-7 | medium | breaking-change | SQL Server connection string without Encrypt fails on untrusted certificate in EF Core 7+ | OrbitAOS.V6/appsettings.json | 3 | EF Core 7+ SqlClient encrypts by default and refuses an untrusted certificate. | Append ;Encrypt=False (or TrustServerCertificate=True) and name the choice. |

## Dependencies
- Incompatible: none listed.
- Upgradeable: none listed (the five Microsoft.AspNetCore.* / Microsoft.EntityFrameworkCore.* packages were handled as issues 2-6).
- Build-tool analysis: SDK-style project, Microsoft.NET.Sdk.Web, built with `dotnet build`; no global.json, Dockerfile or CI files.

## Transformation summary
- updatesCompleted: 3
- updatesFailed: 0
- filesModified: 3
- successRate: 100
- description: TargetFramework moved from net6.0 to net10.0, the five ASP.NET Core / EF Core packages moved from 6.0.19 to 10.0.16, and `Encrypt=False` added to the SQL Server connection string to keep the old connection behaviour.

## Changes made
1. **TargetFramework net6.0 to net10.0** - OrbitAOS.V6/OrbitAOS.V6.csproj (Line 5), Critical, project-configuration, issue-1. Impact: the project builds and runs on .NET 10. Original: `<TargetFramework>net6.0</TargetFramework>`; fixed: `<TargetFramework>net10.0</TargetFramework>`.
2. **ASP.NET Core and EF Core packages 6.0.19 to 10.0.16** - OrbitAOS.V6/OrbitAOS.V6.csproj (Lines 11-15), High, package-references, issues 2-6. Impact: restore succeeds with no downgrade errors and all packages are on one 10.0.x. Original: `Version="6.0.19"`; fixed: `Version="10.0.16"`.
3. **Encrypt=False in DefaultConnection** - OrbitAOS.V6/appsettings.json (Line 3), Medium, breaking-change, issue-7. Impact: keeps the pre-EF Core 7 connection behaviour with LocalDB. Original: `...;MultipleActiveResultSets=true`; fixed: `...;MultipleActiveResultSets=true;Encrypt=False`.

## Changes not made
None.

## Files changed
- OrbitAOS.V6/OrbitAOS.V6.csproj
- OrbitAOS.V6/appsettings.json
- M-UPGRADE.md

## Build, tests and target
- `dotnet build OrbitAOS.V6.sln` compiled with 0 warnings and 0 errors. Nothing was left out.
- The solution has no test project, so no tests were run.
- check_target: the one project file is on net10.0.
- Not run here: the application was not started and no database connection was tested (no LocalDB on this machine).
- bin/ and obj/ made by the build were removed.

## After the upgrade
- Connection string: `Encrypt=False` was chosen to keep the old behaviour. For a production server with a trusted certificate, use encryption instead (remove it, or use `TrustServerCertificate=True` for a certificate the host does not trust).
- Test the database connection and the Identity pages against the real database.
- Nullable and ImplicitUsings stay as they were; no code changes were needed.
