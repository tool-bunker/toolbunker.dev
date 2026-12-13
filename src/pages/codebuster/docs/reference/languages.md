---
layout: ../../../../layouts/DocsLayout.astro
title: Language support
description: Review Code Buster analysis depth and testing status by language family.
---

# Language support

Code Buster recognizes 19 source languages. Related languages are grouped below where they share an analysis adapter or rule family.

Implementation depth and real-world validation are tracked separately. **High**, **Moderate**, and **Foundational** describe analysis depth; they do not mean every construct is understood.

| Language | Depth | Testing status | Main capabilities |
| --- | --- | --- | --- |
| Dart | High | Done | Multi-package workspace graph, callables, broad language rules, Flutter analysis, and analyzer-policy checks |
| C# | High | Done | Project-aware graph, production/test classification, and validated correctness, reliability, security, and style rules |
| Java | High | Done | Validated package cycles, resources, exceptions, concurrency, SQL, cryptography, and serialization rules |
| Nim | Moderate | Needs more testing | Indentation-aware lexical/module analyzer, complete rule-pack wiring, and focused regressions |
| Python | High | Validated on three repositories | FastAPI, HTTPie, and Requests validation covering imports, callables, graph analysis, security, and broad rules |
| C, C++, Objective-C | Moderate | Needs more testing | Dialect gating, includes, callables, safety, and modernization rules |
| Go | Moderate | Validated on three repositories | Gin, Hugo, and Go JOSE validation covering module imports, callables, source roles, concurrency, reliability, security, and advisory precision |
| JavaScript, TypeScript | Moderate | Done | Validated module graph, callables, frontend sinks, Node.js, SQL templates, security, and TypeScript checks |
| Lua, Luau | Moderate | Needs more testing | Module and callable extraction with correctness, runtime, and style checks |
| SQL dialects | Moderate | Needs more testing | Dialect-aware statements, correctness, safety, and maintainability |
| Rust | Moderate | Self-hosted and validated on real repositories | Modules, use edges, callables, Cargo policy, panic and unsafe boundaries, ownership leaks, and shell execution |
| Mojo | Moderate | Needs real-world validation | Imports, callables, current syntax migration, string indexing, and raises contracts |
| Odin | Moderate | Needs real-world validation | Directory-package imports, procedures, and focused panic, pointer, transmute, and initialization rules |
| Wren | Moderate | Needs more testing | Imports, callables, and a dedicated rule pack |
| Shell (sh, Bash, Zsh, Ksh) | Foundational | Focused regressions | Extension and shebang discovery with checks for command execution, destructive removal, temporary-file races, secret arguments, word splitting, and discarded failures |
| CSS | Foundational | Needs more testing | Discovery plus targeted structural and style checks |
| HTML | Foundational | Needs more testing | Discovery, embedded scripts, correctness, and style checks |

Go dependency checks use top-level import declarations. Code Buster 1.0.1
ignores import examples in comments and strings. A package import can trigger
`production-imports-test-code` when only excluded implementations are available.
In a mixed package, an import alone cannot show which helper the caller uses.

Starting in 1.0.2, `production-imports-test-code` points to the first
resolved import of each excluded file. Repeated imports of the same target
in one source file produce one finding.

## Framework profiles

Frameworks are detected independently from source languages. A framework profile reuses its language parser while adding framework-specific detection and rules. Flutter activates on top of Dart; it is not counted as a separate source language.

| Framework | Languages | Detection | Rule coverage |
| --- | --- | --- | --- |
| Bevy | Rust | `bevy` dependency in `Cargo.toml` | Frame-loop allocations, system query conflicts, and ECS performance advisories |
| FastAPI | Python | `fastapi` in recognized Python dependency metadata | Route response contracts, authentication and JWT review, and CORS policy |
| Flutter | Dart | Flutter SDK dependencies in `pubspec.yaml` | Widget lifecycle, build behavior, layout, themes, and shared UI components |
| PixiJS | JavaScript, TypeScript | `pixi.js` or `@pixi/*` dependencies in `package.json` | Ticker allocation hotspots, uncleaned textures/display objects, and render-loop checks |
| React | JavaScript, TypeScript | `react` or `react-dom` dependencies in `package.json` | Async effects, conditional hooks, missing list keys and interval cleanup. The JavaScript and TypeScript HTML sink check also covers JSX. |
| Spring / Spring Boot | Java | Spring dependencies or a Boot parent/plugin in `pom.xml`, `build.gradle`, or `build.gradle.kts` | Async return signatures, scheduled parameters, lifecycle callbacks, and proxy-bypassing self-calls |
| Svelte | HTML | `svelte` or `@sveltejs/kit` in `package.json`; `.svelte` files are recognized as source | Accessible form labels, dynamic `@html`, unkeyed animations, and listener and interval cleanup |

Spring self-invocation findings are advisory by default. Explicit module-scoped AspectJ configuration disables the corresponding proxy checks. Detection binds canonical annotations and recognizes direct stereotypes or resolvable bean factories; dynamic build configuration, composed annotations, and Kotlin or Groovy source are not resolved. Kotlin Gradle build files are supported as project metadata, not as Kotlin source analysis.

`cb config explain` reports detected frameworks. `cb rules <rule>` reports a required framework when a rule belongs to a framework profile.

Use `languages = ["auto"]` for manifest and source-based detection, or list languages explicitly in `code-buster.toml`. Use `cb inspect <path>` when an extension, generated marker, or repository profile produces unexpected classification.

Unsupported source remains visible in the coverage ledger. Code Buster does not silently treat unsupported files as analyzed.
