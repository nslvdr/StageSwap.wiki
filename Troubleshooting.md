# Troubleshooting

Start with the symptom you can see. Keep automatic switching stopped while changing devices or references, and restart only the affected component first.

## Stageswap Camera does not appear in Zoom

1. Confirm that you chose **Install StageSwap**, not **Run once**. If needed, reopen the official executable and install it.
2. Open **Settings → Diagnostics** and check **Virtual camera**.
3. Select **Restart virtual camera**.
4. Close and reopen Zoom's camera settings.
5. Select **Stageswap Camera** again.

If it is still missing, exit applications that may be holding the camera pipeline, use **Restart all**, and restart Zoom. A Windows administrator prompt may appear if camera registration needs repair.

## The webcam is missing, frozen, or blank

1. Open **Settings → Webcam** and confirm the intended device is selected.
2. Refresh the camera list if it was connected after StageSwap started.
3. Check Windows camera privacy permission for desktop applications.
4. Close Zoom, Teams, browser tabs, or camera utilities that may have exclusive access while testing.
5. Open **Diagnostics** and select **Restart webcam**.

StageSwap retries some invalidation, driver, and stale-frame failures on the saved webcam up to three times. It does not silently choose another camera. Reconnect or explicitly select the intended device if its identity changed.

## The secondary screen is black, missing, or unavailable

1. Confirm that Windows detects the display and that it is selected in **Settings → Secondary screen**.
2. Confirm that its preview shows the JW Library presentation.
3. Disable HDR, advanced color, or greater-than-8-bit output for that display in Windows Settings.
4. Select **Restart screen capture** in **Diagnostics**.
5. Enable **Automatically fix screen capture problems** if the saved display sometimes becomes black or unavailable.

Automatic recovery checks only the selected display and restarts after two failed samples. It does not enumerate or choose a replacement.

## Auto chooses the wrong source

First identify the direction of the mistake:

| Symptom | Check first |
| --- | --- |
| Webcam remains visible while media plays | Make sure **Secondary screen** shows the correct display and **Reference image** is not a media frame |
| Screen remains visible after media ends | Return JW Library to the exact no-media view and compare it with **Reference image** |
| Output changes because of menus, notifications, or the pointer | Capture a clean reference without temporary overlays; review the cursor setting |
| Output changed after a JW Library layout update | Capture and confirm a new reference image |

Keep **Required similarity** at 98% while checking the display and reference. Adjust it only in small steps after those are correct. StageSwap samples every 250 ms and waits for consistent results, so changes are not instantaneous.

## The StageSwap off screen appears

The off screen is expected while automatic switching is stopped and whenever the app publisher is absent.

1. Select **Start automatic switching**.
2. Check **Webcam**, **Secondary screen**, and **Zoom output** on the dashboard.
3. Check **Zoom output** on the dashboard and **Virtual camera** in **Diagnostics**.
4. Restart the unhealthy component.
5. Use **Restart all** only if focused recovery does not help or several components are unhealthy.

If StageSwap has exited, start it again. The installed virtual camera remains available and generates the off screen until the app publisher returns.

## The selected display changed or no longer works after reconnecting hardware

Open **Settings → Secondary screen**, select the intended display again, and capture a new reference if its idle view or placement changed. Use **Rescan screens** when the saved reference is visible on another connected display.

StageSwap restores displays by friendly label with a secondary-display fallback. It does not provide general hot-plug management, physical-monitor identity, docking recovery, sleep/resume recovery, or automatic replacement-monitor selection.

## An update is unavailable or fails

1. Open **Settings → Updates** and verify the selected channel.
2. Select **Check for updates**.
3. Stable ignores prereleases; Beta accepts stable and prerelease versions.
4. Confirm that Windows has internet access to GitHub.
5. If installation fails, keep the existing version running and retry later or download the newer executable from the [official releases page](https://github.com/NatanSlvdr/StageSwap/releases/latest).

StageSwap verifies release metadata, filename, SHA-256 information, and any supplied GitHub digest before installation. It retains the previous executable until the replacement reports ready and rolls back a failed startup.

## Collect a useful diagnostic report

1. Open **Settings → Diagnostics**.
2. Enable **Verbose diagnostic logging**.
3. Reproduce the problem once.
4. Select **Export…**.
5. Disable verbose logging unless you need to continue testing.
6. Review the export for device names, paths, or other local details.

Include these details in a [GitHub issue](https://github.com/NatanSlvdr/StageSwap/issues):

- StageSwap version and update channel;
- Windows version;
- selected webcam and display type;
- exact steps to reproduce;
- what you expected and what happened; and
- the reviewed diagnostic export, when relevant.

Do not attach camera or display frames without checking them for private information. StageSwap does not record frames, so any screenshot must be created and reviewed by you.

Next: review [Settings](Settings), [Privacy](Privacy), or the exact [Technical reference](Technical-reference).
