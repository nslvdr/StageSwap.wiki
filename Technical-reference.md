# Technical reference

This page records exact user-visible behavior and deliberate limits for support and advanced troubleshooting. Normal setup does not require it.

## Video contract

- Internal and published frames are immutable CPU BGRA at **1280×720 and 30 fps**.
- Composition uses aspect-fit scaling with black letterboxing.
- An optional centered 16:9 webcam crop uses the native aspect ratio. Native 16:9 and unknown-aspect signals remain unchanged.
- The virtual camera prefers RGB32 1280×720 at 30 fps.
- NV12 720p remains available for Windows Camera and Zoom compatibility and uses limited-range BT.601 metadata.
- 1080p is intentionally excluded.
- Stopped automation and an absent or stale app publisher produce the canonical black StageSwap off frame with a centered icon.

## Automatic matching and output

The selected screen is compared with the saved reference every 250 ms.

| Behavior | Default |
| --- | --- |
| Similarity required for a match | 98% |
| Consecutive matches to select webcam | 5 |
| Consecutive mismatches to select screen | 3 |
| Source transition | Reversible 500 ms blend |
| Still-image PIP | Enabled; 45 seconds; webcam main |
| PIP geometry | Medium 384×216 by default; Mini 320×180 and Large 448×252; 16 px bottom-left margin; 12 px corners |

At the default interval, a changed display requires about 0.75 seconds of consistent mismatch and a returned reference requires about 1.25 seconds of consistent matching. A reading in the opposite direction resets the active debounce counter.

Fallback behavior is:

- missing or invalid reference → webcam;
- unavailable secondary screen → webcam;
- unavailable webcam → configured missing-source placeholder;
- stopped automatic switching → canonical off screen.

Forced **Camera**, **Screen**, and **PIP** modes ignore the reference decision. Forced PIP uses the configured main view immediately when both sources are ready and falls back to the available single source otherwise.

When still-image PIP is enabled, Auto also compares each valid 160×90 grayscale sample with the previous stable non-reference sample. Exact visual stability for the selected 30-second, 45-second, 1-minute, 2-minute, or 5-minute delay activates PIP. Motion, a reference match, near-black or missing capture, unavailable webcam, configuration changes, stopped automation, or a forced mode resets the interval. A paused video cannot be distinguished from an image and qualifies. Entering and leaving PIP uses a reversible 500 ms blend.

## Display selection and discovery

StageSwap remembers the selected display by friendly label. Startup restores the first exact label match, otherwise the first non-primary display, or the sole primary display when no secondary exists.

Reference discovery runs:

- at startup;
- when Settings opens;
- after the reference image changes;
- every 30 seconds by default; and
- when the user explicitly rescans.

The highest score above the threshold must win twice before selection changes. Discovery runs without pausing output. Disabling automatic discovery cancels unfinished automatic results; explicit rescan remains available and still performs confirmation.

## Selected-screen recovery

Black-or-unavailable recovery is independent of reference discovery. When enabled, it samples only the selected capture every 30 seconds.

A thumbnail is near-black when at least 99% of pixels have luma at or below 16. A missing sample means the selected capture has no session-valid frame; an unchanged but visible frame is not missing. Two consecutive failed checks in any combination restart capture. A valid non-black check, monitor change, setting change, or restart resets the confirmation.

If the selected display remains absent, scheduled checks continue retrying its stored identity. Recovery does not enumerate, rescan, or select another monitor.

HDR and greater-than-8-bit displays are detect-and-warn only. StageSwap does not tone-map them, and reference capture and automatic matching remain unavailable until HDR is disabled.

## Webcam input and recovery

Media Foundation prefers progressive RGB32 1280×720 at 30 fps, then safely falls back through compatible RGB32, NV12, YUY2, and MJPEG modes. Input is copied row-aware and normalized into the fixed BGRA contract.

Configuration retains one Media Foundation device identity. Device invalidation, eligible driver failure, and stale capture retry that same webcam after 500 ms, 1 second, and 2 seconds. A retry succeeds only after a fresh frame arrives.

Privacy denial, contention, unsupported formats, incompatible media-type changes, and exhausted retries require explicit user action. StageSwap never silently substitutes another webcam.

## Runtime and responsiveness

- Output uses monotonic deadline pacing at 30 fps without catch-up bursts.
- Runtime communication uses bounded synchronous channels; settings and output-mode updates coalesce, while actions stay ordered.
- Named-pipe publishing retains the latest frame rather than building a queue for a slow consumer.
- Dashboard previews use latest-only conversion workers and display-sized textures.
- The output clock and FPS measurements continue independently while the dashboard is hidden.

## Local data and logs

- Configuration schema: **1**
- User data root: `%LocalAppData%\StageSwap`
- Reference image: local PNG
- Diagnostic logs: local JSONL, retained for 14 days by default
- Frames: never recorded or uploaded by StageSwap

Verbose logging adds recurring activity and periodic health checks only after the setting changes. It does not rewrite existing logs.

## Updates and deployment

The Updates page checks the public GitHub Releases API once at startup and on explicit requests. Stable ignores prereleases; Beta accepts stable and prerelease tracks. Download, installation, and restart always require user action.

Candidates must agree with release metadata, the versioned x64 filename, the SHA-256 sidecar, and any supplied GitHub digest. Replacement retains the previous executable until the new instance reports ready and rolls back startup failure.

The downloaded executable can run once or install per user. Elevation is requested only when the machine-wide virtual-camera payload registration needs changing; the tray app runs unelevated. Cleanup and uninstall preserve user data and operate only on StageSwap-owned deployment resources.

## Deliberate limits

StageSwap has no:

- audio path or Zoom screen-sharing control;
- 1080p or dynamic output-format management;
- HDR tone mapping;
- continuous webcam discovery or automatic replacement webcam;
- general display hot-plug discovery or automatic replacement monitor;
- persisted physical-monitor identity;
- docking or sleep/resume recovery;
- D3D device recreation;
- automatic camera-contention resolution;
- OBS integration or kernel driver.

Webcam and screen recovery retry only the stored device identities. Other failures retain explicit restart or selection paths.

## Project status

Pull requests are not currently accepted. Submit reproducible problems through the [StageSwap issue tracker](https://github.com/nslvdr/StageSwap/issues) after following the [diagnostic-report checklist](Troubleshooting#collect-a-useful-diagnostic-report).

Next: return to [Home](Home), [Settings](Settings), or [Troubleshooting](Troubleshooting).
