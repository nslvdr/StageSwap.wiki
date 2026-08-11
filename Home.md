# StageSwap

StageSwap gives Zoom one camera to select. It chooses between your webcam and the secondary screen used for JW Library presentations.

In **Auto**, StageSwap compares the live secondary screen with a saved picture of its normal, idle view:

- when the idle view matches, Zoom receives the webcam;
- when the screen changes enough to indicate media, Zoom receives the secondary screen; and
- when automatic switching is stopped, Zoom receives the StageSwap off screen.

![StageSwap keeps the webcam and presentation screen local, then sends one selected picture to Zoom](assets/stageswap-flow.svg)

> [!IMPORTANT]
> StageSwap is an independent, unofficial project. It is not affiliated with or endorsed by the publisher of JW Library. The name JW Library is used only to describe compatibility.

## Choose what you need

- **I am new to StageSwap** — follow [Setup](Setup) from the downloaded file to your first successful Zoom output.
- **I am preparing for a meeting** — use [Meetings](Meetings) for the short pre-meeting check and everyday controls.
- **I want to understand the app** — see [Dashboard](Dashboard) for the four previews, health indicators, and main controls.
- **I want to change something** — use [Settings](Settings) to choose devices, capture a reference image, or maintain StageSwap.
- **Something is wrong** — start with the question that matches what you see in [Troubleshooting](Troubleshooting).
- **I have a privacy question** — read [Privacy](Privacy).
- **I need to update or remove StageSwap** — see [Updates](Updates).

## What you need

- a 64-bit Windows 11 computer;
- a webcam;
- a secondary screen used for JW Library presentations; and
- Zoom with permission to use a camera.

StageSwap processes video locally. It does not carry audio, read JW Library text, control JW Library, or start Zoom's native screen-sharing mode.

Download the current build from the [official StageSwap releases page](https://github.com/NatanSlvdr/StageSwap/releases/latest). Releases are currently unsigned, so continue only when the file came from that page.

For exact behavior and deliberate limits, see the [Technical reference](Technical-reference).
