# Development guide

StageSwap is a Rust workspace. The main repository is [NatanSlvdr/StageSwap](https://github.com/NatanSlvdr/StageSwap); this wiki repository contains the user and project documentation.

## Workspace layout

```text
crates/core/          state machine, frames, detector, and transitions
crates/app/           dashboard, settings, configuration, and composition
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

## UI previews

The deterministic Settings preview can be launched with:

```bash
cargo run -p stageswap --bin StageSwap -- --ui-preview
```

Available pages are `general`, `webcam`, `screen`, `matching`, and `diagnostics`. Setup previews are `setup-1` through `setup-5`; dialog previews are also available. Preview mode uses temporary configuration and does not modify normal StageSwap data.

## Packaging

On macOS, the cross-compiled x64 package helper is:

```bash
./scripts/package-x64-macos.sh
```

The authoritative release build runs in GitHub Actions. Releases are unsigned versioned executables with SHA-256 sidecars.

For deeper implementation details, see the repository's [architecture document](https://github.com/NatanSlvdr/StageSwap/blob/main/docs/ARCHITECTURE.md) and [requirements traceability](https://github.com/NatanSlvdr/StageSwap/blob/main/docs/REQUIREMENTS_TRACEABILITY.md).
