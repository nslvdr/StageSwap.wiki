# Updates and uninstall

StageSwap checks for releases, but it does not download or install one without your approval.

## Choose an update channel

Open **Settings → Updates**.

- Choose **Stable releases** for the recommended meeting-ready channel.
- Choose **Beta** only when you want to try newer changes that may not be finished.
- Enable **Notify when updates are available** if you want a notification for a new version.

![Updates workflow showing channel choice, manual check, review, and user-approved installation](assets/updates-workflow.svg)

## Install an available update

1. Open **Settings → Updates**.
2. Select **Check for updates**.
3. Review the version that StageSwap finds.
4. Select the download and install button.
5. Allow StageSwap to restart when asked.

Your settings and saved reference image are retained. Downloads are not started automatically.

If you downloaded a newer executable from the [official releases page](https://github.com/NatanSlvdr/StageSwap/releases/latest), opening it also lets you replace the installed copy.

## Remove StageSwap

Exit StageSwap from the system tray first. Then open PowerShell in the folder containing the downloaded executable and run:

```powershell
.\StageSwap_win64_vX.Y.Z.exe --uninstall
```

This removes the installed application, shortcuts, startup entry, and StageSwap virtual camera. It keeps your settings, reference image, and logs.

## Remove deployment resources only

Use `--cleanup` when you want to remove StageSwap's startup and virtual-camera deployment resources while keeping the managed application and user data.

To remove retained settings, the reference image, or logs, use the controls in **Settings → Diagnostics** or remove the remaining `%LocalAppData%\StageSwap` data yourself.

See [Privacy](Privacy) for what the retained data contains and [Technical reference](Technical-reference) for update verification details.
