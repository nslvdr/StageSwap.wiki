# Run a meeting

Use this page as the repeatable pre-meeting and operating checklist. Complete [Setup](Setup) first.

## Before the meeting

1. Start StageSwap.
2. Confirm that **Webcam** and **Secondary screen** are live and show the intended sources.
3. Open the JW Library presentation on the selected secondary screen and return it to the normal no-media view.
4. In Zoom, select **Stageswap Camera**.
5. In StageSwap, choose **Auto** and select **Start automatic switching**.
6. Confirm that **Zoom output** shows the webcam.
7. Briefly start presentation media and confirm that **Zoom output** changes to the secondary screen, then returns to the webcam after the idle view returns.

If any check fails, keep automatic switching stopped and follow [Troubleshooting](Troubleshooting).

## Choose what Zoom receives

| Output mode | What Zoom receives | Best use |
| --- | --- | --- |
| **Auto** | Webcam while the secondary screen matches the reference; secondary screen when the view changes enough to indicate media | Normal meetings |
| **Camera** | Selected webcam continuously; reference image is ignored | Testing or temporarily forcing the webcam |
| **Screen** | Selected secondary screen continuously; reference image is ignored | Testing or temporarily forcing the presentation screen |
| **PIP** | Configured webcam-main or screen-main composition immediately; reference and still-image timer are ignored | Keeping both live feeds visible on demand |

Changing output mode does not start stopped automation. Select **Start automatic switching** when you are ready to publish live output.

StageSwap deliberately waits for consistent readings before changing sources. With default settings, three different readings select the screen and five matching readings return to the webcam, with a reversible blend between them.

For long-running presentation images, the default still-image PIP behavior shows both feeds after 45 seconds with the webcam as the main view and the screen in a Medium inset. Change or disable it in **Settings → Reference image**. A resumed video or other movement restores the normal full-screen presentation. Because StageSwap only observes pixels, a paused video also counts as a still image.

> [!WARNING]
> Anything visible on the selected secondary screen can appear in Zoom while **Auto** or **Screen** is active. Close private windows and check **Zoom output** before the meeting.

## During the meeting

Operate JW Library normally on the selected secondary screen. StageSwap does not click, navigate, or read JW Library.

![Illustrative webcam output while the idle reference matches](assets/output-camera-example.png)

*Idle view matches: Zoom receives the webcam.*

![Illustrative secondary-screen output while media is detected](assets/output-screen-example.png)

*The presentation view changes: Zoom receives the secondary screen.*

Trust **Zoom output** when checking what the virtual camera is publishing. Zoom can still apply its own camera settings, so use Zoom's preview as a final confirmation.

If the wrong source persists, use **Camera** or **Screen** as a temporary manual fallback, then diagnose the reference or source after the meeting.

## Use the system tray

When **Keep running in system tray** is enabled, closing the dashboard hides it without stopping StageSwap. The tray menu can:

- open the dashboard;
- start or stop automatic switching;
- force **Camera** or **Screen** output;
- open the reference-capture review flow;
- rescan displays; and
- restart screen capture, the virtual camera, or all components.

## Stop safely

- **Stop automatic switching** keeps the virtual camera available but replaces live output with the StageSwap off screen.
- Closing the dashboard may only hide it in the system tray.
- **Exit StageSwap** stops live capture. The installed virtual camera remains registered and generates the off screen while the app publisher is absent.

Next: learn the [Dashboard](Dashboard), adjust [Settings](Settings), or keep [Troubleshooting](Troubleshooting) available during the meeting.
