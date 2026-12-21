# Understand the dashboard

The dashboard answers three questions: Are both sources ready? What does StageSwap think is happening? What is Zoom receiving?

![StageSwap dashboard with webcam, secondary-screen, reference-image, Zoom-output, health, and control areas](assets/dashboard-auto-camera.png)

*The active source is highlighted, while Zoom output shows the frame currently published to the virtual camera.*

## Four previews

| Preview | What it means | What to check |
| --- | --- | --- |
| **Webcam** | The selected physical camera after crop and normalization | Correct device, live picture, useful framing |
| **Secondary screen** | The display StageSwap watches | Correct display, JW Library visible, no private content |
| **Reference image** | The saved no-media view used by **Auto** | Same layout as the current JW Library idle view |
| **Zoom output** | The frame being published to **Stageswap Camera** | The picture you expect Zoom to receive |

A missing preview means that source is not ready. The active-source treatment shows which live input is currently feeding the output, including during a transition.

## Status and health

The status area reports the current output decision, such as no media or media detected. Component health covers the webcam, secondary screen, Zoom output publisher, and media detection.

When one component needs attention:

1. Check its matching preview.
2. Open **Settings → Diagnostics** for the failure detail.
3. Restart only that component first.
4. Use **Restart all** only when several components are unhealthy or a focused restart does not help.

The FPS values belong to the always-running pipelines, not to dashboard animation. They remain meaningful after the dashboard has been hidden in the system tray.

## Main controls

- **Start automatic switching / Stop automatic switching** — starts or stops live publishing. Stopped output is the StageSwap off screen.
- **Output mode: Auto / Camera / Screen / PIP** — chooses automatic detection, forces one source, or immediately forces the configured picture-in-picture layout.
- **Capture reference image** — opens capture, review, and confirmation; it does not replace the saved image without confirmation.
- **Rescan screens** — searches connected displays for the saved reference and requires the same winning display twice.
- **Settings** — opens General, Webcam, Secondary screen, Reference image, Updates, and Diagnostics.

## What the dashboard does not control

Hiding the window does not pause output, detection, capture, or FPS measurement. StageSwap can continue in the system tray. Closing or hiding the dashboard is therefore different from **Stop automatic switching** and **Exit StageSwap**.

Next: follow the [meeting checklist](Meetings), review all [Settings](Settings), or fix an unhealthy component with [Troubleshooting](Troubleshooting).
