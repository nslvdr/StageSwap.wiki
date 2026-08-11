# Settings

Settings save automatically. Most people only need **Webcam**, **Secondary screen**, and **Reference image** during setup. **General**, **Updates**, and **Diagnostics** are mainly for maintenance.

## During setup

### Webcam

Use **Webcam** to choose the physical camera Zoom should receive when the presentation screen is idle.

![Webcam Settings showing the selected camera and its preview](assets/settings-webcam.png)

- Select the intended camera from the list.
- Use the refresh button if the camera was connected after StageSwap started.
- Enable **Crop webcam to 16:9** only when a non-wide camera needs to fill the video frame.

### Secondary screen

Use **Secondary screen** to choose the display used for JW Library presentations.

![Secondary screen Settings showing the selected display and its preview](assets/settings-screen.png)

- Choose the display whose preview shows JW Library.
- **Include mouse cursor** affects new reference captures; it does not change an existing reference.
- **Find the JW Library screen automatically** lets StageSwap look for the display that matches the saved reference.
- **Automatically fix screen capture problems** retries the selected display when its capture becomes black or unavailable.

### Reference image

Use **Reference image** to tell **Auto** what the normal JW Library view looks like.

![Reference image Settings showing the saved idle view and matching controls](assets/settings-matching.png)

- Select **Capture reference image** while the idle view is visible, then review and confirm it.
- Use **Import image…** if you already have a suitable image.
- Leave **Required similarity** at its default until you have checked the reference and the selected display.

StageSwap compares the picture visually. It does not read JW Library titles or text.

## Maintenance

### General

Use **General** to reopen the guided setup, change the interface language, choose how StageSwap starts, control system-tray behavior, and enable status notifications.

### Updates

Use **Updates** to choose **Stable releases** or **Beta**, check for a newer version, and approve an installation. See [Updates](Updates) for the complete process.

### Diagnostics

Use **Diagnostics** when a preview is missing, Zoom no longer lists StageSwap, or you need to collect a report.

![Diagnostics Settings showing component health and restart tools](assets/settings-diagnostics.png)

- Read **Component health** first.
- Restart the unhealthy component when possible; use **Restart all** only when several parts need attention.
- Use **Rescan displays** when the saved reference belongs to another connected display.
- Open Windows camera privacy settings if access to the webcam is denied.
- Turn on **Verbose diagnostic logging** only while reproducing a problem.
- Use **Export…** to prepare logs for a report, and review them for local details before sharing.

For symptom-based help, see [Troubleshooting](Troubleshooting).
