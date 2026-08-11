# Troubleshooting

## StageSwap does not appear as a camera in Zoom

1. Confirm that StageSwap was installed, not only run once, if Windows needs the virtual camera registered.
2. In **Settings → Diagnostics**, select **Restart virtual camera**.
3. Close and reopen Zoom's camera settings, then select **StageSwap** again.
4. If another application is holding the camera list or camera pipeline, close it temporarily and retry.

If the virtual camera still needs attention, use **Restart all** and check the activity details.

![Diagnostics page with virtual-camera and component restart controls](assets/settings-diagnostics.png)

The health list distinguishes the webcam, screen capture, virtual camera, and media detection, so you can restart the failing component instead of restarting everything first.

## The webcam is unavailable or shows no image

- Confirm that the correct webcam is selected in **Settings → Webcam**.
- Select **Refresh camera devices** and choose the camera again if Windows changed its availability.
- Check Windows camera privacy permissions.
- Close applications that may be using the webcam, then select **Restart webcam**.

StageSwap retries the saved webcam for transient invalidation or driver failures, but it does not silently replace it with another camera. Unsupported formats, privacy denial, contention, and exhausted retries require an explicit selection or restart.

## The secondary screen is black or unavailable

- Confirm that the selected display is connected and visible in **Settings → Screen**.
- Disable HDR or 10-bit color on that display in Windows Display settings.
- Select **Restart screen capture** in Diagnostics.
- Enable **Automatically fix screen capture problems** if the selected display sometimes becomes black or unavailable.
- Use **Rescan displays** if the saved reference belongs to a different screen.

Automatic recovery retries the stored selected display. It does not select a replacement monitor after a docking or hardware change.

## Auto mode switches at the wrong time

1. Return JW Library to its normal idle view with no media playing.
2. Capture a new reference image and confirm it.
3. Check whether the mouse cursor was included when the reference was captured.
4. Adjust **Required similarity** in small steps.

Auto mode intentionally waits for several matching or non-matching checks. A cursor, animation, or small rendering difference should not normally switch the output immediately.

## The output is the StageSwap off screen

The off screen is expected when automation is stopped or when the virtual-camera publisher is not receiving a live frame. Select **Start automatic switching**, then check the webcam, screen, and virtual-camera statuses in the dashboard.

If a component remains unhealthy, use the individual restart action first, then **Restart all** if needed.

![Dashboard showing the live Zoom output preview and source previews](assets/dashboard-auto-camera.png)

The bottom-right preview is the frame currently published to Zoom. Compare it with the webcam and secondary-screen previews to see which source is active.

## The saved display is missing after reconnecting hardware

StageSwap remembers the display by friendly label and retries the stored selection for screen recovery. If Windows assigns a different identity after a hardware change, open **Settings → Screen** and choose the display again, then capture a new reference if necessary.

StageSwap does not provide general hot-plug, sleep/resume, docking, or automatic monitor-reselection recovery.

## Collecting logs for a report

1. Open **Settings → Diagnostics**.
2. Enable **Verbose diagnostic logging**.
3. Reproduce the problem once.
4. Select **Export logs** and include the exported file with the StageSwap version, Windows version, selected webcam, selected display, and the steps that reproduced the issue.

Logs are local JSONL files and are retained for 14 days unless cleared earlier.

If you still need help, open an issue in the [StageSwap repository](https://github.com/NatanSlvdr/StageSwap/issues) without attaching camera or display frames unless you have checked them for private information.
