# Troubleshooting

Start with the symptom that matches what you see. Do the first action in the section before trying a complete restart.

## StageSwap does not appear in Zoom

1. Confirm that StageSwap is installed, not only being run once.
2. Open **Settings → Diagnostics** and select **Restart virtual camera**.
3. Close and reopen Zoom's camera settings.
4. Select **StageSwap** again.

If another application is using the camera list or camera pipeline, close it temporarily and try again. If the camera still does not appear, select **Restart all** and check the health list.

![Diagnostics page showing component health and virtual-camera restart controls](assets/settings-diagnostics.png)

## The webcam is missing or has no picture

- Open **Settings → Webcam** and confirm the correct camera is selected.
- Select the refresh button if the camera was connected after StageSwap started.
- Check Windows camera privacy permissions.
- Close other applications that may be using the webcam.
- Select **Restart webcam** in Diagnostics.

StageSwap does not silently replace your saved webcam with a different one. If the saved camera is unavailable, select the intended camera again after reconnecting it.

## The secondary screen is black or unavailable

- Confirm that the selected display is connected and visible in **Settings → Secondary screen**.
- Make sure JW Library is open on that display.
- Turn off HDR or 10-bit color for the selected display in Windows Display settings.
- Select **Restart screen capture** in Diagnostics.
- Enable **Automatically fix screen capture problems** if the selected display sometimes becomes black.
- Select **Rescan displays** if the saved reference belongs to another screen.

Automatic recovery retries the selected display. It does not choose a replacement monitor after a docking or hardware change.

## Auto mode switches at the wrong time

1. Return JW Library to the normal view with no media playing.
2. Confirm that the **Reference image** shows that same view.
3. Capture a new reference if the layout changed.
4. Check whether the cursor was included in the reference.
5. Adjust **Required similarity** in small steps.

Auto mode intentionally waits for several consistent readings. A cursor or brief animation should not normally cause an immediate switch.

## Zoom shows the StageSwap off screen

The off screen is expected when automatic switching is stopped or when the publisher has no live frame.

1. Select **Start automatic switching**.
2. Check the webcam and secondary-screen previews.
3. Check the **Virtual camera** status in **Settings → Diagnostics**.
4. Restart the unhealthy component, then use **Restart all** only if necessary.

![Dashboard showing the live Zoom output preview and source previews](assets/dashboard-auto-camera.png)

The bottom-right **Zoom output** preview is the frame currently published to Zoom.

## The selected display changed after reconnecting hardware

StageSwap remembers the selected display. Open **Settings → Secondary screen**, choose the display again, and capture a new reference if the normal view changed.

StageSwap does not provide general docking, sleep/resume, or automatic monitor-reselection recovery. See the [Technical reference](Technical-reference) for the exact boundaries.

## Collect logs for a report

1. Open **Settings → Diagnostics**.
2. Turn on **Verbose diagnostic logging**.
3. Reproduce the problem once.
4. Select **Export…**.
5. Include the exported file, StageSwap version, Windows version, selected webcam, selected display, and the steps that reproduced the problem.

Review the exported file for device names, paths, or other local details before sharing it. Do not attach camera or display frames unless you have checked them for private information.

If you still need help, open an issue in the [StageSwap repository](https://github.com/NatanSlvdr/StageSwap/issues).
