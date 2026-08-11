# Privacy and data

StageSwap is designed to process video locally on the Windows computer.

## What stays local

- Webcam frames are processed locally.
- Secondary-screen frames are processed locally.
- The saved reference image is stored locally.
- Settings and diagnostic logs are stored locally under `%LocalAppData%\StageSwap`.
- Diagnostic logs are retained for 14 days by default.

Frames are never recorded or uploaded by StageSwap.

## What StageSwap does not do

StageSwap does not:

- connect to or control JW Library;
- read titles, text, or media metadata from the screen;
- transmit audio;
- start Zoom's native screen-sharing mode; or
- silently select a replacement webcam or monitor.

When Auto or Screen mode is active, anything visible on the selected secondary display can appear in Zoom. Check the display before starting a meeting.

## Diagnostic logging

Normal logs contain compact errors, warnings, recovery outcomes, and infrequent lifecycle changes. **Verbose diagnostic logging** adds detailed runtime activity and periodic health checks to help diagnose a problem. It can be enabled from **Settings → Diagnostics** and applies to new activity without restarting the application.

Use **Export logs** only when you are ready to share them. Review the exported file for device names, paths, or other local details before sending it to someone else.

Uninstalling StageSwap removes the application, shortcuts, startup entry, and virtual camera but retains settings, the reference image, and logs. Clear the logs from Diagnostics or remove the remaining `%LocalAppData%\StageSwap` data yourself if you no longer need it.
