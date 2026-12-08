# EstateFlow Repository Hygiene Remediation Plan

**Prepared:** 2026-12-08
**Branch reviewed:** `feature/edd-104-authorization-foundation`
**Status:** Historical remediation proposal with execution record in Section 11. The approved preparation and index-only untracking have since been completed. No commit or push has occurred.

## 1. Purpose and Boundaries

This plan originally described a safe, separately authorized way to stop tracking generated .NET build outputs while preserving source, legitimate repository assets, and the existing local edit to `RELEASE_NOTES_v1.0.md`.

**Historical governance note:** At proposal time, this document requested Product Owner review only and did not authorize cleanup. A separate Product Owner authorization later approved the `.gitignore` preparation and index-only untracking recorded in Section 11. No generated files were physically deleted. No EDD-104 implementation is authorized.

## 2. Pre-Remediation Repository Snapshot

- **Verified at the pre-remediation snapshot:** Branch was `feature/edd-104-authorization-foundation`, at commit `842121eb1f073e9ae43646d9c24cb87d6e2762a7`, synchronized with `origin/feature/edd-104-authorization-foundation`.
- **Verified:** The Git index contains the repository's tracked files, including 833 tracked entries under `bin/` and `obj/`. There are no staged changes: `git diff --cached --name-only` returns no paths. An empty staged diff does not mean the index itself is empty.
- **Verified:** The worktree has 746 changed/untracked entries: 487 modified tracked generated files, 258 untracked files (257 generated outputs and this plan), and the modified `RELEASE_NOTES_v1.0.md`.
- **Verified:** `RELEASE_NOTES_v1.0.md` SHA-256 at assessment time is `044F758010F0F238018BE83C6974BBBC864DA4F2F8990EAD146A66D3FD4D9C41`.
- **Verified at the pre-remediation snapshot:** There was no root or nested `.gitignore` in the repository.
- **Verified:** There are 833 tracked files under `bin/` and `obj/`: 663 under `bin/` and 170 under `obj/`.
- **Verified:** There are 172 tracked source/test files outside `bin/` and `obj/`. They are not candidates for this generated-output untracking change.

The status and hash above are the original pre-remediation snapshot, not the current repository status. The separately authorized execution and its final status are recorded in Section 11. All 487 modified tracked generated files, all 257 pre-existing untracked generated files, the existing release-notes edit, and every other pre-existing worktree change were protected during that execution.

## 3. Why Generated Files Are Tracked

- **Verified:** Representative API output and restore files, including `src/EstateFlow.Api/bin/Debug/net9.0/EstateFlow.Api.deps.json` and `src/EstateFlow.Api/obj/project.assets.json`, were added in commit `c650e32` (“S02: Establish technical foundation”).
- **Verified:** Test outputs were subsequently added in implementation commits, including `tests/EstateFlow.Api.IntegrationTests/bin/Debug/net10.0/testhost.dll` in `fd2093e` and `tests/EstateFlow.Domain.Tests/bin/Debug/net10.0/EstateFlow.Domain.Tests.deps.json` in `08818fe`.
- **Verified at the pre-remediation snapshot:** No root ignore file or ignore-file history was found. Consequently, generated paths could be added and remained tracked.
- **Assessment:** The likely mechanism is that build/restore outputs were present when project changes were committed and were included in those commits. The history proves when representative files entered version control, but does not establish the original committer's intent.
- **Unknown:** Whether any generated output was intentionally retained as a release artifact. The current tracked contents appear to be ordinary local `bin`/`obj` output, not a governed release package.

## 4. Generated Paths and Recommended Exclusions

### Tracked generated directories at the pre-remediation snapshot

At the pre-remediation snapshot, all tracked `bin`/`obj` paths fell under these project directories:

| Exact directory prefix | Tracked files |
|---|---:|
| `src/EstateFlow.Api/bin/` | 27 |
| `src/EstateFlow.Api/obj/` | 30 |
| `src/EstateFlow.Application/bin/` | 5 |
| `src/EstateFlow.Application/obj/` | 20 |
| `src/EstateFlow.Domain/bin/` | 3 |
| `src/EstateFlow.Domain/obj/` | 18 |
| `src/EstateFlow.Infrastructure/bin/` | 7 |
| `src/EstateFlow.Infrastructure/obj/` | 20 |
| `src/EstateFlow.Shared/bin/` | 3 |
| `src/EstateFlow.Shared/obj/` | 18 |
| `tests/EstateFlow.Api.IntegrationTests/bin/` | 419 |
| `tests/EstateFlow.Api.IntegrationTests/obj/` | 22 |
| `tests/EstateFlow.Domain.Tests/bin/` | 91 |
| `tests/EstateFlow.Domain.Tests/obj/` | 21 |
| `tests/EstateFlow.Infrastructure.Tests/bin/` | 108 |
| `tests/EstateFlow.Infrastructure.Tests/obj/` | 21 |

Application.Tests and Api.Tests also have local generated output, but no tracked `bin`/`obj` files in those project directories were found. Ignore rules should cover them as well as future projects.

### Original proposed `.gitignore` rules

The original proposal recommended the following **scoped** patterns. The Product Owner approved them, and they were added to the root `.gitignore` exactly as shown. Their validation and execution are recorded in Section 11.

```gitignore
/src/**/[Bb]in/
/src/**/[Oo]bj/
/tests/**/[Bb]in/
/tests/**/[Oo]bj/
/TestResults/
/tests/**/TestResults/
/coverage/
/tests/**/coverage/
/*.coverage
/tests/**/*.coverage
/*.coveragexml
/tests/**/*.coveragexml
/*.trx
/tests/**/*.trx
```

| Exact pattern | Scope and purpose |
|---|---|
| `/src/**/[Bb]in/` | Ignores directories named `bin` or `Bin` under `src/`, at any depth, for compiled application output. It does not match `docs/`, `.github/`, repository-root assets, or paths outside `src/`. |
| `/src/**/[Oo]bj/` | Ignores directories named `obj` or `Obj` under `src/`, at any depth, for intermediate compiler and restore output. |
| `/tests/**/[Bb]in/` | Ignores `bin`/`Bin` output directories under `tests/`, including test assemblies and copied dependencies. |
| `/tests/**/[Oo]bj/` | Ignores `obj`/`Obj` intermediate output directories under `tests/`. |
| `/TestResults/` | Ignores a `TestResults` directory at the repository root for test-runner output. |
| `/tests/**/TestResults/` | Ignores test-result directories below test projects only. It does not match an unrelated directory of that name under documentation or workflows. |
| `/coverage/` | Ignores a repository-root coverage-output directory. |
| `/tests/**/coverage/` | Ignores coverage-output directories below test projects only. |
| `/*.coverage` | Ignores root-level files with the `.coverage` extension. The leading slash restricts this file pattern to the repository root. |
| `/tests/**/*.coverage` | Ignores `.coverage` result files anywhere below `tests/`, including custom test-result locations. |
| `/*.coveragexml` | Ignores root-level coverage XML result files only. |
| `/tests/**/*.coveragexml` | Ignores coverage XML result files below `tests/` only. |
| `/*.trx` | Ignores root-level Visual Studio Test Results (`.trx`) files only. |
| `/tests/**/*.trx` | Ignores `.trx` test-result files below `tests/` only. |

#### Demonstration against repository assets

The rules target generated-output path components inside `src/` and `tests/`, or test/coverage report names at the repository root and below `tests/`. The tracked-file inventory confirms the current generated files are under the project `bin/` and `obj/` directories listed above. No current `TestResults/`, `coverage/`, `.coverage`, `.coveragexml`, or `.trx` outputs were found outside generated directories.

Examples expected to match:

- `src/EstateFlow.Api/bin/Debug/net9.0/EstateFlow.Api.dll`
- `src/EstateFlow.Api/obj/project.assets.json`
- `tests/EstateFlow.Api.IntegrationTests/bin/Debug/net10.0/EstateFlow.Api.IntegrationTests.dll`
- `tests/EstateFlow.Domain.Tests/TestResults/test-run.trx`
- `tests/EstateFlow.Domain.Tests/coverage/coverage.cobertura.xml`
- `test-run.trx` at repository root

Examples expected **not** to match:

- Source: `src/EstateFlow.Api/Program.cs`, `src/EstateFlow.Domain/Properties/Property.cs`
- Project/build configuration: `EstateFlow.sln`, `Directory.Build.props`, `src/EstateFlow.Api/EstateFlow.Api.csproj`, `tests/EstateFlow.Domain.Tests/EstateFlow.Domain.Tests.csproj`
- Source configuration templates: `src/EstateFlow.Api/appsettings.json`, `src/EstateFlow.Api/appsettings.Production.json`
- Documentation and product artifacts: `README.md`, `docs/engineering/ENGINEERING_CONSTITUTION.md`, `products/phase-two/EDD/EDD-104-AUTHORIZATION-FOUNDATION.md`
- Workflows and container assets: `.github/workflows/build-validation.yml`, `Dockerfile`, `docker-compose.yml`
- Release deliverables: `RELEASE_NOTES_v1.0.md` and the release/baseline Markdown files at repository root

These are path-pattern demonstrations, not a guarantee about future files placed inside generated-output directories. The original safety gate required an authorized reviewer to inspect every proposed match before applying the rules; that validation was completed as recorded in Section 11. If a legitimate source or deliverable is found under one of the targeted paths in a future change, stop and narrow or exempt the rule before applying it. The rules deliberately do not ignore all JSON, Markdown, `.cs`, project files, or general repository directories.

The tracked output types include compiled `.dll`, `.exe`, and `.pdb` files; dependency/runtime JSON; NuGet restore assets; generated `.cs` and `.editorconfig` files; `.cache` files; generated `.props`/`.targets`; and build file lists. These are build products or machine/build metadata and should normally be recreated, not versioned.

Do **not** broaden these patterns to `*.json`, `appsettings*.json`, all repository-wide `bin`/`obj` paths, source/project directories, documentation, or release artifacts without a separate match review. Legitimate source configuration and approved deliverables must remain trackable.

## 5. Configuration and Environment-Specific Information at Assessment Time

- **Verified at the pre-remediation snapshot:** Two generated default configuration files were tracked: `src/EstateFlow.Api/bin/Debug/net9.0/appsettings.json` and `tests/EstateFlow.Api.IntegrationTests/bin/Debug/net10.0/appsettings.json`.
- **Verified:** Environment-specific generated copies exist at `src/EstateFlow.Api/bin/Debug/net9.0/appsettings.Development.json`, `src/EstateFlow.Api/bin/Debug/net9.0/appsettings.Production.json`, `src/EstateFlow.Api/bin/Debug/net9.0/appsettings.Test.json`, `tests/EstateFlow.Api.IntegrationTests/bin/Debug/net10.0/appsettings.Development.json`, `tests/EstateFlow.Api.IntegrationTests/bin/Debug/net10.0/appsettings.Production.json`, and `tests/EstateFlow.Api.IntegrationTests/bin/Debug/net10.0/appsettings.Test.json`. Several are currently untracked.
- **Verified:** The tracked source templates remain outside build-output directories at `src/EstateFlow.Api/appsettings.json`, `src/EstateFlow.Api/appsettings.Development.json`, `src/EstateFlow.Api/appsettings.Production.json`, and `src/EstateFlow.Api/appsettings.Test.json`. These are legitimate source configuration and should not be excluded by the `bin`/`obj` rules.
- **Verified:** `src/EstateFlow.Api/obj/Debug/net9.0/HotReload/browser-tools-key.private.json` is present as an untracked generated file. It has no tracked path or commit history on the assessed branch. Treat it as sensitive, ephemeral development material and keep it excluded with `obj/`.
- **Verified:** `obj/project.assets.json` and related NuGet/build files contain dependency and local build-environment metadata. Such files can expose machine-specific paths and package state even when they do not contain application secrets.
- **Assessment at proposal time:** Ignoring `bin/` and `obj/` would prevent generated configuration copies and the Hot Reload key from being newly added, but would not remove already tracked files. The separately authorized index update was subsequently completed as recorded in Section 11.
- **Out of scope:** Password-like Production connection-string configuration was detected in source/generated settings, and `docker-compose.yml` contains a development SQL Server credential. Their validity, exposure, and handling are not assessed or remediated by this repository-hygiene plan. Refer them to a separate, explicitly authorized security assessment; do not reproduce the values here.
- **Scope boundary:** The proposed ignore rules address generated copies under build-output directories only. They do not assess or conceal the source Production settings or Docker Compose configuration.

## 6. Preserving `RELEASE_NOTES_v1.0.md`

The existing release-notes modification is unrelated to generated-output untracking and must be preserved exactly.

The following preservation procedure was part of the original proposal and was followed for the authorized execution recorded in Section 11. It remains applicable to any further explicitly authorized remediation:

1. Record the current branch, full `git status`, all staged paths, `git diff -- RELEASE_NOTES_v1.0.md`, and the file hash before starting. The Git index will contain tracked entries even if there are no staged changes.
2. Keep `RELEASE_NOTES_v1.0.md` and every other pre-existing worktree modification—including all modified generated files and untracked generated outputs—out of unrelated pathspecs and broad `git add -A` operations.
3. Do not run `git restore`, `git checkout`, `git reset`, or cleanup commands against it.
4. Before any future operation, capture a path/size/SHA-256 manifest for every existing file under the candidate `bin/` and `obj/` directories, including untracked files, and preserve the generated-file diffs. The existing outputs must remain byte-for-byte unchanged and on disk during index-only untracking; do not rebuild or run cleanup commands that could overwrite them.
5. After any separately authorized generated-output index change, confirm all captured generated paths and hashes are unchanged; confirm the release-notes diff and hash remain unchanged; and confirm other worktree changes remain present.
6. If any tracked file, generated file, or release note changes concurrently or unexpectedly, stop and request owner review rather than resolving, overwriting, or discarding it as part of hygiene work.

The corrected hash in Section 2 is the captured pre-remediation comparison value for this snapshot.

## 7. Original Proposed Untracking Procedure

This is the original proposed procedure, retained as the governance record of the approved scope and safeguards. The authorized operation was executed; its results are recorded in Section 11. The numbered steps below describe the original proposed gates and are not pending instructions for that completed operation.

1. Obtain explicit Product Owner authorization for the hygiene change. Record the intended branch, current `HEAD`, complete `git status`, and all staged paths. Do not require or imply that the index has no tracked entries; require that all existing staged changes are reviewed and protected.
2. Preserve every pre-existing worktree change. Capture `RELEASE_NOTES_v1.0.md` diff/hash and a path/size/hash manifest for all modified and untracked files under the candidate generated directories. Do not stage, overwrite, regenerate, restore, or delete those worktree files.
3. Review the exact tracked file list under each `bin/` and `obj/` directory. Confirm all candidates are generated artifacts and no legitimate source or deliverable is present. Add only the approved `.gitignore` patterns from section 4, then verify their matches with `git check-ignore -v`. Confirm source appsettings, source/project files, documentation, workflows, and release files are not ignored.
4. **Dry-run preview is mandatory before any actual untracking.** Use `git rm --dry-run --cached -r --` with the exact path list below. Do not execute this command as part of this assessment; it is specified only for a future authorized change.

   ```text
   git rm --dry-run --cached -r -- src/EstateFlow.Api/bin src/EstateFlow.Api/obj src/EstateFlow.Application/bin src/EstateFlow.Application/obj src/EstateFlow.Domain/bin src/EstateFlow.Domain/obj src/EstateFlow.Infrastructure/bin src/EstateFlow.Infrastructure/obj src/EstateFlow.Shared/bin src/EstateFlow.Shared/obj tests/EstateFlow.Api.IntegrationTests/bin tests/EstateFlow.Api.IntegrationTests/obj tests/EstateFlow.Domain.Tests/bin tests/EstateFlow.Domain.Tests/obj tests/EstateFlow.Infrastructure.Tests/bin tests/EstateFlow.Infrastructure.Tests/obj
   ```

   Review the entire preview against the approved generated-path manifest. At the current inventory, the preview should list only the 833 tracked generated entries under those 16 exact directories. If it lists an unexpected path, misses an expected tracked file, or differs from the reviewed manifest, stop and request review. Do not proceed based on a partial preview.
5. Only after Product Owner review of the dry-run output may an authorized change run `git rm --cached -r --` with the exact same 16 paths. This would stage index removals while leaving the working files in place. Do not add `--force`/`-f`. Any unexpected Git refusal, conflict, or path discrepancy means stop and request review; never bypass it with force.
6. Do not add untracked generated files to the index. The approved ignore rules should prevent new accidental additions but must not alter or delete these existing untracked files.
7. Review staged paths and `git diff --cached --name-status`. Expected staged changes are only the approved `.gitignore` additions and tracked generated-file removals from the listed directories. If any source, test, project, documentation, configuration-template, release-note, or unrelated path appears, stop and request review.
8. Recheck all captured worktree paths and hashes, including the 487 modified tracked generated files and 257 untracked generated outputs, and verify `RELEASE_NOTES_v1.0.md` is unchanged. Do not run build/test commands that may overwrite generated outputs until their preservation is verified and the owner separately approves any regeneration.
9. Leave all generated files on disk. Any later physical cleanup requires separate explicit authorization and a separately reviewed path list.

## 8. Risks and Controls

| Risk | Control |
|---|---|
| A broad removal stages legitimate project files | Use exact `bin/` and `obj/` directory pathspecs listed in section 4; inspect the dry-run and `git diff --cached --name-status` before any commit. |
| Existing generated outputs contain local modifications or untracked data | Preserve the full path/hash manifest; use index-only operations; verify all files are unchanged and present afterward. Do not clean, regenerate, restore, or overwrite them. |
| A Git conflict is bypassed and existing data is lost | Stop and request Product Owner/reviewer input on any unexpected refusal or conflict. Never use `--force`/`-f` to continue. |
| The release-notes edit or another existing change is lost/included | Capture status, diffs, and hashes; exclude unrelated paths; compare before/after. Preserve every existing worktree modification. |
| Ignore patterns hide legitimate repository content | Use only the scoped patterns in section 4; inspect every dry-run and `git check-ignore -v` result; amend/stop if a legitimate asset matches. |
| Production configuration or Docker credential concern is conflated with hygiene | Keep both out of scope and refer them to a separate, explicitly authorized security assessment. |
| Generated private key enters a commit | Keep the Hot Reload key under ignored `obj/`; verify it is not staged. If ever tracked/shared, invalidate or regenerate it. |
| Repository output disappears from a developer workspace | Use index-only removal; compare pre/post path/size/hash manifests and confirm representative files remain on disk. |
| Test/build checks fail for unrelated known issues | Record baseline failures separately. Do not “fix” application, tests, SDK/CI, or EDD-104 as part of this hygiene plan. |

## 9. Original Verification Checklist

This checklist is retained from the proposal. The results of the completed authorized execution are recorded in Section 11.
### Before

- [ ] Confirm intended branch and remote status; record `HEAD`.
- [ ] Record all staged paths. Distinguish the absence of staged changes from the normal tracked entries already present in the index.
- [ ] Save/record the exact `RELEASE_NOTES_v1.0.md` diff and hash.
- [ ] Export the tracked file manifest and path/size/hash manifest for all existing modified and untracked generated files for comparison.
- [ ] Review all proposed ignore patterns and the exact tracked generated paths.

### During and after

- [ ] Before any actual untracking, run and review the exact `git rm --dry-run --cached -r -- <16 approved paths>` preview from section 7. Confirm it contains only the expected 833 tracked generated entries; stop and request review on any difference.
- [ ] `git check-ignore -v` recognizes representative generated paths under `src/` and `tests/`, test-result directories, and root/test coverage reports.
- [ ] `git check-ignore` does not match `.cs`, `.csproj`, `.sln`, `Directory.Build.props`, workflows, docs, source appsettings templates, product artifacts, or release notes.
- [ ] `git ls-files` no longer returns files under the approved tracked `bin/`/`obj/` path list after the index-only removal.
- [ ] Every pre-existing modified and untracked generated file remains present and matches its pre-change path/size/hash manifest.
- [ ] The staged diff contains only `.gitignore` additions and tracked generated-file removals from approved directories.
- [ ] A source/test/project/documentation manifest comparison shows no unapproved file removals; all 172 currently tracked source/test paths outside build-output directories remain tracked.
- [ ] `RELEASE_NOTES_v1.0.md` hash and diff match the pre-change snapshot and remain unstaged unless separately authorized.
- [ ] No credential or Hot Reload private-key file is staged.
- [ ] Do not run commands that regenerate or overwrite outputs until preservation checks have passed and the owner authorizes regeneration. Record build/test validation separately using the approved SDK and baseline; existing CI/test issues are not fixed by hygiene changes.
- [ ] Confirm final branch/index/worktree status with the owner before any future commit.

## 10. Original Decision Requested

At proposal time, this plan requested Product Owner review of the proposed patterns, dry-run gate, preservation safeguards, and scope boundaries only. A separate authorization subsequently approved the preparation and actual index-only untracking recorded in Section 11. That authorization did not authorize a commit, push, physical deletion of local files, or EDD-104 implementation. A security assessment and release-note edits remain outside this plan's scope and require their own explicit decisions.

## 11. Authorized Execution Record

The following records the completed repository-hygiene work. Verification was performed on branch `feature/edd-104-authorization-foundation`, at `842121eb1f073e9ae43646d9c24cb87d6e2762a7`.

- **`.gitignore`:** The root `.gitignore` was created with exactly the 14 Product Owner-approved patterns in Section 4. Pattern matching was validated before the file was created and rechecked afterward. Existing matches were confined to generated `bin/` and `obj/` outputs; representative source, project, configuration, documentation, workflow, release, and test-source paths were not ignored.
- **Dry-run:** The exact approved `git rm --dry-run --cached -r --` preview was validated against the approved inventory. It contained exactly 833 paths, all under the 16 approved directories, with no unexpected or missing paths.
- **Index-only untracking:** The authorized `git rm --cached -r --` command was executed against only the approved 16 directories, without `--force` or `-f`. Exactly 833 generated files were removed from the Git index and staged for deletion. No other paths were staged. The 833 files remain physically present in the worktree.
- **Staged diff:** The final staged diff contains 833 deletions, with a summary of `833 files changed, 20340 deletions(-)` and no insertions. `git diff --cached --check` reported no whitespace errors.
- **Preservation:** At post-untracking verification, all 746 pre-existing modified and untracked files retained their original sizes and SHA-256 hashes. All 833 generated files in the staged removal set remain physically present. `RELEASE_NOTES_v1.0.md` remains unchanged with SHA-256 `044F758010F0F238018BE83C6974BBBC864DA4F2F8990EAD146A66D3FD4D9C41`. This subsequently authorized status-correction edit updates this plan; the other pre-existing files remain unchanged.
- **Final status:** `git status --short` contains 833 staged deletions, the modified `RELEASE_NOTES_v1.0.md`, untracked `.gitignore`, and untracked `REPOSITORY-HYGIENE-REMEDIATION-PLAN.md`. No unexpected status entries were found.
- **Branch and upstream:** The branch remains `feature/edd-104-authorization-foundation` at `842121eb1f073e9ae43646d9c24cb87d6e2762a7`; upstream is 0 ahead / 0 behind.
- **Commit and push:** No commit or push has occurred. The staged removals and untracked `.gitignore` and plan remain pending Product Owner review.
