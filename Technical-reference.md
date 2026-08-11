# Technical reference

This page records exact behavior and deliberate limits for support users. It is not required for normal setup or meeting use.

## Output

- Internal and published frames are CPU BGRA at **1280×720, 30 fps**.
- Composition uses aspect-fit scaling with black letterboxing.
- Webcam input can use a centered 16:9 crop for non-wide cameras. Native 16:9 and unknown-aspect signals remain unchanged.
- The virtual camera prefers RGB32 1280×720 at 30 fps. NV12 720p remains available for Windows Camera and Zoom compatibility; 1080p is excluded.
- When automation is stopped, or when no current frame is available, the canonical black StageSwap off frame with the centered icon is published.

## Automatic matching

The selected screen is compared with the saved reference every 250 ms.

| Behavior | Default |
| --- | --- |
| Matches needed to select the webcam | 5 consecutive matches |
| Differences needed to select the screen | 3 consecutive differences |
| Required similarity | 98% |
| Source transition | Reversible 500 ms blend |

With the default settings, a changed display is recognized after about 0.75 seconds and a returned reference is confirmed after about 1.25 seconds. A new result resets the opposite counter.

Fallback behavior is:

- missing or invalid reference → webcam;
- unavailable secondary screen → webcam;
- unavailable webcam → placeholder/off screen; and
- stopped automation → canonical off screen.

## Display discovery and recovery

Reference discovery runs at startup, when Settings opens, after a reference change, and every 30 seconds by default. The same winning display must be confirmed twice before selection changes. The saved display is restored by friendly label, with a secondary-display fallback.

Black-or-unavailable recovery is separate. When enabled, it samples only the selected display every 30 seconds. Two consecutive near-black or missing-frame checks restart screen capture. Recovery retries the stored display and does not enumerate or select a replacement monitor.

StageSwap does not provide general hot-plug management, monitor reselection, sleep/resume recovery, or docking recovery.

## Webcam behavior

Webcam capture prefers progressive RGB32 1280×720 at 30 fps and safely falls back through compatible RGB32, NV12, YUY2, and MJPEG modes. Input is normalized into the fixed BGRA contract.

The saved webcam identity is retained. Device invalidation, driver failure, and stale capture retry that same webcam up to three times. StageSwap does not silently select another camera.

HDR and greater-than-8-bit displays are detected but not tone-mapped. Reference capture and automatic matching remain unavailable until the selected display is SDR.

## Timing and local data

- Output pacing is deadline-based at 30 fps and does not accumulate catch-up frames.
- The runtime uses bounded synchronous channels and retains only the latest published frame.
- Dashboard previews use latest-only conversion workers; the dashboard does not own the output clock.
- Configuration schema is **1**.
- Settings, the reference image, and JSONL diagnostic logs are stored under `%LocalAppData%\StageSwap`.
- Logs are retained for 14 days by default.

## Updates

The Updates page checks the public GitHub Releases API once at startup and on explicit requests. Stable ignores prereleases; Beta accepts stable and prerelease tracks. Downloads, installation, and restart require user action. Release metadata, versioned filenames, SHA-256 sidecars, and any supplied GitHub digest are verified before installation.

## Project status

At the moment, pull requests are not accepted.
