# Setup

Follow this page once, from the downloaded file to a successful test in Zoom.

## Before you begin

Have these ready:

- a 64-bit Windows 11 computer;
- the webcam you want to show when no media is playing;
- the secondary screen used for JW Library presentations; and
- Zoom with permission to use a camera.

StageSwap provides video only. It does not send audio.

## Install or try StageSwap once

1. Download the latest `StageSwap_win64_vX.Y.Z.exe` from the [official releases page](https://github.com/NatanSlvdr/StageSwap/releases/latest).
2. Open the downloaded file.
3. Choose **Install StageSwap** for the normal per-user installation. Choose **Run once** if you want to try the downloaded copy without installing it.
4. Approve the administrator prompt if Windows asks. This is used to add or update the StageSwap camera; normal launches do not require administrator access.

> [!WARNING]
> Current releases are unsigned. Continue only when the executable came from the official StageSwap releases page.

## Complete the guided setup

On a fresh installation, StageSwap opens the guided setup. You can select **Set up later** and reopen it from **Settings → General → Open guided setup**.

The five steps are:

1. **JW Library to Zoom** — see the simple signal path.
2. **Choose your webcam** — select the physical camera Zoom should see when the presentation screen is idle.
3. **Choose the secondary screen** — select the display on which JW Library presents media.
4. **Capture the reference image** — show the normal idle view and capture it for review.
5. **Ready for the meeting** — confirm the choices and prepare Zoom.

## Capture the reference image carefully

The reference image is the picture StageSwap expects when no media is playing. It is the starting point for **Auto** mode.

1. Open the JW Library presentation on the selected secondary screen.
2. Return it to its normal, idle view with no media playing.
3. Check that the live **Secondary screen** preview shows the expected view.
4. Select **Capture reference image**.
5. Review the candidate and confirm it only when it looks right.

![StageSwap reference capture shows the live secondary screen beside the candidate reference image](assets/setup-reference-review.png)

The saved image should be stable and should come from the selected display. If you captured the wrong display or the wrong JW Library view, capture it again. You can also use **Import image…** from **Settings → Reference image**.

## Finish in Zoom

1. Open Zoom's camera settings or meeting controls.
2. Select **Stageswap Camera** as the camera.
3. Return to StageSwap and select **Start automatic switching**.
4. Check the **Zoom output** preview.

Setup is complete when the output preview shows the webcam with the idle reference visible, and the secondary screen when the presentation view changes because media is playing.

> [!WARNING]
> Anything visible on the selected secondary screen can appear in Zoom while **Auto** or **Screen** is active. Check the display before starting a meeting.

For the short repeatable routine before a meeting, see [Meetings](Meetings). For a problem during setup, see [Troubleshooting](Troubleshooting).
