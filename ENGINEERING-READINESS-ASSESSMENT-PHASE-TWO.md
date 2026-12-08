# Engineering Readiness Assessment — EstateFlow Phase Two

**Assessment date:** 2026-12-08
**Branch assessed:** `feature/edd-104-authorization-foundation`
**Scope:** Read-only engineering assessment. No application, test, build, CI, Docker, or governance implementation changes are authorized by this report.

## 1. Executive Summary

EstateFlow has a coherent layered .NET application and formal capability governance. The latest Phase Two increments establish domain-level concepts for identity, interaction, and authentication. EDD-104 Authorization Foundation is approved as a Product Definition, and an implementation authorization request exists; the request itself does not authorize implementation. No authorization domain implementation was found.

The assessment decision is **NOT READY to commence EDD-104 implementation**. This is an engineering readiness conclusion, not an implementation-authorization decision. Two existing test projects are absent from the solution and do not compile when run directly. One omitted test project has stale repository fakes; the other has a missing closing brace. In addition, the test projects target .NET 10 while GitHub Actions and the Docker build stage install/use .NET 9. Consequently, those workflows cannot validate all test projects as currently configured. Local solution verification performed in this workspace used .NET SDK 11.0.100 and therefore does not establish that the configured CI/Docker toolchain works.

Repository hygiene is a significant concern: the root has no `.gitignore`, 833 tracked paths are under `bin`/`obj`, and the assessed worktree contained 257 untracked files, primarily generated build outputs, plus pre-existing user changes. No files were deleted or cleaned during this assessment.

**Evidence labels:** “Verified” means directly observed in repository files, Git metadata/status, or recorded command output for this worktree. “Assessment” indicates a technical conclusion derived from that evidence. “Unknown” means available evidence does not establish the cause or intent.

## 2. Repository Architecture Assessment

- **Verified:** The repository combines an ASP.NET Core API and a Clean Architecture-style .NET solution with extensive product and engineering governance artifacts. The stated repository purpose and lifecycle are in [README.md](README.md).
- **Verified:** The source layers are Domain, Application, Infrastructure, API, and Shared. The high-level boundaries are documented in [ARCHITECTURE_OVERVIEW.md](ARCHITECTURE_OVERVIEW.md).
- **Verified:** Project references establish the following dependency direction: Domain has no project references; Application references Domain; Infrastructure references Application and Domain; API references Application and Infrastructure; Shared has no project references. This is broadly consistent with the documented boundaries.
- **Verified:** The API includes controllers, configuration, middleware, health/readiness endpoints, and Swagger registration. Infrastructure includes EF Core persistence abstractions, repositories, entity configurations, and a DbContext.
- **Verified:** The solution includes the five production projects and three test projects: Domain.Tests, Infrastructure.Tests, and Api.IntegrationTests. Application.Tests and Api.Tests exist in the repository but are not listed in the solution.
- **Verified:** Phase Two governance records EDD-101, EDD-102, and EDD-103 as completed increments. EDD-104 is currently limited to approved product definition and a request for implementation authorization.
- **Assessment:** The architecture is adequate for a bounded domain-foundation increment, but the incomplete test/CI integration and generated-file tracking undermine repeatable engineering validation.

## 3. Project and Dependency Inventory

| Project | Target framework | Direct project references / notable packages | Included in solution |
|---|---|---|---|
| `EstateFlow.Domain` | `net9.0` | No project references | Yes |
| `EstateFlow.Application` | `net9.0` | Domain | Yes |
| `EstateFlow.Infrastructure` | `net9.0` | Application, Domain; EF Core, EF Core InMemory/Relational, configuration binder, health checks (9.0.8) | Yes |
| `EstateFlow.Api` | `net9.0` | Application, Infrastructure; ASP.NET OpenAPI and EF Design/InMemory (9.0.8), Swashbuckle (8.0.0) | Yes |
| `EstateFlow.Shared` | `net9.0` | No project references | Yes |
| `EstateFlow.Domain.Tests` | `net10.0` | Domain; xUnit 2.9.2, Microsoft.NET.Test.Sdk 17.12.0, Coverlet | Yes |
| `EstateFlow.Infrastructure.Tests` | `net10.0` | Infrastructure; xUnit 2.9.2, Microsoft.NET.Test.Sdk 17.12.0 | Yes |
| `EstateFlow.Api.IntegrationTests` | `net10.0` | API; xUnit 2.9.2, Microsoft.NET.Test.Sdk 17.12.0, ASP.NET Core MVC Testing 10.0.0 | Yes |
| `EstateFlow.Application.Tests` | `net10.0` | Application; xUnit 2.9.2, Microsoft.NET.Test.Sdk 17.12.0 | No |
| `EstateFlow.Api.Tests` | `net10.0` | API; xUnit 2.9.2, Microsoft.NET.Test.Sdk 17.12.0 | No |

- **Verified:** [Directory.Build.props](Directory.Build.props) sets `TargetFramework` to `net9.0`, nullable and implicit usings, and disables package generation. Each test project explicitly sets `net10.0` in its project file, overriding that shared default.
- **Verified:** No `global.json` or `Directory.Packages.props` was found. There is no repository-wide SDK pin or central package-version management.
- **Verified:** The solution inventory is in [EstateFlow.sln](EstateFlow.sln); the project files are under `src/` and `tests/`.
- **Unknown:** The solution contains no comment or documented decision explaining why Application.Tests and Api.Tests were omitted. The omission is verified; whether deliberate or accidental is not established.
- **Assessment:** Since the application and test projects use different target frameworks, the SDK/runtime setup must explicitly support both frameworks where solution-wide restore/build/test is performed.

## 4. Test Coverage Assessment

### Recorded test results

- **Verified:** The most recent recorded `dotnet test EstateFlow.sln --verbosity minimal` run completed successfully with 84 tests: Domain 25, Infrastructure 22, and API integration 37; zero failures and zero skips.
- **Verified:** The corresponding solution build succeeded with zero warnings and zero errors.
- **Verified:** The workspace SDK reported `11.0.100` for those runs. The tests were executed through the solution, which does not include Application.Tests or Api.Tests.
- **Verified:** Direct test invocations for the two omitted projects failed during compilation, before their tests could execute.
- **Assessment:** The 84 passing tests are useful evidence for the three included test projects, but they are not sufficient evidence for all test projects or all application/API unit-test behavior. The missing projects leave application-service and API-controller unit coverage outside the normal solution/CI test command.
- **Verified:** The release-notes document claims a 75-test baseline. This differs from the 84 tests observed in the included projects and should be reconciled with the intended release/baseline evidence; the available output does not establish when or how that count was produced.

### Why the test projects are excluded

- **Verified:** `EstateFlow.sln` registers Domain.Tests, Infrastructure.Tests, and Api.IntegrationTests, but has no project entries for Application.Tests or Api.Tests.
- **Unknown:** No rationale for those exclusions was found in the solution or the reviewed governance/architecture documents.
- **Assessment:** Exclusion from the solution means `dotnet test EstateFlow.sln` will not execute either omitted project. The fact that both currently fail compilation could explain why they were not registered, but that is only a possible explanation, not a verified cause.

### Coverage sufficiency

- **Verified:** Domain, persistence, and API integration tests are present and passed in the recorded run.
- **Verified:** Application.Tests and Api.Tests have test source files but cannot currently produce test assemblies.
- **Assessment:** The passing suite does not establish adequate coverage of the complete solution. Specifically, it omits application-service unit tests and API-controller/environment-configuration unit tests; API integration tests provide some end-to-end coverage but are not a replacement for those suites.
- **Unknown:** No coverage report was found, so line/branch coverage and coverage thresholds cannot be assessed.

## 5. Compilation Failure Analysis

### `EstateFlow.Application.Tests`

- **Verified:** A direct project test invocation failed with six `CS0535` diagnostics: three fake repositories do not implement two newly required methods apiece.
- **Verified:** `CreateTenantServiceTests.FakeTenantRepository` is missing `ITenantRepository.GetByIdAsync(TenantId, CancellationToken)` and `ITenantRepository.ListAsync(CancellationToken)`.
- **Verified:** `CreateLeaseServiceTests.FakeLeaseRepository` is missing `ILeaseRepository.GetByIdAsync(LeaseId, CancellationToken)` and `ILeaseRepository.ListAsync(CancellationToken)`.
- **Verified:** `CreateOwnerServiceTests.FakeOwnerRepository` is missing `IOwnerRepository.GetByIdAsync(OwnerId, CancellationToken)` and `IOwnerRepository.ListAsync(CancellationToken)`.
- **Verified:** The corresponding repository interfaces declare those members in `src/EstateFlow.Application/Persistence/`.
- **Assessment:** These are stale test-double/interface-contract mismatches, not application production-code compiler errors. The evidence supports outdated fakes after repository interfaces were expanded. Compilation after any repair has not been verified.

### `EstateFlow.Api.Tests`

- **Verified:** A direct project test invocation reported `CS1513: } expected` in `OwnersControllerTests.cs` at line 69.
- **Verified:** The file ends after closing the nested `FakeOwnerRepository`; the outer `OwnersControllerTests` class has no closing brace.
- **Assessment:** This is a source syntax error, separate from the stale fakes in Application.Tests. The fake repository shown in this test file implements the required Owner repository methods; no interface mismatch was reported in the recorded compile attempt.
- **Unknown:** Whether further diagnostics would appear after correcting the syntax error is not known and has not been tested.

## 6. SDK and CI Compatibility Assessment

### Targeting and installed toolchains

- **Verified:** All five production projects target `net9.0`; all five test projects target `net10.0`.
- **Verified:** The workspace had .NET SDK `11.0.100` installed when the recorded build/test commands succeeded.
- **Verified:** Both GitHub Actions workflows install only .NET SDK `9.0.x`: [build-validation.yml](.github/workflows/build-validation.yml) and [release-workflow.yml](.github/workflows/release-workflow.yml).
- **Verified:** The workflows restore/build/test `EstateFlow.sln`; neither separately builds the two omitted test projects.
- **Assessment:** SDK 9 does not support targeting `net10.0`. Therefore, workflows using SDK 9 cannot successfully restore/build the solution as presently composed, which already includes three .NET 10 test projects. Independently, the workflows cannot test Application.Tests or Api.Tests because those projects are absent from the solution. The actual hosted workflow result was not queried in this assessment; this conclusion is based on the configured SDK and project target frameworks.

### Docker

- **Verified:** [Dockerfile](Dockerfile) uses `mcr.microsoft.com/dotnet/sdk:9.0` for its build stage and `mcr.microsoft.com/dotnet/aspnet:9.0` for runtime. The build stage restores the entire solution before publishing the API.
- **Assessment:** The .NET 9 runtime image is consistent with the API's `net9.0` target. The SDK 9 builder is not consistent with the solution restore that includes `net10.0` test projects; the Docker build is therefore expected to fail during solution restore unless its restore scope or SDK strategy changes.
- **Verified:** [docker-compose.yml](docker-compose.yml) configures a SQL Server service and SQL Server connection settings; [docker-compose.override.yml](docker-compose.override.yml) overrides persistence settings to InMemory.
- **Verified:** `PersistenceServiceRegistration.AddPersistence` currently configures `UseInMemoryDatabase` irrespective of the configured provider value.
- **Assessment:** Compose's base SQL Server configuration does not correspond to the current persistence registration behavior. The override masks this by selecting InMemory for the development compose configuration; a SQL Server-backed runtime is not established by the reviewed registration.
- **Verified:** The compose file contains a static SQL Server SA password. This is a committed development configuration value and should not be reused as a production secret.

### Overall workflow capability

- **Assessment:** As configured, CI and Docker cannot validate/build every project. CI omits two test projects and uses an SDK below the test projects' target framework; Docker restores a solution containing .NET 10 tests using an SDK 9 image.
- **Unknown:** No hosted GitHub Actions run was inspected, so this report does not claim a particular CI run's pass/fail status.

## 7. Repository Hygiene Assessment

- **Verified:** No root `.gitignore` was found.
- **Verified:** Git tracks **833 generated paths** under `bin` and `obj` (**663 under `bin`, 170 under `obj`**). They include compiled `.dll`, `.exe`, and `.pdb` files, NuGet restore assets, generated source/configuration, caches, and static-web-assets outputs.
- **Verified:** At assessment time, the worktree had **745 changed/untracked status entries**, including **257 untracked files**, primarily generated binaries and localized resources under build-output directories. Tracked generated files were also modified.
- **Verified:** The non-generated user change `RELEASE_NOTES_v1.0.md` was already modified. No staged changes were present before this assessment document was created.
- **Verified:** No `TestResults` directory, `.trx` file, or conventional coverage report such as `coverage.cobertura.xml` was found. Coverage-support mapping files exist under build-output directories, but they are not coverage result reports.
- **Assessment:** Generated files being tracked and the lack of ignore rules create noisy diffs, large/unreviewable changes, and a risk of accidentally committing machine-specific outputs. The high untracked count also makes it important to stage only explicitly intended paths.
- **Unknown:** The source and ownership of all existing worktree changes are not established. They have been preserved and are not part of this assessment change.
- **Verified scope constraint:** No cleanup, deletion, or modification of those pre-existing paths was performed as part of this assessment. Only the assessment report is intended to be staged.

## 8. Engineering Risks

| Risk | Evidence and assessment |
|---|---|
| EDD-104 work begins without authorization | **Verified:** EDD-104 has an approved Product Definition and a request document that explicitly says it does not grant authorization. **Assessment:** Any implementation before a separate Product Owner decision would cross the stated governance boundary. |
| Validation gives a false sense of completeness | **Verified:** 84 included tests pass, while two test projects are omitted and fail compilation directly. **Assessment:** Solution test success is not a full test-suite pass. |
| CI/Docker toolchain cannot process all targets | **Verified:** Projects target net9/net10 while workflows and Docker builder use SDK9. **Assessment:** Automated verification is not currently aligned with target frameworks. |
| Generated artifacts obscure meaningful changes | **Verified:** 833 generated paths are tracked; 257 untracked files and many modified generated outputs were present; no root ignore file exists. **Assessment:** Accidental artifact commits and review noise are likely. |
| SQL Server compose configuration is misleading | **Verified:** SQL Server settings exist in compose, but registration configures EF InMemory. **Assessment:** Compose does not demonstrate a SQL Server-backed application as written. |
| Development credential may be reused incorrectly | **Verified:** A fixed SA password is in compose configuration. **Assessment:** It must not be treated as a deployable secret or copied into production environments. |
| Documentation and verification counts diverge | **Verified:** Release notes state 75 tests; observed included suite run totals 84. **Unknown:** Which number is authoritative for the stated release baseline. |

## 9. Recommended Remediation Activities

The following are recommendations only; none were performed by this assessment.

1. **Keep EDD-104 implementation blocked pending a separate authorization decision.** Record the Product Owner's decision as a distinct governance artifact; this assessment does not supply or imply it.
2. **Restore test-project integrity.** Update the three stale Application.Tests fakes to satisfy the current repository interfaces, and close the `OwnersControllerTests` outer class. Then build and run each project directly to identify any subsequent diagnostics.
3. **Make the test inventory authoritative.** Decide whether both omitted test projects belong in `EstateFlow.sln`; if so, add them only after they compile. Ensure the standard CI command covers every maintained test project.
4. **Select and document one supported framework/toolchain strategy.** Align SDK setup in both workflows and the Docker builder with every targeted framework, or align project target frameworks with the chosen SDK. Ensure production runtime and application target remain compatible.
5. **Validate CI and container paths after alignment.** Run restore/build/test through the same commands and SDK versions used by hosted CI; separately build the Docker image. Confirm release packaging uses the intended built API output.
6. **Normalize repository hygiene in a separate, reviewed change.** Add suitable ignore rules and review the tracked `bin`/`obj` files for removal from version control. Preserve potentially intentional artifacts until their ownership and purpose are confirmed; do not bulk-delete without review.
7. **Reconcile persistence configuration.** Decide whether the supported local compose runtime is InMemory or SQL Server, then make compose configuration and DI provider selection agree. Keep credentials external to source-controlled deployment configuration.
8. **Reconcile test/release evidence.** Establish which test count belongs to v1.0 and Phase Two, and ensure the documentation matches reproducible test results.
9. **Establish reproducible build metadata.** Consider pinning or otherwise documenting the SDK used locally and in CI after the target-framework strategy is agreed.
10. **For any later EDD-104 implementation, remain within the requested domain-only boundary.** Defer runtime enforcement, API/UI authorization, policy engines, role/permission persistence, and framework-specific security behavior unless separately approved.

## 10. Impact on EDD-104

- **Verified:** EDD-104 defines the business meaning of authorization, including permissions, roles, and access decisions. It excludes implementation details such as RBAC mechanisms, persistence, policy engines, JWT/OAuth, and API/UI authorization.
- **Verified:** The implementation authorization request asks only for a minimal domain-level representation and explicitly says the request does not itself authorize implementation.
- **Verified:** No authorization domain source files or tests were found in `src/` or `tests/`; the API's existing `UseAuthorization` middleware call is not an EDD-104 domain implementation.
- **Assessment:** The current codebase is architecturally capable of hosting a small domain concept, but project-level engineering readiness is not met because automated verification omits/fails projects and toolchain configuration is inconsistent.
- **Governance boundary:** This assessment neither grants implementation authorization nor recommends proceeding before the separate authorization decision. It does not change EDD-104 scope, the v1.0 baseline, or any release/baseline status.

## 11. Engineering Readiness Decision

**Decision: NOT READY to commence EDD-104 implementation.**

Basis:

- The application and integration tests included in the solution pass under the currently installed SDK 11.0.100, but the evidence covers only 84 tests in three test projects.
- Two existing test projects are not in the solution and fail direct compilation: Application.Tests due to stale repository test doubles; Api.Tests due to a missing closing brace.
- CI and the Docker builder use SDK 9 while test projects target .NET 10, preventing a consistent all-project restore/build/test path.
- Tracked and untracked generated output makes the worktree unsuitable for indiscriminate staging and obscures review.

This decision is strictly an engineering assessment. **EDD-104 implementation remains unauthorized unless and until the separate required Product Owner implementation-authorization decision is granted.** No source or configuration remediation is performed or implied by this report.
