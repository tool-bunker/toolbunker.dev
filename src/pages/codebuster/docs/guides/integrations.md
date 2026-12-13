---
layout: ../../../../layouts/DocsLayout.astro
title: CI and integrations
description: Publish Code Buster results through machine formats, CI systems, build tools, and editor tasks.
---

# CI and integrations

Publish Code Buster results through common CI and build-system formats.

Pin the Code Buster version in CI and run from the repository root so paths remain stable.

## JSON and NDJSON

```sh
cb summary --format json > code-buster.json
cb summary --format ndjson > code-buster.ndjson
```

JSON is the complete machine contract. NDJSON is useful for streaming consumers. Check the run status and processing diagnostics before accepting the findings array.

Use `--output <path>` to save reports without shell redirection. See [Saving reports](/codebuster/docs/reference/reports/#saving-reports) for path resolution, write failures, and exit-status behavior.

## SARIF and JUnit

```sh
cb summary --format sarif > code-buster.sarif
cb summary --format junit > code-buster.xml
```

Upload SARIF to code-scanning systems. Use JUnit where CI understands test-style failure reports.

## GitHub Actions

The repository contains `integrations/github/code-buster.yml` as a starting workflow. Compile or install a pinned `cb`, run the desired command, preserve its report artifact, and let explicit CI policy determine failure.

### Reusable Action

Code Buster provides a reusable Action from `v0.15.0`. It shares the engine's release tags and downloads a checksum-verified native executable; no separate Action version or repository is needed.

The Action accepts these inputs:

| Input | Contract |
| --- | --- |
| `version` | Optional engine release override; defaults at runtime to the literal `[package].version` in this Action checkout's `Cargo.toml`; ignored with an explicit executable |
| `path` | Repository directory inside `GITHUB_WORKSPACE`, default `.` |
| `executable` | Explicit existing native CB executable; bypasses release download, default-version selection, and release-checksum verification |
| `changed-base` | Optional Git revision; checkout must contain the required history |
| `advisory` | Include advisory details, default `true`; advisory totals remain visible either way |
| `fail-on-issues` | Fail after saving reports for actionable findings, default `true`; setup and analysis errors always fail |

Without `executable`, the Action installs the selected published engine with checksum and version verification. Omit `version` to use the engine matching the Action's release tag. Reports are captured from the CLI's stdout. Code Buster's own source-native CI uses `uses: ./` with an explicit just-built `executable`.

Outputs are `report-directory`, `json-path`, `sarif-path`, `actionable-count`, `advisory-count`, `files-scanned`, `code-lines`, and `cb-version`. Report paths are absolute; the report directory contains available reports and native stderr diagnostics, including failed analyses. Counts distinguish actionable findings from advisories independently of severity. File and code-line counts describe analyzed source, not the entire repository.

Pin a release tag or immutable commit:

```yaml
- uses: actions/checkout@fbc6f3992d24b796d5a048ff273f7fcc4a7b6c09 # v5
  with:
    fetch-depth: 0
- name: Review with Code Buster
  id: code-buster
  uses: tool-bunker/code-buster@v1.0.2
  with:
    advisory: 'true'
    fail-on-issues: 'true'
- name: Preserve reports even when review fails
  if: always() && steps.code-buster.outputs.report-directory != ''
  uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7
  with:
    name: code-buster-reports
    path: ${{ steps.code-buster.outputs.report-directory }}
```

Tags older than `v0.15.0` do not contain the Action metadata.

## Gradle and Maven

Use the supplied examples:

- `integrations/gradle/code-buster.gradle`
- `integrations/maven/code-buster-profile.xml`

Both call the external CLI rather than embedding analyzer internals, keeping the integration boundary stable.

## VS Code tasks

Copy or adapt `integrations/vscode/tasks.json` to expose common analysis commands from the editor.

## Exit codes

Operational errors and policy findings are distinct outcomes. Do not replace exit-code handling with a check for non-empty stdout. Archive the machine report when a CI job fails so coverage, diagnostics, and findings can be reviewed together.
