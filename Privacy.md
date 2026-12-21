# Privacy and local data

StageSwap processes webcam and screen video locally on the Windows computer. It does not record or upload frames.

## What can reach Zoom

Zoom receives the video published by **Stageswap Camera**:

- the webcam in **Camera** mode;
- the selected secondary screen in **Screen** mode;
- either source according to reference matching in **Auto** mode, or both live sources when configured still-image PIP is active; or
- the StageSwap off screen when automatic switching is stopped or the app publisher is absent.

> [!WARNING]
> Anything visible on the selected secondary screen can appear in Zoom while **Auto** or **Screen** is active. Close private content and check both **Zoom output** and Zoom's camera preview before a meeting.

StageSwap does not transmit audio. Zoom handles any microphone or meeting audio separately.

## What stays on the computer

| Data | Purpose | Location or lifetime |
| --- | --- | --- |
| Webcam and screen frames | Live detection, preview, composition, and publishing | Memory only; not recorded by StageSwap |
| `reference.png` | Saved no-media view used by Auto | `%LocalAppData%\StageSwap` |
| Configuration | Devices, behavior, language, and preferences | `%LocalAppData%\StageSwap` |
| Update notification state | Avoids repeating the same availability notice | `%LocalAppData%\StageSwap` |
| JSONL diagnostic logs | Errors, warnings, recovery, and lifecycle evidence | `%LocalAppData%\StageSwap`; retained for 14 days by default |
| Optional admin baseline | Protected local configuration and optional reference snapshot | Local per-user StageSwap data |

## What StageSwap does not do

StageSwap does not:

- connect to or control JW Library;
- read titles, text, or media metadata from JW Library;
- upload or record webcam or display frames;
- transmit audio;
- start Zoom's native screen-sharing mode;
- silently select a replacement webcam or monitor; or
- modify Automatic Screen Camera data during deployment or removal.

The update checker contacts the public GitHub Releases service to look for available versions. Downloads, installation, and restart require your action.

## Diagnostic logs

Normal logs contain compact errors, warnings, recovery outcomes, and infrequent lifecycle changes. **Verbose diagnostic logging** also records recurring runtime activity and periodic health checks from the moment it is enabled; it does not add frames to logs or rewrite older entries.

Before sharing an export:

1. Open it and review device names, paths, and other local identifiers.
2. Remove information you do not want to share.
3. Attach only the entries relevant to the reproduced problem.
4. Do not attach screenshots or frames unless you created and reviewed them separately.

## Cleanup, uninstall, and deletion

`--cleanup` and `--uninstall` preserve settings, the reference image, and logs. This allows a later installation to retain the setup.

To remove local data permanently, clear available data from **Settings → Diagnostics**, uninstall StageSwap, and then delete the remaining `%LocalAppData%\StageSwap` folder. See [Updates](Updates) for the exact cleanup and uninstall commands.

Next: return to [Meetings](Meetings) or learn how to [collect a diagnostic report](Troubleshooting#collect-a-useful-diagnostic-report).
