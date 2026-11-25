# Build from source

Clone the [launcher repository](https://github.com/retrodores/x16-for-all-time) on Windows. Use a Visual Studio Developer PowerShell with MSBuild and the .NET Framework 4.8 targeting pack. Install Inno Setup 6.

From the repository root, run:

```powershell
.\Build.ps1
```

The script builds the WinForms application and writes `dist\X16ForAllTime-Setup.exe`. Pass `-ISCC` if your Inno Setup compiler is in a different location.

The launcher code is under `Launcher`, the installer definition is `Installer\Launcher.iss`, and `Scripts\X16.ps1` implements upstream catalog requests, downloads, and emulator release installation.
