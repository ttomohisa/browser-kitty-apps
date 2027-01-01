# Browser Kitty Apps

[日本語](README.ja.md)

[![Browser Kitty](https://img.shields.io/badge/Browser%20Kitty-open-16624F?style=flat-square)](https://browser-kitty.com/)
[![Repository health](https://github.com/ttomohisa/browser-kitty-apps/actions/workflows/repository-health.yml/badge.svg)](https://github.com/ttomohisa/browser-kitty-apps/actions/workflows/repository-health.yml)
[![Registry version](https://img.shields.io/badge/registry-v1.2.41-16624F?style=flat-square)](VERSION)
[![GitHub stars](https://img.shields.io/github/stars/ttomohisa/browser-kitty-apps?style=flat-square)](https://github.com/ttomohisa/browser-kitty-apps/stargazers)
[![License: MIT](https://img.shields.io/badge/license-MIT-16624F?style=flat-square)](LICENSE)

**Browser Kitty** is a collection of small tools that run in the browser. No account or installation is required. Tools are designed to process user files and data locally whenever their documented behavior allows it.

### [Open Browser Kitty →](https://browser-kitty.com/)

[Browse all apps](CATALOG.md) · [Health snapshot](STATUS.md) · [Live health](https://github.com/ttomohisa/browser-kitty-apps/actions/workflows/repository-health.yml) · [Feature requests](https://github.com/ttomohisa/browser-kitty-apps/issues)

This repository is the public **app registry, health-check hub, and feedback entry point** for Browser Kitty. Each application remains in its own public repository; this repository is not a monorepo and is not a runtime dependency of the website.

## Feedback and ideas

You do not need to find the individual app repository before sending feedback. Start here and the issue can be routed to the right place if needed.

| I want to… | Link |
|---|---|
| Improve an existing tool | [Feature request](https://github.com/ttomohisa/browser-kitty-apps/issues/new?template=feature_request.yml) |
| Suggest a new browser tool | [New tool idea](https://github.com/ttomohisa/browser-kitty-apps/issues/new?template=new_tool.yml) |
| Report something broken | [Problem report](https://github.com/ttomohisa/browser-kitty-apps/issues/new?template=problem_report.yml) |
| See existing requests | [Issues](https://github.com/ttomohisa/browser-kitty-apps/issues) |
| Use the tools | [browser-kitty.com](https://browser-kitty.com/) |

### Star this repository

If Browser Kitty is useful to you, starring this repository is a simple way to show interest in the project. Stars and issue reactions are also useful signals when deciding which tools or improvements to work on next.

## What this repository manages

The source of truth for application code is each individual app repository. This parent repository manages the cross-app information needed by Browser Kitty:

- `apps.json` — application registry
- `categories.json` — shared category definitions
- `generated/apps.public.json` — deterministic build-time export for the Browser Kitty website
- repository inventory, asset, Pages, release, and runtime checks
- consolidated health reports
- release-readiness checks

The registry contains **109 applications**. Browser Kitty lists **104 across 7 categories**, including 103 stable applications and one in maintenance. The other five remain unlisted. Each app documents its tested scope and limitations.

```text
browser-kitty.com
       ↑
       | build-time data
generated/apps.public.json
       ↑
apps.json + categories.json
       |
       +---- repository health checks ----> htmlapps-* repositories
```

The Browser Kitty website consumes the public export at build time. Browser clients do not fetch this registry at runtime.

## Repository roles

| Repository | Role |
|---|---|
| `browser-kit` | Private Browser Kitty website source |
| `browser-kitty-apps` | Public registry, health checks, automation, and feedback hub |
| `htmlapps-template` | Public application template |
| `htmlapps-*` | Public source repositories for individual applications |

## Contributing

Feedback, documentation fixes, registry corrections, and automation improvements are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

For changes to an individual application's implementation, the corresponding app repository is normally the best place for the code change. If you only know the Browser Kitty tool name, opening an issue here is fine.

Security-related reports should follow [SECURITY.md](SECURITY.md). Do not attach private or sensitive files to a public issue.

## Registry example

```json
{
  "id": "ffmpeg-filter-builder",
  "name": "FFmpeg Filter Builder",
  "nameJa": "FFmpeg Filter Builder",
  "repository": "ttomohisa/htmlapps-ffmpeg-filter-builder",
  "category": "video",
  "status": "stable",
  "browserKitty": {
    "published": true,
    "slug": "ffmpeg-filter-builder"
  },
  "release": {
    "version": "1.2.3"
  },
  "pages": {
    "url": "https://ttomohisa.github.io/htmlapps-ffmpeg-filter-builder/"
  }
}
```

See [REGISTRY_SPEC.md](REGISTRY_SPEC.md) for the complete schema and policy.

## Local validation

PowerShell 7 is used for repository validation:

```powershell
./scripts/check-powershell.ps1
./scripts/check-registry.ps1
./scripts/generate-public-export.ps1 -Check
./scripts/check-release-candidate.ps1
```

Cross-repository health checks can also be run individually:

```powershell
./scripts/check-repositories.ps1
./scripts/check-assets.ps1
./scripts/check-pages.ps1
./scripts/check-releases.ps1
./scripts/check-runtime.ps1
./scripts/generate-report.ps1
```

GitHub Actions runs the same checks on changes and on the scheduled health workflow. `WARN` keeps maintenance debt visible without blocking the workflow; a blocking `FAIL` makes Repository Health fail.

## Public export

`generated/apps.public.json` contains only published, website-safe registry fields. It is derived from `apps.json` and `categories.json` and must not be edited manually.

After changing registry data:

```powershell
./scripts/generate-public-export.ps1
./scripts/generate-public-export.ps1 -Check
```

## Documentation

| Document | Purpose |
|---|---|
| [OPERATIONS.md](OPERATIONS.md) | Production operation and maintenance |
| [REGISTRY_SPEC.md](REGISTRY_SPEC.md) | Registry schema and policies |
| [RELEASE_CHECKLIST.md](RELEASE_CHECKLIST.md) | Release-readiness checklist |
| [reports/README.md](reports/README.md) | Health report behavior |
| [standards/BROWSER_KITTY_GUIDE.md](standards/BROWSER_KITTY_GUIDE.md) | Shared Browser Kitty app guidance |
| [CATALOG.md](CATALOG.md) | Human-readable application catalog |
| [STATUS.md](STATUS.md) | Human-readable Repository Health snapshot |
| [CHANGELOG.md](CHANGELOG.md) | Version history |

## v1.2.41

[Video Contact Sheet v1.1.4](CHANGELOG.md#v1241) records the exact source revision in the published HTML and fixes the Pages deployment. The Pages and GitHub Release files now match.

## v1.2.40

[Video Contact Sheet v1.1.2](CHANGELOG.md#v1240) fixes frame extraction for some MPEG-TS and WebM recordings. It also preserves mirrored orientation and can retry reading small videos in a saved HTML file.

## v1.2.39

[23 app releases](CHANGELOG.md#v1239) are now in the catalog. PDF Organizer leaves out the content of excluded pages when exporting. Video Face Redactor can check every frame, and Voice Cleaner now shows both ends of the waveform.

## v1.2.38

[Dual Video Player v1.0.2](CHANGELOG.md#v1238) keeps the current videos, positions and settings if a replacement cannot open. You can cancel while the app checks the new files.

## v1.2.37

[Spotlight Video](https://browser-kitty.com/en/tools/spotlight-video/) turns a single recording into a wide shot and a moving close-up. Tap a performer to follow them, review any changes of position and save the two views in one MP4. [Release details](CHANGELOG.md#v1237)

## v1.2.36

[Quiz Buzzer](https://browser-kitty.com/en/tools/quiz-buzzer/) shows who buzzed first and keeps score. Share one device with two to four players, or host a quiz for up to eight players on the same Wi-Fi. [Release details](CHANGELOG.md#v1236)

## v1.2.35

In [Data Pipeline Builder v1.1.4, Image Pipeline Builder v1.0.8 and PDF Pipeline Builder v1.1.10](CHANGELOG.md#v1235), tapping a connector gives it focus. Press Esc or tap it again to cancel the connection.

## v1.2.34

Added [Dual Video Player](https://browser-kitty.com/en/tools/dual-video-player/) to the video category. Line up two clips at the same moment, such as the start of a jump, and compare them side by side or in an overlay. [Release details](CHANGELOG.md#v1234)

## v1.2.33

[Time Brush v1.1.0](CHANGELOG.md#v1233) lets you compare up to 25 close-ups within a second of the selected time. The new five-second sample shows a cat watching a bus pass by the lake.

## v1.2.32

[Video Face Redactor v1.1.3 and Video Speed Changer v1.1.8](CHANGELOG.md#v1232) improve accessibility. The review progress bar has a name that includes the count, and the notice for switching to the standard build has a valid status role.

## v1.2.31

[Markdown Preview Lab v1.1.5](CHANGELOG.md#v1231) keeps the active preview in place when you scroll with linked panes enabled.

## v1.2.30

[Markdown Preview Lab v1.1.4](CHANGELOG.md#v1230) lets you move from the editor to the preview without editing the text. Press Shift+Tab and then Enter. Both comparison panes support keyboard scrolling.

## v1.2.29

[Video Speed Changer v1.1.7](CHANGELOG.md#v1229) can recover from a video read failure when you open the standard HTML file offline. The retry is limited to files up to 64 MiB.

## v1.2.28

[Markdown Preview Lab v1.1.3](CHANGELOG.md#v1228) avoids rebuilding identical previews while handling multiline input. You can keep editing and saving the draft as usual.

## v1.2.27

The [release list](CHANGELOG.md#v1227) covers 13 apps. You can now add entries from separate tabs without losing previously saved items. When two edits conflict, the affected editors warn you and offer to save an editable copy.

## v1.2.26

The [release list](CHANGELOG.md#v1226) covers 7 apps. Redaction editors keep the current masks when another file fails to open. Handwriting projects retain the timing of each point. Four other tools improve keyboard focus, small-screen labels and the size or spacing of connection targets.

## v1.2.25

The [release list](CHANGELOG.md#v1225) covers 65 apps. Changes include recovery of unsaved edits, keyboard navigation and accessible control names.

## v1.2.24

[Reverse Clip v1.2.5](CHANGELOG.md#v1224) is now listed in the registry, public JSON and catalog.

## v1.2.23

The registry, public JSON and catalog now list [the accessibility and compression updates](CHANGELOG.md#v1223).

## v1.2.22

Added [Time Brush](https://browser-kitty.com/tools/time-brush/) to the registry, public JSON and [catalog](CATALOG.md). Pick a different moment for each part of a video still and save one photo. [Release details](CHANGELOG.md#v1222)

## v1.2.21

The registry, public JSON and catalog now list [the Reverse Clip update for offline audio export](CHANGELOG.md#v1221).

## v1.2.20

The registry, public JSON and catalog now list [the Video Compressor update for Windows and Linux WebKit](CHANGELOG.md#v1220).

## v1.2.19

The registry, public JSON and catalog now list [two WebKit video fixes](CHANGELOG.md#v1219).

## v1.2.18

The registry, public JSON and catalog now list [two keyboard fixes and a video compression fix](CHANGELOG.md#v1218).

## v1.2.17

The [footer visibility update](CHANGELOG.md#v1217) is now listed in the registry, public JSON and catalog.

## v1.2.16

The [keyboard navigation update](CHANGELOG.md#v1216) is now listed in the registry, public JSON and catalog.

## v1.2.15

The registry, public JSON and catalog now include [follow-up releases](CHANGELOG.md#v1215) that keep controls accessible during status messages, including on phones after rotation.

## v1.2.14

The registry, public JSON and catalog now include [follow-up releases](CHANGELOG.md#v1214) for small screens, large text, keyboard access and video analysis in browsers with limited worker graphics.

## v1.2.13

The registry, public JSON and catalog now list [Parquet Viewer 1.1.2](CHANGELOG.md#v1213). Its About panel and copied version information show the same UTC build time.

## v1.2.12

The registry, public JSON and catalog now list [63 patch releases](CHANGELOG.md#v1212) covering 122 findings from the UX review of 100 published apps.

## v1.2.11

The registry, public JSON and catalog now list [PPTX Version Control 1.3.1](CHANGELOG.md#v1211), which improves local history storage in WebKit. They also reflect the PDF Organizer 1.15.1 release imported by the site build.

## v1.2.10

The registry, public JSON and catalog now list [Photo Collage 1.1.4 and PPTX Version Control 1.3.0](CHANGELOG.md#v1210). Both applications remain stable.

## v1.2.9

Time Study Desk 1.0.2, Passage Counter 1.3.2 and Voice Cleaner 1.0.3 are now marked stable following individual release reviews. Two version numbers changed. The registry still tracks the same 105 repositories. See the [release evidence and limitations](CHANGELOG.md#v129).

## v1.2.8

We checked the latest published GitHub release and the version in `app.config.json` on the release commit and default branch for all 105 registered applications. The registry now reflects **37 newer releases**. Of the 100 listed applications, 36 have updated versions in the public JSON. The other five applications remain registry-only. [Changes by app](CHANGELOG.md#v128)

## v1.2.7

We checked the latest published GitHub Release for all 105 registered apps on December 20, 2026. **39 apps** had a newer release, now reflected in the registry and [catalog](CATALOG.md). QR Reader was kept at v1.0.5 because v1.0.6 had not yet been released. Browser Kitty still lists 100 apps; five are registered only. See the [version changes](CHANGELOG.md#v127).

## v1.2.6

v1.2.6 updates the registered versions of **11 applications** to match their published GitHub Releases, verified against their current `app.config.json` on December 8, 2026. The review covered registered repositories pushed since the November 29 sync. The registry remains at **105 applications (100 listed on Browser Kitty and 5 unlisted)**. The public export and catalog reflect the same versions. Application code, runtime declarations, and the Browser Kitty website are unchanged. See [CHANGELOG.md](CHANGELOG.md).

## v1.2.5

v1.2.5 updates the registered versions of **9 applications** to match their published GitHub Releases, checked on November 29, 2026 across all 105 registered repositories. The registry remains at **105 applications (100 listed on Browser Kitty and 5 unlisted)**. The public export and catalog reflect the same versions. Application code, runtime declarations, and the Browser Kitty website are unchanged. See [CHANGELOG.md](CHANGELOG.md).

## v1.2.4

v1.2.4 updates the registered versions of **9 applications** to match their published GitHub Releases, checked on November 25, 2026 across all 105 registered repositories. The registry remains at **105 applications (100 listed on Browser Kitty and 5 unlisted)**. The public export and catalog reflect the same versions. Application code, runtime declarations, and the Browser Kitty website are unchanged. See [CHANGELOG.md](CHANGELOG.md).

## v1.2.3

v1.2.3 updates the registered release versions for **10 applications** to their verified GitHub Releases as of November 23, 2026, following a complete recheck of the 105 registered repositories. In addition to Tap Counter, Markdown Preview Lab, Video Audio Extractor, Pass-the-Phone Vote, and Photo Collage, the update covers PDF Organizer, Pomodoro Timer, Signal Screen, Tuning Compare, and Reverse Clip. The registry remains at **105 registered applications (100 listed on Browser Kitty, 5 unlisted)**. The generated public export and catalog reflect the same versions. No application code, runtime settings, or Browser Kitty website content has been changed. See [CHANGELOG.md](CHANGELOG.md).

## v1.2.2

v1.2.2 updates the registered versions of **19 applications** to match their published GitHub Releases, checked on November 20, 2026. The registry still contains **105 applications (100 listed on Browser Kitty and 5 unlisted)**. The public export and catalog reflect the same versions. Application code, runtime declarations, and the Browser Kitty website have not been changed. See [CHANGELOG.md](CHANGELOG.md).

## v1.2.1

v1.2.1 updates the mirrored versions of **24 published applications** to their verified GitHub Releases as of November 14, 2026. The inventory remains **105 registered apps**, with **100 listed on Browser Kitty and 5 not listed**. FFmpeg Filter Builder's unreleased `app.config.json` version (1.2.4) is intentionally not treated as released; its latest published GitHub Release is v1.2.3. The public export and catalog were regenerated; application code and website deployment are unchanged. See [CHANGELOG.md](CHANGELOG.md).

## v1.2.0

v1.2.0 reconciles the registry against the 100 tools actually listed on Browser Kitty. It adds four missing applications (Audio to MIDI, Best Shot Picker, Pause & Tell, and Reverse Clip), corrects six publication flags, and mirrors four current child versions. The resulting inventory has **105 apps: 100 listed and 5 not listed**. Three listed applications explicitly retain development/RC maturity and now generate a visible registry readiness warning instead of being silently relabeled stable. Public export and catalog data have been regenerated. `STATUS.md` remains a timestamped health snapshot; use [live Repository Health](https://github.com/ttomohisa/browser-kitty-apps/actions/workflows/repository-health.yml) for the current check.

## v1.1.5

v1.1.5 mirrors 87 current child-repository versions, reconciles four publication flags against the live Browser Kitty catalog, and adds five independently hosted applications as unpublished inventory entries. The registry now contains 101 apps: 90 catalog-published and 11 unpublished. Development entries retain their documented release limitations; child versions remain independent of the separately deployed website.

## v1.1.4

v1.1.4 mirrors Pop-up Face Check-in v1.0.3 and marks PDF Organizer and Temporary Links as stable after their metadata modernization. It regenerates the public export and catalog while preserving inventory, publication flags, and runtime capabilities.

## v1.1.3

v1.1.3 reconciles child versions and metadata after the repository warning cleanup and regenerates the public export and catalog. The inventory stays at 96 apps, with 86 published and 10 outside the Browser Kitty catalog. Child releases remain independent from the separately deployed Browser Kitty website.

## v1.1.2

v1.1.2 makes repository health evidence more precise: per-asset execution context distinguishes main-thread modules from Workers; explicit unversioned apps have no fabricated version comparison; declared output aliases remain visible. Regression tests protect real Worker, WASM, and version warnings. See [CHANGELOG.md](CHANGELOG.md).

## v1.1.1

v1.1.1 refreshes current child-repository versions and reconciles the registry with the live Browser Kitty catalog: 96 registered apps, 86 published apps, and 10 independently hosted apps outside the catalog. It corrects two catalog slugs, retains stable registry IDs, and regenerates the public export and catalog. Mirrored app versions describe child repositories, not the version currently bundled by the separate Browser Kitty site. See [CHANGELOG.md](CHANGELOG.md) for the release history.

## v1.1.0

v1.1.0 adds human-readable views for the registry and Repository Health. `CATALOG.md` is a deterministic catalog generated from the registry, while `STATUS.md` is a health snapshot; every Repository Health run regenerates the status view and publishes it directly in the GitHub Actions Job Summary. See [CHANGELOG.md](CHANGELOG.md) for the full release history.

## License

MIT License. See [LICENSE](LICENSE).
