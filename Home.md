# StageSwap user guide

StageSwap gives Zoom one camera to select—**Stageswap Camera**—and automatically chooses whether it shows your webcam or the secondary screen used for JW Library presentations.

![StageSwap keeps webcam and presentation-screen video local, then publishes one selected picture to Zoom](assets/stageswap-flow.svg)

*StageSwap processes both video sources locally and publishes only the selected picture through its virtual camera.*

In **Auto** mode:

- the normal JW Library idle view matches the saved reference image → Zoom receives the webcam;
- the screen changes enough to indicate media → Zoom receives the secondary screen; and
- automatic switching is stopped → Zoom receives the StageSwap off screen.

> [!IMPORTANT]
> StageSwap is an independent, unofficial project. It is not affiliated with or endorsed by the publisher of JW Library. The name JW Library is used only to describe compatibility.

## Start here

| What do you want to do? | Best starting point |
| --- | --- |
| Install StageSwap and use it in Zoom for the first time | [Setup](Setup) |
| Prepare for or operate a meeting | [Meetings](Meetings) |
| Understand previews, health, and controls | [Dashboard](Dashboard) |
| Choose devices or change behavior | [Settings](Settings) |
| Fix something that is missing, black, or switching incorrectly | [Troubleshooting](Troubleshooting) |
| Check for updates, clean up, or uninstall | [Updates](Updates) |
| Understand what is stored or sent | [Privacy](Privacy) |
| Check exact timing, formats, fallbacks, and limits | [Technical reference](Technical-reference) |

## What you need

- A 64-bit Windows 11 computer
- A webcam
- A secondary screen used for JW Library presentations
- Zoom with permission to use a camera

[Download the latest StageSwap release](https://github.com/NatanSlvdr/StageSwap/releases/latest). Current releases are unsigned, so continue only when the file came from the official releases page.

## Know the boundary

StageSwap watches the selected screen visually. It does not connect to or control JW Library, read its text or media metadata, carry audio, record frames, upload video, or start Zoom's native screen-sharing mode.

Anything visible on the selected secondary screen can appear in Zoom while **Auto** or **Screen** is active. Check **Zoom output** before every meeting.

Ready to begin? Follow [Setup](Setup).
