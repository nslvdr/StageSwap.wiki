# Getting started

This page takes you from the downloaded file to a working StageSwap camera in Zoom.

## Before you begin

Have these ready:

- a Windows 11 64-bit computer;
- the webcam you want to show when no media is playing;
- the secondary screen used for JW Library presentations; and
- Zoom with permission to use a camera.

StageSwap does not send audio. It only provides a video camera for Zoom.

## Install StageSwap or try it once

1. Download the latest `StageSwap_win64_vX.Y.Z.exe` from the [official releases page](https://github.com/NatanSlvdr/StageSwap/releases/latest).
2. Open the downloaded file.
3. Choose **Install StageSwap** for the normal per-user installation, or choose **Run once** to try the downloaded copy without installing it.
4. Approve the administrator prompt if Windows asks. This is used to add or update the StageSwap camera; normal launches do not require administrator access.

Current releases are unsigned. Continue only when the file came from the official StageSwap releases page.

## Follow the five setup steps

On a fresh installation, StageSwap opens the guided setup. You can select **Set up later** and reopen it from **Settings → General → Open guided setup**.

| Step | What you do |
| --- | --- |
| 1. JW Library to Zoom | See the simple idea: StageSwap chooses the webcam or presentation screen for Zoom. |
| 2. Choose your webcam | Pick the physical webcam that should appear when no media is playing. |
| 3. Choose the secondary screen | Pick the display used for JW Library presentations. |
| 4. Capture the reference image | Show the normal JW Library view with no media playing, then capture and review it. |
| 5. Ready for the meeting | Confirm the choices, select StageSwap in Zoom, and start automatic switching. |

The setup screens use the same previews as the main dashboard:

![StageSwap guided setup reference-capture step showing the live secondary screen and example reference image](assets/setup-reference-review.png)

*The reference image is saved only after you review and confirm it.*

## Choose the webcam and secondary screen

Use the live previews to confirm that you selected the right devices.

<table>
<tr>
<td valign="top"><img src="assets/settings-webcam.png" alt="Webcam Settings page with the selected webcam preview" width="420"></td>
<td valign="top">
<strong>Webcam</strong><br>
Choose the camera that Zoom should see when the presentation screen is in its normal view. Turn on <strong>Crop webcam to 16:9</strong> only if the camera needs to fill the video frame.
</td>
</tr>
<tr>
<td valign="top"><img src="assets/settings-screen.png" alt="Secondary screen Settings page with the selected display preview" width="420"></td>
<td valign="top">
<strong>Secondary screen</strong><br>
Choose the display on which JW Library presents media. The live preview should show that display before you capture the reference image.
</td>
</tr>
</table>

## Capture the reference image

The reference image is the picture StageSwap expects to see when no media is playing.

1. Open the JW Library presentation on the selected secondary screen.
2. Return it to its normal, idle view with no media playing.
3. Make sure the view is stable and shows the expected centered text and gray square.
4. Select **Capture reference image**.
5. Review the candidate and confirm it.

You can also import an image from **Settings → Reference image**. StageSwap compares the picture visually; it does not read titles or text.

If the reference was captured from the wrong display or the wrong JW Library view, capture it again rather than trying to compensate with the similarity setting.

## Select StageSwap in Zoom

1. Open Zoom's camera settings or meeting controls.
2. Select **StageSwap** as the camera.
3. Return to StageSwap and select **Start automatic switching**.
4. Check the bottom-right **Zoom output** preview before the meeting starts.

![StageSwap dashboard with the webcam currently shown in the Zoom output preview](assets/dashboard-auto-camera.png)

When the idle reference is visible, Zoom should show the webcam. When the screen changes enough to indicate media, Zoom should show the secondary screen.

## Before each meeting

- Start StageSwap and confirm that the selected webcam and secondary screen have a live preview.
- Open JW Library on the selected secondary screen.
- Select **StageSwap** in Zoom.
- Select **Start automatic switching**.
- Look at the **Zoom output** preview and confirm that it shows the expected source.

For everyday controls, see [Using StageSwap](Using-StageSwap). For a problem during setup, see [Troubleshooting](Troubleshooting).
