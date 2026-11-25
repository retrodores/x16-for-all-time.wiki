# Troubleshooting

| Symptom | What to check |
| --- | --- |
| **Run PRG** or **Load PRG** is disabled | Select a program and check the preview. Select an available emulator in Start defaults or in the entry’s launch settings, then verify both file paths. |
| A ZIP opens a startup picker | Choose the PRG you normally load. The available paths are relative to the ZIP root. |
| A ZIP contains no PRG | Choose a package with an X16 program file. The launcher reports the missing PRG before adding an entry. |
| A catalog download returns **HTTP 403** | Use **Open in browser** in the error dialog. If the browser can download the file, import it through **Add PRG**. |
| Refresh fails | Check access to the [X16 Files feed](https://x16files.com/directory/data/launcher.json), then select **Refresh from X16 Files**. |
| A program opens without running | Check **Run after loading** and the command preview for `-run`. |
| A program cannot find companion files | Check that the working directory shown in the preview matches the program’s expectations. Add the original ZIP when available to preserve its layout. |
| A custom emulator rejects a standard flag | Check the build’s supported options. You can edit the emulator registration and configure build-specific flags in **Extra arguments**. |

## Local files

Setup normally installs the launcher under `%LOCALAPPDATA%\Programs\CommanderX16ForRightNow`. Settings and managed files are under `%LOCALAPPDATA%\CommanderX16ForRightNow`. This folder contains `settings.json`, its backup `settings.json.bak` when present, and the default subfolders for emulators, catalog downloads, and imported ZIPs. Close the launcher before backing up or restoring the settings folder.

For a bug report, include the launcher version shown in **About**, the X16Emu build, the action you took, the error message, and the command preview if relevant. [Report an issue](https://github.com/retrodores/x16-for-all-time/issues)
