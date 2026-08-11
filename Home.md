# StageSwap

StageSwap is a free, local-only Windows 11 virtual camera that automatically switches Zoom between a webcam and the secondary screen used for JW Library presentations.

StageSwap watches the selected screen visually. It does not integrate with or control JW Library, read titles or text, transmit audio, or start Zoom's native screen-sharing mode.

> [!IMPORTANT]
> StageSwap is an independent, unofficial project. It is not affiliated with or endorsed by the publisher of JW Library. The name JW Library is used only to describe compatibility.

## Start here

- [Installation and setup](Installation-and-setup) — install StageSwap, capture the reference image, and select it in Zoom.
- [How automatic mode works](Automatic-mode) — understand matching, debounce, transitions, and fallbacks.
- [Settings reference](Settings) — learn what each Settings page controls.
- [Visual guide](Visual-guide) — see the dashboard, setup, Settings pages, and illustrative output frames.
- [Troubleshooting](Troubleshooting) — resolve camera, display, matching, and virtual-camera issues.
- [Privacy and data](Privacy-and-data) — see what stays on the computer and where it is stored.
- [Development guide](Development) — build, test, preview, and package StageSwap.

## The basic idea

StageSwap compares the live secondary screen with a saved image of JW Library's normal view with no media playing:

| JW Library screen | Zoom receives |
| --- | --- |
| Matches the saved idle reference | The webcam |
| Differs from the reference because media is playing | The secondary screen |

The virtual-camera output is fixed at **1280×720, 30 fps**. A reversible fade makes each source change less abrupt.

![StageSwap dashboard showing the webcam, secondary screen, saved reference, and Zoom output](assets/dashboard-auto-camera.png)

The dashboard makes this signal path visible: in the example above, the idle reference matches, so the **Zoom output** preview shows the webcam while the **Secondary screen** preview remains available for the next detected change.

## Output modes

| Mode | Behavior |
| --- | --- |
| **Auto** | Switches between the webcam and secondary screen using the reference image. |
| **Camera** | Always shows the selected webcam. |
| **Screen** | Always shows the selected secondary screen. |

When automatic switching is stopped, the virtual camera remains available and publishes the StageSwap off screen. Closing the dashboard to the system tray does not stop the video pipeline.

## Requirements

- Windows 11, 64-bit
- A webcam
- A secondary screen for JW Library presentations
- Zoom
- A JW Library idle view to use as the reference image

Download the current build from the [official releases page](https://github.com/NatanSlvdr/StageSwap/releases/latest).
