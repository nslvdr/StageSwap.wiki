# Settings explained

Settings save automatically. Most people only need the Webcam, Secondary screen, and Reference image pages during setup. General controls how StageSwap starts; Updates and Diagnostics are useful when maintaining or fixing it.

## General

<table>
<tr><td valign="top"><img src="assets/settings-general.png" alt="General Settings page showing startup, language, and system-tray controls" width="440"></td><td valign="top">
Use <strong>General</strong> when you want to change how StageSwap starts or stays available.

- <strong>Open guided setup</strong> repeats the five-step setup.
- <strong>Interface language</strong> changes the StageSwap interface immediately.
- <strong>Start with Windows</strong> launches StageSwap after you sign in. This is available for an installed copy.
- <strong>Start minimized</strong> opens StageSwap in the system tray.
- <strong>Start automatic switching on launch</strong> begins in Auto mode.
- <strong>Keep running in system tray</strong> hides the dashboard when it is closed while leaving StageSwap running.
- <strong>Confirm before exit</strong> asks before the application fully stops.
- <strong>Show status notifications</strong> displays a notification when a component needs attention.
</td></tr>
</table>

## Webcam

<table>
<tr><td valign="top"><img src="assets/settings-webcam.png" alt="Webcam Settings page showing the selected webcam and preview" width="440"></td><td valign="top">
Use <strong>Webcam</strong> to choose the physical camera that Zoom should see when no media is playing.

- Pick a camera from the list.
- Select the refresh button if a camera was connected after StageSwap started.
- Turn on <strong>Crop webcam to 16:9</strong> when a non-wide camera should fill the video frame.

The preview should show the person or room view you expect to use in the meeting.
</td></tr>
</table>

## Secondary screen

<table>
<tr><td valign="top"><img src="assets/settings-screen.png" alt="Secondary screen Settings page showing the selected display and live preview" width="440"></td><td valign="top">
Use <strong>Secondary screen</strong> to choose the display used for JW Library presentations.

- Choose the display whose live preview shows JW Library.
- Turn on <strong>Include mouse cursor</strong> if a newly captured reference should include the cursor.
- Leave <strong>Find the JW Library screen automatically</strong> enabled unless you want to rescan only when you ask.
- Turn on <strong>Automatically fix screen capture problems</strong> if the selected display sometimes becomes black or unavailable.
</td></tr>
</table>

Changing the cursor option affects new reference captures. It does not change an existing or imported reference image.

## Reference image

<table>
<tr><td valign="top"><img src="assets/settings-matching.png" alt="Reference image Settings page showing the saved image and similarity control" width="440"></td><td valign="top">
Use <strong>Reference image</strong> to tell Auto mode what the normal JW Library view looks like.

- Select <strong>Capture reference image</strong> while the idle view is visible.
- Review and confirm the candidate before it is saved.
- Use <strong>Import image…</strong> if you already have a suitable image.
- Keep <strong>Required similarity</strong> at its default unless switching is consistently too sensitive or not sensitive enough.
</td></tr>
</table>

The best reference is stable, comes from the selected secondary screen, and shows no media playing. StageSwap compares the picture visually; it does not read JW Library titles or text.

## Updates

![Updates workflow: choose a channel, check manually, review the release, then install and restart](assets/updates-workflow.svg)

Use **Updates** when you want to choose a release channel or check for a newer version.

- **Stable releases** are recommended for normal meetings.
- **Beta** can include unfinished changes.
- **Notify when updates are available** controls update notifications.
- **Check for updates** starts a check when you choose it.
- An available update is downloaded and installed only after you approve it.

See [Updates and uninstall](Updates-and-uninstall) for the complete update and removal process.

## Diagnostics

<table>
<tr><td valign="top"><img src="assets/settings-diagnostics.png" alt="Diagnostics page showing component health and restart tools" width="440"></td><td valign="top">
Use <strong>Diagnostics</strong> when a preview is missing, Zoom no longer lists StageSwap, or you need to share a report.

- Read the health list first. It identifies the webcam, screen capture, virtual camera, and media detection.
- Use <strong>Rescan displays</strong> when the saved reference belongs to another connected display.
- Restart only the component that is unhealthy when possible.
- Use <strong>Restart all</strong> when several components need attention.
- Open Windows camera privacy settings when access to the webcam is denied.
- Turn on <strong>Verbose diagnostic logging</strong> only while reproducing a problem.
- Use <strong>Open folder</strong>, <strong>Export…</strong>, and <strong>Clear…</strong> to manage local logs.
</td></tr>
</table>

The [Technical reference](Technical-reference) explains the exact recovery behavior and output details shown under Technical details.
