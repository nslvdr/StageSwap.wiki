# Settings reference

Settings are saved automatically. The interface is organized into five pages.

## General

General controls how StageSwap starts and stays available:

- **Start with Windows** — launch after Windows sign-in. StageSwap must be installed to enable this option.
- **Start minimized** — open directly in the system tray.
- **Start automatic switching on launch** — begin in Auto mode after startup.
- **Keep running in system tray** — hide the dashboard when it is closed while keeping the pipeline running.
- **Confirm before exit** — ask before the application fully stops.
- **Show status notifications** — notify you when a component needs attention.
- **Interface language** — switch between the supported languages; changes apply immediately.

## Webcam

The Webcam page controls the physical camera used as the camera source:

- choose the saved webcam;
- refresh the list of camera devices; and
- enable **Crop webcam to 16:9** when a non-16:9 camera should fill the output frame.

StageSwap prefers a progressive RGB32 1280×720 webcam mode at 30 fps and safely falls back through compatible RGB32, NV12, YUY2, and MJPEG modes. Input is normalized to the fixed 1280×720 BGRA pipeline.

## Screen

The Screen page controls the secondary display:

- choose the display used for JW Library presentations;
- enable **Include mouse cursor** for newly captured reference images;
- enable **Find the JW Library screen automatically** for periodic reference discovery; and
- enable **Automatically fix screen capture problems** for the independent black-or-unavailable recovery check.

Cursor behavior is recorded when a new reference is captured. Changing the setting does not alter an existing or imported reference image.

## Matching

The Matching page controls the visual reference used by Auto mode:

- capture a reference from the current secondary-screen view;
- review and confirm a captured image before saving it;
- import an existing image; and
- adjust **Required similarity**.

Capture the view JW Library shows with no media playing. A higher similarity requirement tolerates fewer visual differences; a lower requirement tolerates more differences but can make small changes count as media. The default is 98%.

## Diagnostics

Diagnostics shows component health, technical details, activity, and tools for recovery:

- **Rescan displays** — search for the screen matching the saved reference;
- **Restart webcam** — restart the selected physical camera;
- **Restart screen capture** — restart capture of the selected display;
- **Restart virtual camera** — restart the StageSwap camera published to Windows;
- **Restart all** — restart the retained video components together;
- **Open camera privacy settings** — review Windows camera permissions;
- **Verbose diagnostic logging** — include detailed runtime activity and periodic health checks while troubleshooting;
- **Open log folder**, **Export logs**, and **Clear logs** — manage local diagnostic files.

Diagnostic logs are retained for 14 days. Enable verbose logging only while reproducing a problem, then export the logs if you need to share them for troubleshooting.
