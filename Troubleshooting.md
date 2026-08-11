# Troubleshooting

Start with the question closest to what you see. Use the first action in that answer before restarting everything.

## Why does StageSwap not appear in Zoom?

1. Confirm that StageSwap is installed, not only being run once.
2. Open **Settings → Diagnostics** and select **Restart virtual camera**.
3. Close and reopen Zoom's camera settings.
4. Select **Stageswap Camera** again.

If the camera still does not appear, select **Restart all**. Close other applications that may be using the camera pipeline while testing.

## Why is the webcam missing or blank?

Open **Settings → Webcam** and confirm the intended camera is selected. Refresh the camera list if it was connected after StageSwap started. Check Windows camera privacy permissions and close other applications that may be using the webcam. Then use **Restart webcam** in **Diagnostics**.

StageSwap does not silently replace the saved webcam with another camera. If the saved camera is unavailable, reconnect it or select the intended camera again.

## Why is the secondary screen black or unavailable?

1. Confirm that the selected display is connected and visible in **Settings → Secondary screen**.
2. Make sure JW Library is open on that display.
3. If the display uses HDR or 10-bit color, disable it in Windows Display settings.
4. Select **Restart screen capture** in **Diagnostics**.
5. Enable **Automatically fix screen capture problems** if the selected display sometimes becomes black.

Use **Rescan displays** if the saved reference belongs to another connected display. Automatic recovery retries the selected display; it does not choose a replacement monitor after a docking or hardware change.

## Why does Auto switch at the wrong time?

Return JW Library to the normal view with no media playing and compare it with **Reference image**. Capture a new reference if the layout changed. Check whether the cursor was included in the saved image, then adjust **Required similarity** only in small steps.

StageSwap waits for consistent readings, so a cursor movement or brief animation should not normally cause an immediate switch.

## Why am I seeing the StageSwap off screen?

The off screen is expected when automatic switching is stopped or when the publisher has no current frame.

1. Select **Start automatic switching**.
2. Check the **Webcam** and **Secondary screen** previews.
3. Check **Virtual camera** in **Settings → Diagnostics**.
4. Restart the unhealthy component, then use **Restart all** only if necessary.

## Why did the selected display change after reconnecting hardware?

StageSwap remembers the selected display. Open **Settings → Secondary screen**, choose the intended display again, and capture a new reference if the normal view changed.

StageSwap does not provide general docking, sleep/resume, or automatic monitor-reselection recovery.

## How do I collect logs for a report?

1. Open **Settings → Diagnostics**.
2. Turn on **Verbose diagnostic logging**.
3. Reproduce the problem once.
4. Select **Export…**.
5. Include the exported file, StageSwap version, Windows version, selected webcam, selected display, and the steps that reproduced the problem.

Review the exported file for device names, paths, or other local details before sharing it. Do not attach camera or display frames unless you have checked them for private information.

If the answers above do not solve the problem, open an issue in the [StageSwap repository](https://github.com/NatanSlvdr/StageSwap/issues) and include the details from the report checklist.
