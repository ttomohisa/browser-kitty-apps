# Browser Kitty Repository Health

[Live Repository Health](https://github.com/ttomohisa/browser-kitty-apps/actions/workflows/repository-health.yml) · [App catalog](CATALOG.md) · [Browser Kitty](https://browser-kitty.com/)

> This file is generated from `reports/repository-status.json`. A committed copy is a snapshot; the GitHub Actions Job Summary is the live view.

Last checked: **2026-12-25T14:34:26.8206410+00:00**

## Overall

**WARN — no blocking failures, follow-up items remain**

| Status | Apps |
|---|---:|
| PASS | 103 |
| WARN | 2 |
| FAIL | 0 |

- Registered apps: **105**
- Warnings: **3**
- Failures: **0**
- Global issues: **0**

## Blocking problems

No blocking application failures were detected.

## Warnings by reason

| Count | Reason | Code |
|---:|---|---|
| 2 | English screenshot missing | `screenshot_en_missing` |
| 1 | Default / Japanese screenshot missing | `screenshot_missing` |

## Apps needing attention

| Status | App | Inventory | Quality | Pages | Release | Runtime | Issues | Reasons |
|---|---|---|---|---|---|---|---:|---|
| WARN | Audio to MIDI | PASS | WARN | PASS | PASS | PASS | 1 | English screenshot missing |
| WARN | Pause & Tell | PASS | WARN | PASS | PASS | PASS | 2 | Default / Japanese screenshot missing; English screenshot missing |

## Status meanings

- **PASS** — no issue was detected by the current checks.
- **WARN** — non-blocking repository hygiene, legacy migration, or metadata debt needs follow-up.
- **FAIL** — a blocking publication, repository, or runtime problem needs attention.

The detailed machine-readable report remains `reports/repository-status.json`; the detailed source-oriented Markdown report remains `reports/repository-status.md`.
