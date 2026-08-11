# Updates

StageSwap checks for releases, but it does not download or install one without your approval.

![Updates workflow showing channel choice, manual check, review, and user-approved installation](assets/updates-workflow.svg)

## Choose an update channel

Open **Settings → Updates**.

- Choose **Stable releases** for the recommended meeting-ready channel.
- Choose **Beta** only when you want to try newer changes that may not be finished.
- Enable **Notify when updates are available** if you want a notification for a new version.

## Check for and install an update

1. Select **Check for updates**.
2. Review the version StageSwap finds.
3. Select the download and install button.
4. Allow StageSwap to restart when asked.

Downloads do not start automatically. Your settings and saved reference image are retained.

> [!WARNING]
> If you download an executable manually, use the [official StageSwap releases page](https://github.com/NatanSlvdr/StageSwap/releases/latest). Current releases are unsigned.

Opening a newer official executable also lets you replace the installed copy.

## Uninstall StageSwap

Exit StageSwap from the system tray first. Then open PowerShell in the folder containing the downloaded executable and run:

```powershell
.\StageSwap_win64_vX.Y.Z.exe --uninstall
```

This removes the installed application, shortcuts, startup entry, and StageSwap virtual camera. It keeps your settings, reference image, and logs.

## Remove deployment resources only

Use `--cleanup` when you want to remove StageSwap's startup and virtual-camera deployment resources while keeping the managed application and user data.

To remove retained settings, the reference image, or logs, use the controls in **Settings → Diagnostics** or remove the remaining `%LocalAppData%\StageSwap` data yourself.

For local data details, see [Privacy](Privacy).
