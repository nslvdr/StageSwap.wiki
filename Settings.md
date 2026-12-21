# Settings reference

Settings save automatically. Most people configure **Webcam**, **Secondary screen**, and **Reference image** once, then return only when hardware or the JW Library idle view changes.

## General

Use General to:

- reopen the five-step guided setup;
- change the interface language;
- start or stop automatic switching when StageSwap launches;
- enable Start with Windows for the managed installation;
- keep the app running when the dashboard closes to the system tray; and
- control status and update notifications.

The Start with Windows control is unavailable in run-once mode. Run-once mode does not remove or rewrite an existing managed startup entry.

## Webcam

Choose the physical camera Zoom should receive while the presentation screen is idle.

![Webcam settings with the selected physical camera and live preview](assets/settings-webcam.png)

*Use the preview to confirm both device identity and framing before a meeting.*

- Select the intended webcam from the list.
- Refresh the list if the camera was connected after StageSwap started.
- Enable **Crop webcam to 16:9** when a non-wide native image should fill the video frame. Native 16:9 and unknown-aspect signals remain unchanged.

StageSwap remembers one device and does not silently replace it. Eligible driver, invalidation, or stale-frame failures retry the saved webcam up to three times; privacy denial, contention, incompatible formats, and exhausted retries require user action.

## Secondary screen

Choose the display used for JW Library presentations.

![Secondary-screen settings with the selected display and live preview](assets/settings-screen.png)

*The selected preview must show the display whose changes should control Auto mode.*

- **Include mouse cursor** affects new screen captures and reference images; changing it does not rewrite the existing reference.
- **Find the JW Library screen automatically** searches for the display that matches the saved reference at startup, when Settings opens, after the reference changes, and every 30 seconds.
- **Automatically fix screen capture problems** checks only the selected display every 30 seconds and restarts capture after two consecutive black or missing results.
- **Rescan screens** performs an explicit reference search, even when automatic scanning is disabled.

Discovery and recovery are separate. Recovery retries the stored display; it does not pick a replacement after docking, sleep, or a hardware change. HDR and greater-than-8-bit displays are detected but not tone-mapped. Disable HDR before capturing a reference or using automatic matching.

## Reference image

Tell **Auto** what the screen JW Library shows when no media is playing.

![Reference-image settings with the saved idle view, matching controls, and still-image PIP options](assets/settings-matching.png)

*Compare the saved image with today's idle view before changing the similarity threshold.*

- **Capture reference image** opens a live candidate for review and confirmation.
- **Import image…** loads an existing suitable image.
- **Required similarity** controls how closely the current screen must resemble the saved image to count as no media.
- **Reset 98%** restores the default threshold.

### Picture-in-picture

Enable **Use automatically for still images** when a presentation image may remain visible long enough that the Zoom audience should also see the speaker. In **Auto**, StageSwap waits for a non-reference screen to remain visually unchanged, then shows both live feeds. Select **PIP** under **Output mode** to show the configured layout immediately without waiting for the timer.

- Choose 30 seconds, 45 seconds, 1 minute, 2 minutes, or 5 minutes. The default is 45 seconds.
- Choose **Webcam full screen** for a secondary-screen inset, or **Secondary screen full screen** for a webcam inset. Webcam full screen is the default, and this direction applies to automatic and forced PIP.
- Choose **Mini** (320×180), **Medium** (384×216), or **Large** (448×252). Medium is the default.
- Any screen movement restarts the timer. Resumed video exits PIP and returns to the normal full-screen presentation.
- A paused video is visually still and therefore qualifies. Camera, Screen, and PIP modes always remain forced.

The automatic still-image behavior is enabled by default with a 45-second delay, Medium inset, and webcam main view. PIP requires both feeds for the full composition and falls back safely when only one is available.

Leave 98% unchanged until you have confirmed the selected display and captured a clean, current reference. If Auto switches incorrectly, replace a stale reference before adjusting the threshold in small steps.

## Updates

Choose **Stable releases** for the recommended meeting-ready channel. Choose **Beta** only when you accept unfinished changes. StageSwap checks for availability at startup and on demand, but download, verified installation, and restart always require user action.

See [Updates](Updates) for the complete workflow and removal commands.

## Diagnostics

Use Diagnostics when a source is missing, Zoom no longer lists StageSwap, or you need evidence for a bug report.

![Diagnostics settings with component health, restart actions, and logging controls](assets/settings-diagnostics.png)

*Restart the unhealthy component first; reserve Restart all for broader failures.*

- Read the component status and failure guidance before restarting anything.
- Restart the webcam, screen capture, or virtual camera individually.
- Use **Rescan displays** when the saved reference belongs to another connected display.
- Open Windows camera privacy settings when webcam access is denied.
- Enable **Verbose diagnostic logging** only while reproducing a problem; it applies to new activity immediately.
- Use **Export…** to prepare logs, then review them for device names, paths, or other local details before sharing.

Logs are local JSONL files retained for 14 days by default. Frames are not written to the logs.

Next: return to the [meeting checklist](Meetings) or use symptom-based [Troubleshooting](Troubleshooting).
