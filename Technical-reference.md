# Technical reference

This page collects exact behavior for advanced troubleshooting, support, and integration planning. It is intentionally separate from the main user instructions.

## Video contract

- The internal and published frame contract is immutable CPU BGRA at **1280×720, 30 fps**.
- The compositor uses aspect-fit scaling with black letterboxing.
- A centered 16:9 crop can be applied to non-16:9 webcam input. Native 16:9 and unknown-aspect signals remain unchanged.
- The virtual camera prefers RGB32 1280×720 at 30 fps. NV12 720p remains available for Windows Camera and Zoom compatibility; 1080p is excluded.
- When automation is stopped, or when no current frame is available to the publisher, the canonical black StageSwap off frame with the centered icon is published.

## Inputs and normalization

- The webcam uses Media Foundation tiered negotiation. It prefers progressive RGB32 1280×720 at 30 fps, then safely falls back through compatible RGB32, NV12, YUY2, and MJPEG modes.
- Row-aware copying honors the actual buffer pitch, including padded and negative rows, before normalizing to the fixed BGRA contract.
- The secondary screen uses Windows Graphics Capture and is copied into a CPU frame before composition.
- HDR and greater-than-8-bit displays are detected but not tone-mapped. Reference capture and automatic matching remain unavailable until the selected display is SDR.
- The selected webcam is retained by its saved device identity. StageSwap does not continuously enumerate cameras or silently replace one.

## Detection and transitions

| Behavior | Default |
| --- | --- |
| Reference comparison | Every 250 ms |
| Webcam selection | 5 consecutive matches |
| Screen selection | 3 consecutive mismatches |
| Similarity threshold | 98% |
| Transition | Reversible 500 ms blend |

The default timing recognizes a changed display after about 0.75 seconds and confirms a returned reference after about 1.25 seconds. A new result resets the opposite counter, so one cursor movement or one unusual frame does not switch the source.

Fallback decisions are:

- missing or invalid reference → webcam;
- unavailable secondary screen → webcam;
- unavailable webcam → placeholder/off screen; and
- stopped automation → canonical off screen.

## Display discovery and recovery

Reference discovery runs at startup, when Settings opens, after a reference change, and every 30 seconds by default. It can be limited to explicit rescans. The same winning display must be confirmed twice before selection changes.

The saved display is restored by friendly label, with a secondary-display fallback. This is reference discovery, not a general monitor hot-plug manager.

Black-or-unavailable recovery is independent. When enabled, it samples only the selected display every 30 seconds. Two consecutive near-black or missing-frame checks restart screen capture. The restart retries the stored display identity and does not enumerate or choose a replacement monitor.

Webcam invalidation, driver failure, and stale capture retry the saved webcam at bounded intervals up to three times. Privacy denial, contention, unsupported formats, incompatible type changes, and exhausted retries retain the explicit selection or restart path.

## Output pacing and UI previews

- Output pacing is deadline-based at 30 fps and does not accumulate catch-up frames.
- The runtime uses synchronous bounded channels and no Tokio runtime.
- The publisher retains only the latest frame, so a slow camera consumer cannot create an unbounded queue.
- Dashboard previews use latest-only conversion workers and display-sized textures. The dashboard is not the owner of the output clock.
- FPS counters remain runtime-owned and meaningful while the dashboard is hidden in the system tray.

## Configuration, references, and logs

- Configuration schema: **1**.
- User data directory: `%LocalAppData%\StageSwap`.
- The reference image and configuration are saved locally and atomically.
- Logs use local JSONL files and are retained for 14 days by default.
- Verbose logging adds runtime activity and periodic health checks for troubleshooting; it does not upload frames.

## Updates

- The Updates page checks the public GitHub Releases API once at startup and on explicit requests.
- Stable ignores prereleases; Beta accepts stable and prerelease tracks.
- Downloads, installation, and restart always require user action.
- Version tags, x64 asset names, release metadata, SHA-256 sidecars, and any supplied GitHub digest are verified before installation.
- Replacement uses the same readiness and rollback-safe flow as a manually downloaded executable.

## Deliberate boundaries

StageSwap does not provide:

- general hot-plug or monitor-reselection management;
- sleep/resume or docking recovery;
- GPU-device recreation;
- automatic camera-contention resolution;
- HDR tone mapping;
- persisted physical monitor identity; or
- dynamic output-format management.

For the implementation map and verification evidence, see the repository's [Architecture](https://github.com/NatanSlvdr/StageSwap/blob/main/docs/ARCHITECTURE.md) and [Requirements traceability](https://github.com/NatanSlvdr/StageSwap/blob/main/docs/REQUIREMENTS_TRACEABILITY.md) documents.
