# Dashboard

The dashboard shows the sources StageSwap can use, the reference it is comparing, and the picture currently being published to Zoom.

![StageSwap dashboard showing the webcam, secondary screen, reference image, Zoom output, health, and controls](assets/dashboard-auto-camera.png)

## The four previews

- **Webcam** — the selected physical camera.
- **Secondary screen** — the display StageSwap is watching for changes.
- **Reference image** — the saved idle view used by **Auto** mode.
- **Zoom output** — the frame currently being published to the StageSwap camera. This is the preview to trust when checking what Zoom should receive.

The active source is marked around the relevant preview. A missing preview means that source is not currently ready.

## Components health

The health area shows whether the **Webcam**, **Secondary screen**, **Zoom output**, and **Media detection** are ready. If one is unhealthy, start with the matching source preview before restarting everything.

## Main controls

- **Start automatic switching** or **Stop automatic switching** starts or stops publishing the live result.
- **Output mode** chooses **Auto**, **Camera**, or **Screen**.
- **Capture reference image** opens the review flow for a new idle reference.
- **Rescan screens** looks for the display that matches the saved reference.
- **Settings** opens device, matching, update, and diagnostic controls.

The dashboard is not the only place to check the output. When the window is hidden in the system tray, StageSwap continues publishing at its normal rate.

For the routine before a meeting, see [Meetings](Meetings). For a missing preview or unhealthy component, see [Troubleshooting](Troubleshooting).
