# How automatic mode works

## Signal path

StageSwap creates one virtual camera for Zoom. Its source is selected from two local video inputs:

- the selected physical webcam; and
- the selected secondary display captured through Windows Graphics Capture.

StageSwap compares the display with a saved JW Library idle reference. It does not connect to JW Library or inspect the meaning of the screen.

## Matching and switching

The default matching behavior is:

| Behavior | Default |
| --- | --- |
| Reference checks | 4 per second (every 250 ms) |
| Webcam selection | 5 matching checks |
| Secondary-screen selection | 3 non-matching checks |
| Transition | Reversible 0.5-second fade |

This debounce prevents a cursor movement, animation, or one unusual frame from causing an immediate switch. With the default timing, a changed display is recognized after about 0.75 seconds and a returned reference is confirmed after about 1.25 seconds.

The **Required similarity** setting controls how closely the live screen must resemble the reference. Start with the default value and adjust it only after checking that the reference was captured from the correct idle view.

![Reference image settings showing the comparison frame and Required similarity](assets/settings-matching.png)

This is the control that tunes the visual comparison. The reference preview should show the same stable idle view that appears on the selected secondary screen when no media is playing.

## What each mode shows

- **Auto** shows the webcam while the selected display matches the reference and the secondary screen when media is detected.
- **Camera** always shows the webcam and ignores the reference image.
- **Screen** always shows the secondary screen and ignores the reference image.

The dashboard and system-tray menu provide the same output-mode choices.

![Dashboard showing the four previews and Auto sending the webcam to Zoom](assets/dashboard-auto-camera.png)

In this deterministic example, the reference preview matches the secondary-screen preview, so the bottom-right Zoom output is the webcam. When the screen differs enough, that same output area changes to the selected screen.

The source frames below are illustrative examples of what Zoom receives in each case:

![Illustrative webcam frame used when the idle reference matches](assets/output-camera-example.png)

*Idle reference matches → the webcam source is sent to Zoom.*

![Illustrative secondary-screen frame used when media is detected](assets/output-screen-example.png)

*Media differs from the reference → the secondary-screen source is sent to Zoom.*

The [visual guide](Visual-guide) collects these examples together with the setup and Diagnostics screens.

## Safe fallbacks

- No valid reference image: Auto stays on the webcam.
- Display unavailable: StageSwap falls back to the webcam.
- Webcam unavailable: StageSwap uses its placeholder/off-screen output until the webcam is available again.
- Automation stopped: StageSwap publishes the fixed black off screen with the centered StageSwap icon.

The virtual camera remains available while automation is stopped.

## Display discovery and recovery

StageSwap looks for the screen containing the saved reference at startup, when Settings opens, after the reference changes, and every 30 seconds by default. A candidate must win two consecutive scans before StageSwap selects it. The selected display is remembered by friendly label, with a secondary-display fallback when the original label is unavailable.

Screen recovery is separate from reference discovery. When **Automatically fix screen capture problems** is enabled, StageSwap checks only the selected display every 30 seconds. Two consecutive near-black or missing-frame checks restart screen capture. Recovery retries the stored display identity; it does not run a general hot-plug or monitor-reselection system.

Use **Rescan screens** when you want an explicit reference search. Rescanning does not restart screen capture.

## Important limitations

- StageSwap does not start Zoom's native screen-sharing mode.
- It does not transmit audio.
- It does not perform OCR or read titles, text, or JW Library state.
- It does not automatically choose a replacement webcam.
- HDR and greater-than-8-bit displays must be disabled for matching and reference capture; StageSwap does not tone-map them.
