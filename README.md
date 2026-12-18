# Standalone Swarm Builder

**Repository:** `davealone69-gif/Swarm-builder-Emeg-`  
**Default branch:** `main`  
**Source commit reviewed:** `9af580e0489fe9818ce64d7c86768569e6791f72`  
**Review date:** 2026-12-19

## Purpose

This repository is an Android-first shell intended to recover and operationalise the proven web-based Swarm Builder workflow. Its goal is a text-to-build pipeline that inspects existing repositories, reuses working code, integrates complete dependency chains, builds, reads failures and repeats until verified or blocked.

The repository currently contains a **small Android skeleton and a partial engine contract**, not a working Android project builder.

## Source inventory

The main branch contains 12 tracked files:

- Android Compose `MainActivity.kt`.
- `BuildRequest.kt` and `BuildPipeline.kt`.
- `SwarmCore.kt` with module registration, routing, bounded retries and an in-memory experience score.
- Root/app Gradle configuration.
- `BUILD_PROMPT.md` and a full-audit workflow.

## Critical wiring finding

The current `MainActivity.kt` Build button only updates the UI status text:

> Request accepted. Swarm planning engine is next to be connected.

It does not call `BuildPipeline`, inspect a repository, create files, run Gradle or verify an APK.

`BuildPipeline.run()` forwards a request to `SwarmCore.execute()`, but the reviewed app does not register a real workspace/build module. `SwarmCore` therefore has no demonstrated adapter capable of inspecting project files or executing a build. Its default experience store is in-memory only.

The build prompt describes the intended workflow; it is not executable implementation.

## Honest verification status

| Area | Status | Evidence boundary |
|---|---|---|
| Android Compose shell | **REAL + VERIFIED (source inspection)** | MainActivity and Material 3 UI source exist. |
| Build request/pipeline contracts | **PARTIAL** | Data and orchestration classes exist. |
| Swarm module routing/retry foundation | **PARTIAL** | Interfaces and in-memory scoring exist; no real module registered. |
| Build button wired to pipeline | **MISSING** | Button only changes displayed status text. |
| Repository inspection and donor reuse | **MISSING** | No GitHub/repository discovery implementation in this Android source. |
| Gradle execution and APK/AAB output | **MISSING** | No workspace/build adapter exists. |
| Build-error repair loop | **MISSING** | No compiler feedback or executable repair cycle is wired. |
| Tests | **MISSING from reviewed tree** | No unit or instrumentation tests were found. |
| Reproducible Gradle wrapper | **MISSING** | No wrapper scripts or wrapper JAR in the tracked tree. |
| APK build / device runtime | **UNVERIFIED** | No build or install evidence was obtained. |

## Intended donor relationship

The README and `BUILD_PROMPT.md` identify the working web-based Swarm Builder as the reference implementation and name these downstream Android projects:

- WorkshopManualOrganiser
- AuraAvatarStudio
- MandelaMatrixReimagenator

The engine and its complete dependency chain must be recovered before claiming those projects can be built by this app.

## Next steps

1. Recover and inspect the proven web-based Swarm Builder implementation and dependencies.
2. Implement and register a real, restricted workspace/build module.
3. Wire the Compose Build action to the pipeline and surface real stage output.
4. Add source inspection, safe donor import, Gradle execution, test execution and artifact hashing.
5. Add automated tests for every stage and failure path.
6. Build, install and exercise the Android app before changing its status.

Keep the distinction between a UI shell, a source generator and a real build engine explicit.
