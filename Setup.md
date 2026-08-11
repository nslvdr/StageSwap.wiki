# Set up StageSwap

Follow this guide once, from the downloaded executable to a successful camera test in Zoom. Allow about five minutes when the webcam, secondary screen, and JW Library presentation are ready.

## Before you begin

You need:

- a 64-bit Windows 11 computer;
- the webcam Zoom should show when no media is playing;
- the secondary screen used for JW Library presentations; and
- Zoom with camera permission.

Open JW Library and make sure its presentation can appear on the secondary screen. StageSwap provides video only; it does not transmit audio.

## 1. Download safely

1. Open the [official StageSwap releases page](https://github.com/NatanSlvdr/StageSwap/releases/latest).
2. Download `StageSwap_win64_vX.Y.Z.exe` from the latest release.
3. Do not use a copy from an email attachment, file-sharing site, or unofficial mirror.

> [!WARNING]
> Current releases are unsigned. Windows may show an unfamiliar-app warning. Continue only after confirming that the executable came from the official releases page.

## 2. Install or run once

Open the downloaded executable and choose:

| Choice | Use it when… | What changes |
| --- | --- | --- |
| **Install StageSwap** | You plan to use StageSwap for meetings. This is recommended. | Copies the managed app for your user and creates its shortcuts. It also supports Start with Windows and managed updates. |
| **Run once** | You only want a temporary trial. | Runs the downloaded copy without installing the managed app. Start with Windows is unavailable. |

Windows may request administrator approval when the StageSwap virtual camera must be installed or updated. StageSwap uses elevation for that registration step; the normal tray application runs without administrator access.

## 3. Complete guided setup

The five-step guide opens on first use. If you choose **Set up later**, reopen it from **Settings → General → Open guided setup**.

1. **JW Library to Zoom** — review what StageSwap sends to Zoom.
2. **Choose your webcam** — select the physical camera used while the presentation screen is idle.
3. **Choose the secondary screen** — select the display where JW Library presents media.
4. **Capture the reference image** — save the normal no-media view after reviewing the candidate.
5. **Ready for the meeting** — confirm the choices and start automatic switching.

If a preview is missing, stop here and use the matching section in [Troubleshooting](Troubleshooting) before saving a reference image.

## 4. Capture a reliable reference image

The reference image tells **Auto** what the screen looks like when no media is playing.

1. Put the JW Library presentation on the selected secondary screen.
2. Return JW Library to its normal, stable view with no media playing.
3. Move temporary windows, notifications, menus, and pointer overlays away.
4. Confirm that the live **Secondary screen** preview shows the intended display.
5. Select **Capture reference image**.
6. Compare the candidate with the live preview and confirm it only when it is correct.

![Reference capture with the live secondary screen beside the candidate reference image](assets/setup-reference-review.png)

*Review the candidate before saving it; a wrong display or temporary overlay makes automatic switching unreliable.*

A good reference is stable, comes from the selected display, and represents the view JW Library returns to after media ends. If the layout later changes, capture a new reference. **Settings → Reference image → Import image…** can use an existing suitable image.

## 5. Select StageSwap in Zoom

1. Open Zoom camera settings or the meeting camera menu.
2. Select **Stageswap Camera**.
3. Return to StageSwap and choose **Auto** under **Output mode**.
4. Select **Start automatic switching**.
5. Watch **Zoom output**, then start and stop a piece of media in JW Library.

## Setup success checklist

Setup is complete when all of these are true:

- **Webcam** shows the intended physical camera.
- **Secondary screen** shows the JW Library presentation display.
- **Reference image** shows the stable no-media view.
- **Zoom output** shows the webcam while the live screen matches the reference.
- **Zoom output** changes to the secondary screen after media appears.
- **Zoom output** returns to the webcam after the idle view is stable again.
- Zoom has **Stageswap Camera** selected.

> [!WARNING]
> Anything visible on the selected secondary screen can appear in Zoom while **Auto** or **Screen** is active. Check the display before starting a meeting.

Next: use the repeatable [meeting checklist](Meetings). If a check fails, go to [Troubleshooting](Troubleshooting).
