# Developer guide

This page is for contributors and maintainers. Most users should start with [Getting started](Getting-started) instead.

StageSwap is a Rust workspace. The main repository is [NatanSlvdr/StageSwap](https://github.com/NatanSlvdr/StageSwap); this wiki repository contains user and project documentation.

## Workspace layout

```text
crates/core/          state machine, frames, detector, and transitions
crates/app/           dashboard, Settings, configuration, and composition
crates/windows/       webcam, screen, deployment, and IPC adapters
crates/media-source/  Media Foundation virtual-camera source DLL
xtask/                packaging, PE validation, and checksums
scripts/              packaging and release-evidence helpers
docs/                 architecture, localization, requirements, and evidence
```

The workspace uses Rust edition 2024 and is pinned to Rust 1.97.1. Platform-independent work can be built and tested on macOS; Windows-specific capture, COM, virtual-camera enumeration, tray behavior, and native dialogs require Windows or the GitHub Actions workflow.

## Local checks

Before pushing changes to `main`, run:

```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace --all-targets
```

For cross-target linting:

```bash
cargo clippy --workspace --all-targets --target x86_64-pc-windows-msvc -- -D warnings
```

## Deterministic UI previews

Launch the real Settings interface with mock cameras, displays, reference imagery, and healthy runtime states:

```bash
cargo run -p stageswap --bin StageSwap -- --ui-preview
```

Choose a page directly with `general`, `webcam`, `screen`, `matching`, `updates`, or `diagnostics`:

```bash
cargo run -p stageswap --bin StageSwap -- --ui-preview updates
```

Setup previews are `setup-1` through `setup-5`. The reference step also accepts `--ui-setup-reference-state captured`, `empty`, `review`, or `missing-screen`. Dialog previews include `dialog-exit`, `dialog-clear-logs`, `dialog-admin`, `dialog-replace-baseline`, `dialog-load-admin-config`, and `dialog-remove-baseline`.

Preview mode uses a temporary configuration directory and does not modify normal StageSwap data.

## Packaging and release

On macOS, the cross-compiled x64 package helper is:

```bash
./scripts/package-x64-macos.sh
```

The authoritative release build runs in GitHub Actions. Releases are unsigned versioned executables with SHA-256 sidecars.

For deeper implementation details, see the [Technical reference](Technical-reference), the repository's [Architecture document](https://github.com/NatanSlvdr/StageSwap/blob/main/docs/ARCHITECTURE.md), and [Requirements traceability](https://github.com/NatanSlvdr/StageSwap/blob/main/docs/REQUIREMENTS_TRACEABILITY.md).
