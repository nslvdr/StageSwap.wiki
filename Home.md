# StageSwap

StageSwap gives Zoom one camera to select. While you run a meeting, it can show either your webcam or the secondary screen used for JW Library presentations.

You set it up once, select **StageSwap** in Zoom, and start automatic switching. StageSwap watches the presentation screen and chooses the picture that should be visible in Zoom.

![Simple diagram showing StageSwap choosing between a webcam and a presentation screen for Zoom](assets/stageswap-flow.svg)

> [!IMPORTANT]
> StageSwap is an independent, unofficial project. It is not affiliated with or endorsed by the publisher of JW Library. The name JW Library is used only to describe compatibility.

## Start here

- [Getting started](Getting-started) — install StageSwap, complete the guided setup, and select it in Zoom.
- [Using StageSwap](Using-StageSwap) — learn what to check before a meeting and how the three output modes work.
- [Screens and controls](Screens-and-controls) — identify the previews, status indicators, and main buttons.
- [Settings explained](Settings-explained) — understand all six Settings pages in everyday language.
- [Troubleshooting](Troubleshooting) — follow the fix for the symptom you see.
- [Privacy](Privacy) — see what stays on the computer and what can appear in Zoom.

Advanced readers can use the [Technical reference](Technical-reference). Contributors can use the [Developer guide](Developer-guide).

## What Zoom sees

| What is happening on the presentation screen | What StageSwap sends to Zoom |
| --- | --- |
| The normal view is showing and no media is playing | Your webcam |
| The view changes because media is playing | The selected secondary screen |
| Automatic switching is stopped | The StageSwap off screen |

The dashboard shows all four parts of this process:

![StageSwap dashboard showing the webcam, secondary screen, reference image, and Zoom output](assets/dashboard-auto-camera.png)

In this example, the **Reference image** matches the **Secondary screen**, so the **Zoom output** is the webcam. The output preview is the best place to confirm what Zoom is currently receiving.

## What you need

- A 64-bit Windows 11 computer
- A webcam
- A secondary screen used for JW Library presentations
- Zoom with permission to use a camera
- A normal, idle JW Library view to save as the reference image

StageSwap processes the video locally. It does not carry audio, read JW Library text, or start Zoom's native screen-sharing mode.

Download the current build from the [official releases page](https://github.com/NatanSlvdr/StageSwap/releases/latest).
