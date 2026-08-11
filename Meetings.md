# Meetings

Use this page for the short routine before a meeting and the controls you may use while it is running.

## Before the meeting

1. Start StageSwap and confirm that the **Webcam** and **Secondary screen** previews are live.
2. Open JW Library on the selected secondary screen.
3. Select **Stageswap Camera** in Zoom.
4. Choose **Auto** under **Output mode**.
5. Select **Start automatic switching**.
6. Look at **Zoom output** and confirm that it shows the expected picture.

If the output is not right, keep the meeting controls stopped and follow [Troubleshooting](Troubleshooting).

## Choose what Zoom receives

| Output mode | What Zoom receives |
| --- | --- |
| **Auto** | The webcam when the screen matches the saved idle reference; the secondary screen when the view changes enough to indicate media. |
| **Camera** | The selected webcam all the time. The reference image is ignored. |
| **Screen** | The selected secondary screen all the time. The reference image is ignored. |

Use **Auto** for normal meetings. **Camera** and **Screen** are useful for testing or for temporarily forcing one source.

StageSwap waits for several consistent readings before changing sources. A cursor movement or one unusual frame should not normally switch the output immediately.

> [!WARNING]
> Anything visible on the selected secondary screen can appear in Zoom while **Auto** or **Screen** is active. Check the display before starting the meeting.

## During the meeting

Leave the JW Library presentation on the selected secondary screen and operate JW Library normally. StageSwap does not control JW Library.

These are illustrative examples, not recorded meeting footage:

![Illustrative webcam output when the idle reference matches](assets/output-camera-example.png)

*Idle view matches: Zoom receives the webcam.*

![Illustrative secondary-screen output when media is detected](assets/output-screen-example.png)

*Media is detected: Zoom receives the secondary screen.*

## Use the system tray

When **Keep running in system tray** is enabled, closing the dashboard hides it while StageSwap continues running. The tray menu can open the dashboard, start or stop automatic switching, choose **Camera** or **Screen**, rescan displays, and restart video components.

## Stop or exit StageSwap

- **Stop automatic switching** keeps the virtual camera available but publishes the StageSwap off screen.
- Fully exiting StageSwap stops live capture. The installed camera remains available and shows the off screen until StageSwap starts again.

For the meaning of each dashboard preview and status indicator, see [Dashboard](Dashboard). For settings that affect future meetings, see [Settings](Settings).
