# Visual guide

This page shows the main StageSwap screens and the kind of video the virtual camera can publish. The images are also placed beside the relevant explanations in [Installation and setup](Installation-and-setup), [How automatic mode works](Automatic-mode), [Settings reference](Settings), and [Troubleshooting](Troubleshooting); use this page as a visual index rather than the only place to find them.

The interface captures were made with StageSwap's deterministic UI preview at version 0.2.18. The camera and screen frames are synthetic sample images included with the project; they are illustrative and do not contain real webcam footage, congregation content, or recorded meeting screens.

## Dashboard

![StageSwap dashboard showing the webcam, secondary screen, reference image, and Zoom output previews](assets/dashboard-auto-camera.png)

The dashboard provides four live preview areas:

- **Webcam** — the selected physical camera;
- **Secondary screen** — the display StageSwap watches;
- **Reference image** — the saved idle view used by Auto mode; and
- **Zoom output** — the frame currently published to the StageSwap virtual camera.

In this example the idle reference matches, so Auto mode sends the webcam to Zoom. The dashboard also shows component health, 30 FPS counters, the active mode, and recovery controls.

## Guided setup

![StageSwap guided setup reference-capture step](assets/setup-reference-review.png)

Step 4 of the guided setup captures the JW Library idle view. The large preview shows the selected secondary screen, while the example on the right explains what the no-media reference should look like. StageSwap lets you review the candidate before saving it.

## Settings pages

### General

![StageSwap General settings page](assets/settings-general.png)

General controls startup, language, notifications, and system-tray behavior. The page also links back to the guided setup.

### Webcam

![StageSwap Webcam settings page](assets/settings-webcam.png)

Webcam settings show the selected camera preview, the saved camera choice, and the optional 16:9 crop setting.

### Secondary screen

![StageSwap Secondary screen settings page](assets/settings-screen.png)

Screen settings show the live display preview, selected monitor, cursor behavior, and automatic screen tools.

### Reference image

![StageSwap Reference image settings page](assets/settings-matching.png)

The Reference image page shows the saved comparison frame, capture/import actions, the matching cadence, and **Required similarity**.

### Diagnostics

![StageSwap Diagnostics settings page](assets/settings-diagnostics.png)

Diagnostics shows component health and provides rescan, restart, technical-detail, and log controls.

## Example source and output frames

These sample frames illustrate the switching relationship:

| Situation | Illustrative frame sent to Zoom |
| --- | --- |
| The secondary screen matches the idle reference | The webcam source |
| Media is detected on the secondary screen | The selected screen source |

![Illustrative webcam source frame](assets/output-camera-example.png)

*Illustrative webcam source.*

![Illustrative secondary-screen source frame](assets/output-screen-example.png)

*Illustrative screen source.*

The saved idle reference used for comparison is intentionally simple and does not reproduce real JW Library content:

![Illustrative idle reference frame](assets/reference-idle-example.png)

*Illustrative idle reference.*

When automation is stopped, or when the publisher has no live frame, StageSwap publishes its fixed black off screen with the centered StageSwap icon instead of either source frame.
