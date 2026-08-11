# Update or remove StageSwap

StageSwap can check for releases, but it never downloads or installs an update without your approval.

![Update workflow: choose a channel, check, review, then approve download, installation, and restart](assets/updates-workflow.svg)

*Checking is separate from downloading; installation and restart happen only after you approve them.*

## Choose an update channel

Open **Settings → Updates**.

| Channel | Behavior | Recommended for |
| --- | --- | --- |
| **Stable releases** | Ignores GitHub prereleases | Normal meeting use |
| **Beta** | Accepts stable releases and prereleases | Testing newer, potentially unfinished changes |

Enable **Notify when updates are available** if you want a notification when the selected channel has a newer version.

## Check and install

1. Select **Check for updates**.
2. Review the version StageSwap finds.
3. Select the download, install, and restart action.
4. Keep StageSwap open while it stages and verifies the candidate.
5. Allow the replacement to restart StageSwap.

Settings and the saved reference image remain in place. StageSwap accepts the candidate only after checking release metadata, its versioned filename, the SHA-256 sidecar, and any digest supplied by GitHub. The previous executable is retained until the new instance reports ready; startup failure triggers rollback.

If you prefer a manual update, download the newer `StageSwap_win64_vX.Y.Z.exe` from the [official releases page](https://github.com/NatanSlvdr/StageSwap/releases/latest) and open it. Current releases are unsigned.

## Understand removal choices

| Action | Removes | Keeps |
| --- | --- | --- |
| `--cleanup` | StageSwap startup entry and virtual-camera deployment resources | Managed application, shortcuts, settings, reference image, logs |
| `--uninstall` | Everything from cleanup, plus the managed application and shortcuts | Settings, reference image, logs |
| Delete `%LocalAppData%\StageSwap` after uninstall | Remaining StageSwap user data | Nothing in that StageSwap data folder |

Exit StageSwap from the system tray before running cleanup or uninstall.

## Uninstall the app

Open PowerShell in the folder containing an official StageSwap executable and run:

```powershell
.\StageSwap_win64_vX.Y.Z.exe --uninstall
```

This removes the installed application, shortcuts, Start with Windows entry, and StageSwap virtual camera. It deliberately keeps settings, `reference.png`, and logs for a later reinstall.

## Remove deployment resources only

To remove startup and virtual-camera deployment while retaining the managed application and user data, run:

```powershell
.\StageSwap_win64_vX.Y.Z.exe --cleanup
```

Both commands operate only on StageSwap-owned resources and do not remove Automatic Screen Camera data.

## Remove retained user data

Use the available controls in **Settings → Diagnostics** to clear logs or other exposed data before uninstalling. After uninstall, remove `%LocalAppData%\StageSwap` yourself only if you no longer need its settings, reference image, update state, or logs.

Next: see [Privacy](Privacy) for the full local-data inventory or [Troubleshooting](Troubleshooting) if an update fails.
