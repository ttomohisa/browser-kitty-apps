# Browser Kitty Apps Registry Specification

Version: 1.2.41 production

## Purpose

`browser-kitty-apps` is the parent registry and operational inventory for Browser Kitty applications. It does not replace the individual application repositories and is not a monorepo.

The repository has four responsibilities:

1. Registry — keep machine-readable metadata for Browser Kitty applications.
2. Health checks — detect missing or inconsistent repository/publication state.
3. Automation — generate reports and data that can later be consumed by Browser Kitty.
4. Inventory — provide one place to see which applications exist and how they are published.

## Source of truth

- Application source code and current implementation: each application repository.
- Application registry metadata: `apps.json`.
- Browser Kitty-wide engineering and release rules: `standards/BROWSER_KITTY_GUIDE.md`.
- Browser Kitty website source: the separate private Browser Kitty repository.

The registry may mirror an application's current version or publication URL, but it must not become the source of truth for that application's code.

`release.version` mirrors the current release metadata of the child repository; it does not assert which version the separately deployed Browser Kitty website has bundled. `browserKitty.published` means the app is listed in the Browser Kitty catalog. A reachable child Pages URL does not by itself set that flag. Independently hosted apps can remain registered with `published: false` and are excluded from the public export and `CATALOG.md`.

## Non-goals

- Moving application code into this repository.
- Git submodules for every application.
- Runtime shared JavaScript/CSS served from this repository.
- Automatic release or version changes in child repositories.
- Automatic writes to the private Browser Kitty website repository.

## Registry lifecycle

`development` → `rc` → `stable` → `maintenance` → `archived`

Not every application must pass through every state. `browserKitty.published` records actual catalog inclusion, while `status` records application lifecycle maturity independently. A published `development` or `rc` entry is visible with a non-blocking release-readiness warning; it is not automatically promoted to `stable`. A published `archived` entry fails the readiness gate.

## Roadmap

- v0.1.0 — Registry Foundation
- v0.2.0 — Repository Inventory (implemented)
- v0.3.0 — Assets / Repository Quality (implemented)
- v0.3.1 — PowerShell CI parser hardening (implemented)
- v0.4.0 — GitHub Pages / Release (implemented)
- v0.5.0 — Standalone / Runtime Metadata (implemented)
- v0.6.0 — Repository Health Report (implemented)
- v0.6.2 — Empty-collection binding fix / report smoke test (implemented)
- v0.7.2 — Face Redactor Pages correction (implemented)
- v0.7.1 — Full Registry health-policy calibration (implemented)
- v0.7.0 — Full Registry / scalable health checks (implemented)
- v0.8.0 — Browser Kitty Export (implemented)
- v0.9.0 — Release Candidate (implemented)
- v1.0.0 — Production Registry (implemented)



## v1.2.41 verified release sync

This update records [Video Contact Sheet v1.1.4](CHANGELOG.md#v1241). The only registry data change is the release version. The registry still contains 109 applications, of which 104 are published. The schema, runtime requirements and publication settings are unchanged.

## v1.2.40 verified release sync

This update records [Video Contact Sheet v1.1.2](CHANGELOG.md#v1240). The only registry data change is the release version. The registry still contains 109 applications, of which 104 are published. The schema, runtime requirements and publication settings are unchanged.

## v1.2.39 verified release sync

The registered release versions of [23 applications](CHANGELOG.md#v1239) changed. The remaining 86 records are unchanged. The registry still contains 109 applications, of which 104 are published. No schema, runtime or publication settings changed.

## v1.2.38 verified release sync

This update records [Dual Video Player v1.0.2](CHANGELOG.md#v1238). The only registry data change is the release version. The schema, runtime requirements and publication settings are unchanged.

## v1.2.37 catalog addition

[Spotlight Video](CHANGELOG.md#v1237) joins the video category as a stable application. Automatic person tracking uses WebAssembly and a worker. Browsers without WebCodecs can use native playback and the bundled H.264 encoder. The registry and public export schemas are unchanged.

## v1.2.36 catalog addition

[Quiz Buzzer](CHANGELOG.md#v1236) joins the utility category as a stable application. The standalone HTML supports offline play on one device. Optional multiplayer uses direct WebRTC connections on the same local network. The registry and public export use the existing schema.

## v1.2.35 verified release sync

The [release list](CHANGELOG.md#v1235) records the verified Data, Image and PDF Pipeline Builder versions. This update changes three version numbers and leaves the schema, runtime requirements and publication settings unchanged.

## v1.2.34 catalog addition

[Dual Video Player](CHANGELOG.md#v1234) joins the video category as a stable application. It uses the browser’s built-in video playback and runs offline as a single HTML file. The registry and public export use the existing schema.

## v1.2.33 verified release sync

The [release list](CHANGELOG.md#v1233) records Time Brush v1.1.0. Publication status, runtime requirements, schema and release channels are unchanged.

## v1.2.32 verified release sync

The [release list](CHANGELOG.md#v1232) records the verified versions of Video Face Redactor and Video Speed Changer. Publication status, runtime requirements, schema and release channels are unchanged.

## v1.2.31 verified release sync

The [release list](CHANGELOG.md#v1231) records the verified version of Markdown Preview Lab. Publication status, runtime requirements, schema and release channels are unchanged.

## v1.2.30 verified release sync

The [release list](CHANGELOG.md#v1230) records the verified version of Markdown Preview Lab. Publication status, runtime requirements, schema and release channels are unchanged.

## v1.2.29 verified release sync

The [release list](CHANGELOG.md#v1229) records the verified version of Video Speed Changer. Publication status, runtime requirements, schema and release channels are unchanged.

## v1.2.28 verified release sync

The [release list](CHANGELOG.md#v1228) records the verified version of Markdown Preview Lab. Publication status, runtime requirements, schema and release channels are unchanged.

## v1.2.27 verified release sync

The [release list](CHANGELOG.md#v1227) records updated versions for 13 apps. Publication status, runtime requirements, schema and release channels are unchanged.

## v1.2.26 verified release sync

The [release list](CHANGELOG.md#v1226) records updated versions for 7 apps. Publication status, runtime requirements, schema and release channels are unchanged.

## v1.2.25 verified release sync

The [release list](CHANGELOG.md#v1225) records updated versions for 65 apps. Publication status, runtime requirements, schema and release channels are unchanged.

## v1.2.24 verified release sync

The [Reverse Clip update](CHANGELOG.md#v1224) changes one release version. Publication, runtime requirements, schema and release channels are unchanged.

## v1.2.23 verified release sync

The [three updates](CHANGELOG.md#v1223) change only the release versions in the app records. Publication, runtime requirements, schema and release channels are unchanged.

## v1.2.22 catalog addition

[Time Brush](CHANGELOG.md#v1222) joins the video category as a stable application. The registry and public export use the existing schema. The app can use frame timestamps when available and does not require WebCodecs.

## v1.2.21 verified release sync

The [Reverse Clip update](CHANGELOG.md#v1221) changes only its release version in the app records. Publication, runtime requirements, schema and release channels are unchanged.

## v1.2.20 verified release sync

The [Video Compressor update](CHANGELOG.md#v1220) changes only its release version in the app records. Publication, runtime requirements, schema and release channels are unchanged.

## v1.2.19 verified release sync

The [video processing update](CHANGELOG.md#v1219) changes only the affected version fields in the app records. Publication, runtime requirements, schema and release channels are unchanged.

## v1.2.18 verified release sync

The [keyboard navigation and video compression update](CHANGELOG.md#v1218) changes only the affected version fields in the app records. Publication, runtime requirements, schema and release channels are unchanged.

## v1.2.17 verified release sync

The [footer visibility update](CHANGELOG.md#v1217) changes only the affected version fields in the app records. Publication, runtime requirements, schema and release channels are unchanged.

## v1.2.16 verified release sync

The [keyboard navigation update](CHANGELOG.md#v1216) changes only the affected version fields in the app records. Publication, runtime requirements, schema and release channels are unchanged.

## v1.2.15 verified release sync

The [follow-up releases](CHANGELOG.md#v1215) update the recorded application versions. Publication, runtime requirements, schema and release channels are unchanged.

## v1.2.14 verified release sync

The [follow-up releases](CHANGELOG.md#v1214) update the recorded application versions. Publication, runtime requirements, schema and release channels are unchanged.

## v1.2.13 verified release sync

The [Parquet Viewer patch](CHANGELOG.md#v1213) changes only its recorded version. The maintenance status, publication and runtime requirements are unchanged.

## v1.2.12 verified release sync

The [63 UX patch releases](CHANGELOG.md#v1212) change the recorded versions. The list of published applications, schema, runtime requirements and stability designations are unchanged.

## v1.2.11 verified release sync

The [PPTX Version Control and PDF Organizer updates](CHANGELOG.md#v1211) change only their mirrored versions. Status, publication, runtime requirements and schema stay the same.

## v1.2.10 verified release sync

The [two release updates](CHANGELOG.md#v1210) affect only mirrored versions. Status, publication, runtime requirements and schema remain unchanged for all 105 applications.

## v1.2.9 individual release reviews

The registry marks Time Study Desk 1.0.2, Passage Counter 1.3.2 and Voice Cleaner 1.0.3 as stable within their [documented scope](CHANGELOG.md#v129). It mirrors two new release versions. Of the 100 listed applications, 99 are stable and Parquet Viewer remains in maintenance. All 105 entries retain their existing publication flags, categories, runtime policies and schema. The readiness check continues to warn on published development and release-candidate entries.

## v1.2.8 verified release sync

All 105 mirrored versions match published release tags. The latest stable GitHub release, its tagged `app.config.json` and the default-branch configuration were checked together. Only `release.version` changed for 37 applications, including 36 of the 100 listed applications. Catalog inclusion, lifecycle states, runtime policy and schema remain unchanged. Browser Kitty deployment is verified separately.

## v1.2.7 verified release sync

On 2026-12-20 (JST), all 105 registered repositories were checked for their latest published GitHub Release. The 39 updated versions match the corresponding child `app.config.json`. QR Reader stayed at v1.0.5 because v1.0.6 had not yet been released. All 100 published slugs match the website’s catalog; the five unlisted entries, seven categories, lifecycle states, runtime policies, and public export contract are unchanged.

## v1.2.6 verified release sync

v1.2.6 mirrors 11 published child-repository versions verified on 2026-12-08 (JST) against the current `app.config.json`, following a review of registered repositories pushed since the November 29 sync. The 105-app registry, 100-app Browser Kitty catalog, five unlisted entries, seven categories, existing lifecycle states, runtime policies, and public export contract remain unchanged. This is a metadata update, not an application rollout.

## v1.2.5 verified release sync

v1.2.5 mirrors 9 published child-repository versions verified on 2026-11-29 (JST), after checking the latest GitHub Releases across all 105 registered repositories. Each updated version matches the current `app.config.json`. All 100 published slugs match the website's split `config/tools/` directory, and the nine updated repository mappings were verified. The 105-app registry, 100-app Browser Kitty catalog, five unlisted inventory entries, seven categories, existing lifecycle states, runtime policies, and public export contract remain unchanged. This is a metadata update, not an application rollout.

## v1.2.4 verified release sync

v1.2.4 mirrors 9 published child-repository versions verified on 2026-11-25 (JST), after checking the latest GitHub Releases across all 105 registered repositories. Each updated version matches the current `app.config.json`. The 105-app registry, 100-app Browser Kitty catalog, five unlisted inventory entries, seven categories, existing lifecycle states, runtime policies, and public export contract remain unchanged. This is a metadata update, not an application rollout.

## v1.2.3 verified release sync

v1.2.3 mirrors 10 published child-repository versions verified on 2026-11-23 (JST), after checking the latest GitHub Releases across all 105 registered repositories: Tap Counter, Markdown Preview Lab, Video Audio Extractor, Pass-the-Phone Vote, Photo Collage, PDF Organizer, Pomodoro Timer, Signal Screen, Tuning Compare, and Reverse Clip. Their GitHub Releases and current `app.config.json` versions agree. The 105-app registry, 100-app Browser Kitty catalog, five unlisted inventory entries, seven categories, existing lifecycle states, runtime policies, and public export contract remain unchanged. This release updates only registry metadata and documentation, not the deployed applications.

## v1.2.2 verified release sync

v1.2.2 mirrors 19 newly verified GitHub Releases from existing registered applications (checked 2026-11-20 JST). Registered versions agree with the respective child `app.config.json` metadata. The Browser Kitty website still lists 100 of 105 registered applications; category, publication state, lifecycle, runtime policy, standalone output paths, and public export contracts remain unchanged. This is a registry-only update, not an application rollout.

## v1.2.1 verified release sync

v1.2.1 mirrors 24 verified GitHub Releases from published child repositories (checked 2026-11-14). It does not treat newer `app.config.json` versions without a matching published GitHub Release as released. Application counts, lifecycle classifications, slugs, publication flags, categories, runtime declarations, and the public export contract remain unchanged.

## v1.2.0 live catalog reconciliation

v1.2.0 updates the registry against the live 100-tool Browser Kitty catalog and the current child repository metadata: 105 registered apps, 100 published, five independent unpublished apps, and seven categories. Four previously unregistered stable apps are added, six publication flags are corrected, and four child versions are refreshed. Three site-listed applications remain explicitly `development` or `rc` according to their documented release limitations; the release-readiness gate now reports them as visible WARNs rather than fabricating stable status or hiding actual publication. A published archived app remains blocking. The public export schema and build-time contract are unchanged.

## v1.1.1 registry reconciliation

v1.1.1 synchronizes child versions, adds missing public and independently hosted applications, and reconciles publication flags and slugs against the live Browser Kitty catalog. It keeps the schema/export contract and existing registry IDs unchanged: 96 registered applications, 86 published applications, and 10 unpublished applications across the same seven registry categories.

## v1.1.0 human-readable registry and health

v1.1.0 adds human-readable derived views without changing the machine-readable registry contract. `CATALOG.md` is generated deterministically from `apps.json` and `categories.json` and is checked for drift by CI. It provides category-grouped application names, versions, lifecycle state, local-processing declarations, runtime capability notes, and links to Browser Kitty, the published application, and source repository.

`STATUS.md` is the human-readable Repository Health view. A committed copy is explicitly a snapshot, while every live Repository Health run regenerates the same style of view from `reports/repository-status.json`, publishes it to the GitHub Actions Job Summary, and uploads it with the health artifact. The view prioritizes blocking failures, aggregates warning reasons, and lists applications needing attention. The JSON health report remains the machine-readable source of truth.

## v1.0.2 production maintenance

v1.0.2 hardens cross-repository monitoring against GitHub's anonymous REST API quota. Repository Inventory still prefers the owner-batched REST listing because it provides visibility, archive, and update metadata. When that listing is unavailable, each registered public repository is probed with `git ls-remote --symref`; successful fallback preserves repository existence and default-branch data so downstream quality, release, and runtime checks can continue. Metadata available only through REST is left unknown and the inventory records a non-blocking warning.

Documentation-only changes no longer trigger the full cross-repository Repository Health workflow. They remain covered by the static Validate Registry workflow, including English/Japanese README version consistency. Scheduled health, manual health, registry/runtime/checker changes, and release-version changes continue to run the full health suite.

## v1.0.1 production maintenance

v1.0.1 keeps the v1.0.0 production contract unchanged and hardens only the Pages health probe. Transient platform/server responses (`408`, `425`, `429`, `500`, `502`, `503`, `504`) and request exceptions are retried with bounded linear backoff before they can become a blocking Pages failure. Persistent errors, including `404`, remain blocking for published applications.

## v1.0.0 production contract

v1.0.0 promotes the registry to the production operating baseline. `apps.json` is the parent registry metadata source, while each child repository remains the source of truth for its application implementation and application-specific release. `generated/apps.public.json` is the stable build-time export for the private Browser Kitty website repository and must not be fetched by tools at browser runtime.

Production readiness requires the registry/export contracts to validate, all published applications to remain in a release lifecycle state, complete live health coverage, and **0 blocking FAILs**. Repository-hygiene and legacy-migration WARNs may remain when they are explicitly represented in Repository Health; they are follow-up work rather than false outages. The historical `check-release-candidate.ps1` and `release-candidate.*` names are retained for compatibility and serve as the general release-readiness gate from v1.0.0 onward.

`OPERATIONS.md` defines the steady-state add/update flow, scheduled-health handling, legacy migration, authentication, release policy, and incident response. Production changes continue to follow Semantic Versioning. The parent registry must not automatically rewrite child repositories or the private Browser Kitty website repository.

## v0.9.0 implementation note

The Release Candidate milestone adds `VERSION`, `RELEASE_CHECKLIST.md`, `schema/release-candidate.schema.json`, and `scripts/check-release-candidate.ps1`. The RC gate verifies release-version consistency across repository documentation, required release files, registry/public-export coverage, published lifecycle state, and—when run by Repository Health—the consolidated live health report.

RC policy is intentionally strict about blocking failures without converting repository-hygiene debt into false outages: a candidate requires **0 FAIL**, while existing non-blocking WARNs remain visible in the RC JSON/Markdown output. `Validate registry` runs the static RC gate; `Repository health` runs it again with `-RequireHealthReport` and publishes the resulting RC reports with the health artifact.

## v0.2.0 implementation note

`check-repositories.ps1` implements the Repository Inventory milestone without changing the responsibility of individual application repositories. The script reads `apps.json`, queries the GitHub REST API, and writes a generated inventory containing repository existence, visibility, archive state, default branch, and latest Release metadata. Missing or inaccessible repositories fail the check; absence of a GitHub Release is recorded but is not treated as a failure. v0.4.0 consumes this inventory for release/version consistency checks.


### Authentication note

In Actions, the inventory step uses `BROWSER_KITTY_GITHUB_TOKEN` when configured and otherwise uses the job's read-only `github.token` for GitHub's [public repository listing](https://docs.github.com/en/rest/repos/repos#list-repositories-for-a-user). This keeps the owner lookup off the shared anonymous quota. The workflow still has only `contents: read`. It does not require access to private child repositories. Local checks can run anonymously. If the listing is unavailable, git fallback still produces a warning for incomplete metadata.






## v0.6.1 implementation note

PowerShell mandatory collection parameters reject an empty collection unless the parameter explicitly allows it. The initial v0.6.0 report generator passed an empty `List[object]` for `GlobalIssues` on the normal all-clear path, which caused parameter binding to fail before report generation. v0.6.1 adds `[AllowEmptyCollection()]` to collection parameters that legitimately receive empty collections.

A new `test-generate-report.ps1` smoke test constructs five all-PASS source reports with empty warning/issue arrays, runs `generate-report.ps1`, and asserts `overallStatus=PASS`, zero global issues, and complete application coverage.


## v0.6.0 implementation note

`generate-report.ps1` consolidates the inventory, quality, Pages, release/version, and runtime reports into `reports/repository-status.json` and `reports/repository-status.md`. The JSON report is validated by `schema/repository-health.schema.json`; the Markdown report is designed for direct inspection in CI artifacts.

Each application receives one final `PASS / WARN / FAIL` result plus the five component states. Source issue objects retain their originating check, code, message, and optional path so the final report remains actionable rather than reducing failures to a single count. If a required source report is missing or cannot be parsed, the source is marked unavailable, affected per-app checks become `UNKNOWN`, and the consolidated result becomes `FAIL`.

The Repository Health workflow treats the five lower-level checks as collectors by using `continue-on-error`. This prevents an early repository failure from hiding Pages, release, or runtime results for the remaining applications. The consolidated report step is the final CI gate: warnings are visible but do not fail the job; any application failure or global source-report failure returns exit code 1. Report upload runs with `if: always()` so diagnostics are retained even on failed health runs.

## v0.5.0 implementation note

`check-runtime.ps1` validates runtime declarations without turning source-code heuristics into a source of truth. Every registered app must explicitly declare `crossOriginIsolated`, `requiresWasm`, `requiresWorker`, `requiresWebGPU`, and `requiresWebCodecs`. The checker compares `runtime.standalonePath` with build outputs exposed by `app.config.json`, checks `networkAccess=false` against `build.blockRuntimeNetwork=true`, and validates COOP / COEP / CORP declarations for cross-origin-isolated apps.

When `dependencies.json` exists, WASM and worker assets are treated as supporting evidence. A manifest that clearly contains a WASM/worker asset while the registry declares the corresponding capability as false produces a warning. The reverse is intentionally not treated as an error, because an application may embed or generate runtime assets through a different build path. This keeps the registry fact-based and avoids unreliable inference from arbitrary source strings.

The Repository Health workflow now produces five schema-validated reports: inventory, quality, Pages, release/version, and runtime metadata. Runtime validation reuses the release report's `app.config.json` build metadata and reads optional dependency manifests through public raw content so the same per-repository REST API data is not fetched twice.

## v0.4.0 implementation note

`check-pages.ps1` checks the `pages.url` registered for every application. Published applications must resolve through redirects to HTTP 2xx. The checker uses `HttpClient` with `ResponseHeadersRead`: `HEAD` is preferred and a headers-only `GET` is used only when a server returns 405/501. This avoids downloading large standalone HTML files during scheduled health checks. Successful non-HTML content types are reported as `WARN`.

`check-releases.ps1` consumes `repository-inventory.json` and compares the registry version with the default branch's `app.config.json`. It also compares the latest GitHub Release tag when a Release exists and checks Git tag refs for a tag matching the registered version. `1.2.3` and `v1.2.3` are equivalent. Browser Kitty does not require every app repository to create GitHub Releases or tags, so absence is valid; an existing version mismatch is `WARN`, while lookup/parse failures are `FAIL`.

The Repository Health workflow now produces four schema-validated reports: inventory, quality, Pages, and release/version consistency. All four are uploaded together as a 14-day workflow artifact.

## v0.3.1 implementation note

v0.3.1 is a CI reliability patch. PowerShell string interpolation in the GitHub API error path now delimits `${statusCode}` before a literal colon, avoiding a parser error on PowerShell 7. `check-powershell.ps1` was added as a syntax and strict UTF-8 preflight and is run before registry/inventory/quality checks in both workflows.


## v0.3.0 implementation note

`check-assets.ps1` implements the Repository Quality milestone. It consumes the generated v0.2.0 inventory for repository/default-branch information, then reads each default-branch Git tree through the GitHub REST API and produces `reports/repository-quality.json`. This avoids repeating repository metadata calls and keeps cross-repository API use predictable as the registry grows.

The quality policy follows the current Browser Kitty repository conventions rather than assuming Node is mandatory. `README.md`, `LICENSE`, and a standard-profile `app.config.json` are blocking requirements. `assets/favicon.svg`, `assets/screenshot.png`, and `assets/screenshot-en.png` are release-hygiene assets; missing files are reported as WARN so historical cleanup debt does not masquerade as an application outage. `package.json` is recorded only as informational because the current `htmlapps-template` does not require it.

Repository quality has three states:

- `PASS` — required files are present and no quality warning was detected.
- `WARN` — the repository can continue through development, but a release-oriented item should be addressed or the Git tree result was truncated.
- `FAIL` — a required core/release file is missing or repository file inspection could not be completed.

GitHub Pages reachability and Release/version consistency are implemented in v0.4.0.

## v0.6.2 smoke-test execution note

The health-report smoke test must not assume `$LASTEXITCODE` exists after invoking another PowerShell script. Under strict mode, a successful PowerShell script that does not run a native command may leave `$LASTEXITCODE` unset. The smoke test therefore captures `$?` immediately after invoking `generate-report.ps1`.

The Repository Health workflow gives the smoke step `continue-on-error` only to preserve diagnostics: Inventory, Quality, Pages, Release/version, Runtime, the consolidated report, and artifact upload still run. A final enforcement step checks `steps.health-report-smoke.outcome` and fails the job when the smoke test failed. The Validate Registry workflow continues to fail immediately on a smoke-test failure.




## v0.8.0 Browser Kitty Export

`generated/apps.public.json` is the stable, build-time data contract between this public registry and the separate private Browser Kitty website repository. It is generated from `apps.json` and `categories.json`; it is never an independent source of truth.

The export includes only applications with `browserKitty.published=true`. Public fields are intentionally limited to identity, names, slug, category, lifecycle status, version, application URL, source repository URL, and runtime/privacy capability declarations that Browser Kitty may need to render factual UI. Repository migration state, build paths, hosting headers, template metadata, and health findings remain internal to registry operations and are not exported.

The output deliberately omits timestamps so identical registry inputs produce byte-stable JSON. Category and app ordering follows the source registry order. Breaking changes to the public shape require a `schemaVersion` change and a corresponding update to `schema/public-apps.schema.json`.

`generate-public-export.ps1` writes the committed export, while `generate-public-export.ps1 -Check` regenerates the expected content in memory and fails when the committed file is missing or stale. Validate Registry runs this check on changes to registry, schema, scripts, or generated output.

Browser Kitty should consume this export at build time and emit its own static pages. The public website and individual tools must not fetch this registry during browser runtime; this preserves Browser Kitty's no-unnecessary-runtime-dependency principle.

## v0.7.2 Pages deployment correction

The Full Registry keeps published GitHub Pages reachability as a blocking check. Face Redactor uses the canonical repository-root Pages URL because its standard deployment publishes `dist/index.html` as the site root. A missing or disabled Pages deployment remains `FAIL`; the registry must not hide it by weakening the check.

## v0.7.1 Health gate calibration

The first live 75-app health run showed that repository hygiene debt and application availability must be separated. The consolidated CI gate therefore treats missing `assets/favicon.svg`, `assets/screenshot.png`, and `assets/screenshot-en.png` as `WARN`. Missing `README.md`, `LICENSE`, a standard-profile `app.config.json`, unavailable repositories, published Pages failures, and hard runtime contradictions remain `FAIL`.

Runtime dependency inspection accepts all dependency-manifest layouts already present in Browser Kitty: an `assets` array, a single `asset` object, or a `files` array. Dependency evidence is advisory metadata evidence; the Registry remains the explicit source for capability flags.

Each dependency asset may declare `executionContext` as exactly `main-thread` or `worker`. This describes how that app executes that specific embedded asset, not what upstream calls the file. A `main-thread` declaration requires source evidence that the module is imported/executed in the document and is never passed to a Worker; for example, PDF.js `WorkerMessageHandler` can be imported into `globalThis.pdfjsWorker` while `GlobalWorkerOptions.workerPort` stays null. This metadata does not change the app runtime or the registry's `requiresWorker` flag. It must be updated if the app starts using a real Worker.

The runtime checker records explicitly main-thread assets in `evidence.mainThreadAssets`; it records explicit `worker` assets even when their filenames have no worker keyword. Missing context retains the existing worker filename/key heuristic. Unknown, empty, null, non-string, or incorrectly cased context values fail validation. Context is asset-local and is not inherited from a whole dependency; declaring one asset main-thread cannot suppress warnings for other Worker assets or WebAssembly assets. No app IDs or filenames are exempted.

Apps that intentionally have no release version may explicitly set `versionPolicy: "unversioned"` in `app.config.json` and must omit `version` entirely. The release checker reports `appConfigVersionPolicy=unversioned`, `versionComparison=not-applicable`, and null version/match fields. It still validates build/runtime metadata and retains release/tag lookup evidence and lookup failures. This is not a claim that the registry's historical version placeholder is a real child version. Invalid policies or a simultaneous version field fail validation; missing versions without the explicit policy remain warnings.

`scripts/test-check-runtime.ps1` and `scripts/test-check-releases.ps1` run the real checkers against deterministic fixtures with only HTTP/git boundaries replaced. Both validation workflows run these regressions.


## v0.7.0 Full Registry notes

The registry now distinguishes `repositoryProfile: standard` from `repositoryProfile: legacy`. Standard repositories are expected to provide `app.config.json`; legacy repositories may omit it while migration remains pending. Legacy omission is a warning, not a repository-unavailable failure.

Full-registry health checks must remain usable without exhausting GitHub's unauthenticated REST quota. Repository metadata is therefore fetched in owner-sized pages, asset presence is checked through throttled raw-file HEAD requests, and release/tag inspection is separated from repository inventory. Templates, builder repositories, shared cores, and duplicate repository aliases are not application entries.

Child `app.config.json` may list `build.aliases` as an array of nonempty string paths for exact generated copies of the primary output. The release checker deduplicates these alongside primary and self-extract outputs; invalid alias metadata fails validation. Child build checks must verify byte parity. Aliases do not introduce a build for an existing no-build application.
