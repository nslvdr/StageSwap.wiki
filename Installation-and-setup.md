# Installation and setup

## Before you begin

StageSwap is designed for a 64-bit Windows 11 computer with:

- a webcam;
- a secondary display used for JW Library presentations; and
- Zoom, with permission to use a camera.

The StageSwap virtual camera outputs 1280×720 video at 30 fps. It does not carry audio.

## Install or run once

1. Download the latest `StageSwap_win64_vX.Y.Z.exe` from the [official releases page](https://github.com/NatanSlvdr/StageSwap/releases/latest).
2. Open the downloaded file.
3. Choose **Install StageSwap** for the managed per-user installation, or choose **Run once** to try the downloaded copy without installing it.
4. Approve the administrator prompt when requested. Elevation is used to add or update the virtual-camera component; normal launches run without administrator access.

Current releases are unsigned, so Windows may show a security warning. Continue only when the file came from the official StageSwap releases page.

## Complete the guided setup

On a fresh installation, StageSwap opens a five-step guided setup. It walks through:

1. what StageSwap sends to Zoom;
2. choosing the webcam;
3. choosing the secondary screen;
4. capturing the JW Library idle reference; and
5. preparing Zoom.

You can choose **Set up later** and reopen the guide from **Settings → General → Open guided setup**.

## Choose the webcam and secondary screen

Select the physical webcam that Zoom should see when no media is playing. Then select the secondary screen on which JW Library presents media.

Use **Settings → Webcam** and **Settings → Screen** to change these choices later. StageSwap remembers the selected devices; it does not silently substitute a different webcam when the saved one is unavailable.

If the secondary screen uses HDR or 10-bit color, disable HDR in Windows Display settings before capturing a reference or using automatic matching. StageSwap detects this condition but does not tone-map it.

The two selection pages show the preview beside the saved device choice:

![StageSwap Webcam settings while choosing the camera](assets/settings-webcam.png)

![StageSwap Secondary screen settings while choosing the display](assets/settings-screen.png)

## Capture the reference image

1. Open the JW Library presentation on the selected secondary screen.
2. Leave it on the normal, idle view with no media playing.
3. Make sure the expected centered text and gray square are visible.
4. Select **Capture reference image**.
5. Review the captured image and confirm it.

The image is saved only after confirmation. You can also import an image from **Settings → Matching**. The reference is a visual comparison target; StageSwap does not use OCR or read JW Library content.

![Guided setup reference-capture step](assets/setup-reference-review.png)

The [visual guide](Visual-guide) includes more screenshots of the dashboard and Settings pages.

## Select StageSwap in Zoom

1. Open Zoom's camera settings or meeting controls.
2. Select **StageSwap** as the camera.
3. Return to StageSwap and select **Start automatic switching**.

When the idle reference is detected, Zoom shows the webcam. When the screen changes enough to indicate media, Zoom shows the secondary screen.

![StageSwap dashboard after setup, with the webcam selected for Zoom output](assets/dashboard-auto-camera.png)

The bottom-right **Zoom output** preview is the useful confirmation: it shows the frame that the StageSwap virtual camera is currently publishing.

## After setup

The dashboard shows previews for the webcam, secondary screen, reference image, and Zoom output. It also shows component health and the active output mode.

You may close the dashboard to the system tray while StageSwap continues running. Fully exiting the application stops capture; the installed virtual camera remains available and publishes the StageSwap off screen until the application starts again.

## Update or remove StageSwap

To update, open a newer downloaded build and confirm the replacement. Existing settings and the reference image are retained.

To remove StageSwap, exit it from the system tray, open PowerShell in the folder containing the downloaded executable, and run:

```powershell
.\StageSwap_win64_vX.Y.Z.exe --uninstall
```

This removes the installed application, shortcuts, startup entry, and virtual camera. Settings, references, and logs are retained. Use `--cleanup` when you only want to remove StageSwap's deployment resources while keeping the managed application and user data.
