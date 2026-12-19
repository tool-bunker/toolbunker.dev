---
layout: ../../../../layouts/DocsLayout.astro
title: Commands
description: Reference for Code Buster command families and common global options.
---

# Commands

Reference for Code Buster command families and common global options.

Run `cb --help` to inspect the command surface and global options supported by
the installed version.

## Analysis and review

| Command | Purpose |
| --- | --- |
| `summary` | Repository overview, findings, language counts, coverage, and run manifest |
| `review` | Review findings, changed lines, remediation plans, and structured actions |
| `inspect` | Explain path classification, relationships, and dependency reachability |
| `graph` | Dependency graph |
| `dead` | Unreachable production code and unused dependencies in private packages |
| `duplication` | Repeated source blocks |
| `quality` | Quality gates, scores, complexity, hotspots, and repository structure |
| `rules` | List rules or explain one rule's rationale and remediation |

### Reviewing tests and private code

Run `cb review --include-tests` to check tests for missing verification,
weakened assertions and disabled checks. Inspect the reported test and its
helpers before deciding whether it needs a stronger assertion.

Use `cb review --advisory` to find unused private helpers, oversized
functions and long import chains. Use `cb dead` to check whether private
packages declare dependencies that only tests use.

### Dependency graphs

Use `cb graph` or `cb graph --format json` to inspect dependency labels.
For example, a Dart import can appear as `service.dart` even when the file
lives at `lib/service.dart`.

Starting in Code Buster 1.0.2, text and JSON include conditional Dart imports,
C++ system headers and `#import` directives, and JavaScript runtime imports
such as `require('pkg')`. Dart directives no longer add a stray `;` target.
CB skips exported string values, TypeScript type-only imports, and Python
imports inside docstrings, functions, classes and `TYPE_CHECKING` blocks.

In Python, `import first, second as alias` lists both module names.
A statement such as `from pkg import (one, two)` lists `pkg` once, but
CB checks both names for local dependencies. This can reveal cycles
and change which files CB considers reachable.

In Nim, `import lib/[one, two as alias]` lists `lib/one` and `lib/two`.
The graph also includes `include` directives. Imports under `std/` and
`pkg/` appear as labels without linking to similarly named local files.

Use `cb graph --format mermaid` to see which files those labels resolve to
in the selected source set. External and unresolved
imports produce no arrows. If you configure architecture layers, the diagram
shows dependencies between layers instead.

## Repository operations

| Command | Purpose |
| --- | --- |
| `baseline` | Create, update, migrate, prune, or inspect a finding baseline |
| `fix` | Preview or apply supported safe fixes |
| `init [language] [path]` | Create minimal or language-aware repository configuration |
| `doctor` | Diagnose setup, discovery, and processing |
| `config` | Explain configuration or show selected files |
| `update` | Update Code Buster through its detected installation channel |
| `completions` | Generate shell completion data |
| `version` | Print the runtime version |

## Focused views

Focused views are options on the command that owns their data rather than
separate top-level commands.

| Invocation | Purpose |
| --- | --- |
| `cb review --pr` | Review findings on pull-request lines changed from the branch merge base |
| `cb review --changed-base <revision>` | Review findings on lines changed from a Git revision |
| `cb review --format plan` | Prioritized remediation plan |
| `cb review --format actions` | Structured remediation actions |
| `cb review --only feature-flag --advisory` | Feature-flag lifecycle references |
| `cb quality --score` | Per-file quality scores |
| `cb quality --complexity` | Function and cognitive complexity |
| `cb quality --hotspots` | Concentrated change and maintenance risk |
| `cb quality --structure` | Repository and package structure |
| `cb inspect --related <path>` | Files related to a source path |
| `cb inspect --why <path>` | Why a source path is reachable |
| `cb inspect --path <source> <target>` | Dependency route between two paths |
| `cb rules <rule-id>` | Rule rationale, limitations, and remediation |
| `cb config --files` | Files selected by the resolved configuration |

`duplication` includes grouped duplicate blocks; there is no separate cluster
view.

`cb review --pr` reads the target branch from CI when available, then tries
`origin/HEAD`, `origin/main`, `origin/master`, `main`, and `master`. It reports
an error when no merge base is available. Use `--changed` for staged, unstaged,
and untracked work relative to `HEAD`.

`cb init <profile>` writes a language- or framework-specific policy in the
current directory. Rust and Bevy receive a strict Cargo source boundary, and
Bevy rules activate only after `Cargo.toml` declares Bevy. Python, JavaScript,
TypeScript, Dart, and Java receive conservative source-root policies. Go and C#
are pinned without an imposed directory layout. Add a path to target another
existing directory, for example `cb init bevy <path>`. Plain `cb init [path]`
retains automatic language detection and includes inactive examples for the
main configuration sections.

## Updating Code Buster

`cb update` detects Homebrew, crates.io Cargo, verified native-installer, and
local-source installations. Use `cb update --dry-run` to print the selected
channel and subprocesses without changing the installed executable. An
unrecognized copied executable is not overwritten; the command explains the
supported reinstall choices and exits with status 2.

## Common options

Common options include `--root`, `--language`, `--format`, `--include-tests`,
`--include-examples`, `--include-vendored`, `--all`, `--no-cache`, and
command-specific targets. Prefer `--format json` for automation. Use
`--no-cache` for a one-off uncached run and `--fail-on-issues` when findings
must control the process exit status.

### Focus on one rule

Use the exact rule ID from `cb rules` or a pattern ID defined in your
configuration. For example, run `cb review --only rust-dbg-macro --advisory`
to check for Rust debug output. With `--ingest-sarif`, use the imported
finding’s full ID, such as `external:security-scanner:unsafe-call`.

An unknown built-in or project rule ID exits with status 2 before writing a
report. Check stderr for a suggested spelling. An imported rule can have
zero matches even when its ID is valid.

### Cached line counts

Verbose JSON and NDJSON summaries and reviews reuse per-file code line counts
when the path, language and source match. The counts cover only files selected
for the current scan. Use `--no-cache` to measure them again without reading
or updating the cache.

## Profile rule execution

Run a complete, automatically uncached timing profile:

```sh
cb summary --profile
```

The terminal report sorts independently scheduled rule packs from slowest to
fastest and separates shared analysis from independently measurable rule
checks. Percentages are relative to the measured section so shared work is not
incorrectly assigned to every rule that consumes it.

For structured microsecond measurements:

```sh
cb summary --profile --format json
```

The profile is available for `summary` with text or JSON output. It cannot be
combined with `--cache` or `--cache-dir`.
