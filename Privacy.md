# Privacy

StageSwap is designed to process video locally on your Windows computer.

![Local-only StageSwap flow showing the webcam and presentation screen staying on the computer before one selected picture reaches Zoom](assets/stageswap-flow.svg)

## What stays on the computer

- Webcam frames are processed locally.
- Secondary-screen frames are processed locally.
- The saved reference image is stored locally.
- Settings and diagnostic logs are stored locally under `%LocalAppData%\StageSwap`.
- Diagnostic logs are retained for 14 days by default.

StageSwap does not record or upload camera or display frames.

## What StageSwap does not do

StageSwap does not:

- connect to or control JW Library;
- read titles, text, or media metadata from the screen;
- transmit audio;
- start Zoom's native screen-sharing mode; or
- silently choose a replacement webcam or monitor.

When Auto or Screen-only mode is active, anything visible on the selected secondary screen can appear in Zoom. Check the display before starting a meeting.

## Diagnostic logs

Normal logs contain compact errors, warnings, recovery outcomes, and important lifecycle changes. **Verbose diagnostic logging** adds more activity while you reproduce a problem.

Enable it from **Settings → Diagnostics**, export the logs when needed, and review them for local details before sharing them.

## Uninstalling

Uninstalling removes the application, shortcuts, startup entry, and virtual camera. It keeps settings, the reference image, and logs so that a later installation can continue where you left off.

Clear logs from Diagnostics, or remove the remaining `%LocalAppData%\StageSwap` data yourself, when you no longer need it.

For exact storage, output, and logging details, see the [Technical reference](Technical-reference).
