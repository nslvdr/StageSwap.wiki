# Using StageSwap

StageSwap has one job during a meeting: send the right picture to Zoom at the right time.

![Diagram showing the webcam and presentation screen entering StageSwap and one selected picture leaving for Zoom](assets/stageswap-flow.svg)

## The three output modes

| Mode | What Zoom receives |
| --- | --- |
| **Auto** | The webcam while the presentation screen matches the saved idle reference; the secondary screen when the view changes because media is playing. |
| **Webcam only** | The selected webcam all the time. The reference image is ignored. |
| **Screen only** | The selected secondary screen all the time. The reference image is ignored. |

Use **Auto** for normal meetings. The two other modes are useful for testing or for temporarily forcing one source.

StageSwap waits for several consistent readings before changing sources. A cursor movement or one unusual frame should not normally switch the output immediately. The [Technical reference](Technical-reference) contains the exact timing and matching rules.

## The two pictures Zoom can receive

These are illustrative sample frames, not real meeting footage:

<table>
<tr>
<td valign="top"><img src="assets/output-camera-example.png" alt="Illustrative webcam frame sent to Zoom when the idle reference matches" width="420"><br><strong>Idle view matches</strong><br>Zoom receives the webcam.</td>
<td valign="top"><img src="assets/output-screen-example.png" alt="Illustrative secondary-screen frame sent to Zoom when media is detected" width="420"><br><strong>Media is detected</strong><br>Zoom receives the secondary screen.</td>
</tr>
</table>

## Read the dashboard

The dashboard always shows the sources and the picture currently being published to Zoom.

![StageSwap dashboard with four previews and Auto mode active](assets/dashboard-auto-camera.png)

| Callout | What it means |
| ---: | --- |
| **1 — Webcam** | The selected physical camera. |
| **2 — Secondary screen** | The display StageSwap is watching. |
| **3 — Reference image** | The saved normal view used by Auto mode. |
| **4 — Zoom output** | The frame currently sent to the StageSwap camera. |
| **5 — Components health** | Whether the webcam, screen capture, virtual camera, and media detection are ready. |
| **6 — Main controls** | Start or stop automatic switching. |
| **7 — Output mode** | Choose Auto, Webcam only, or Screen only. |

The green border shows the current source in the example. The bottom-right preview is the one to check before starting a meeting.

## What happens during a meeting

1. Leave the JW Library presentation on the selected secondary screen.
2. Start automatic switching.
3. Keep **StageSwap** selected as the camera in Zoom.
4. Start or stop media in JW Library as usual.
5. Confirm the **Zoom output** preview if you want to check the current source.

StageSwap does not control JW Library. You continue to operate JW Library normally.

## Use the system tray

If **Keep running in system tray** is enabled, closing the dashboard hides it while StageSwap continues running. Open the tray menu to:

- show the dashboard;
- start or stop automatic switching;
- choose Webcam only or Screen only;
- rescan displays; and
- restart a video component or the complete pipeline.

Fully exiting StageSwap stops live capture. The installed StageSwap camera remains available and shows the StageSwap off screen until the application starts again.

## If automatic switching is not right

- Make sure the saved reference shows the normal JW Library view with no media playing.
- Capture a new reference if the presentation layout changed.
- Check that the selected secondary screen is the one JW Library is using.
- Adjust **Required similarity** only in small steps after checking the reference image.

See [Troubleshooting](Troubleshooting) for symptom-based fixes, or [Technical reference](Technical-reference) for the exact matching and recovery behavior.
