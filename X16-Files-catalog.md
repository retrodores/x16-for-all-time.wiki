# X16 Files catalog

**X16 Files** sits between **Start** and **SD Card Kit**. Search by program name, category, or author. Turn on **Downloadable only** to display entries with a supported package link. The visible count follows search and filter changes. Select **Clear** to reset the search text. Use **Expand all** or **Collapse all** to browse the current results. Use **Refresh from X16 Files** to request the current feed. If refresh fails after a successful load, you can continue browsing the list already in memory.

| Action | What it does |
| --- | --- |
| **Open project page** | Opens the source catalog entry in your browser. |
| **Install to Start** | Downloads the package and adds a Start entry. |
| **Reinstall to Start** | Replaces the registered program path for that catalog entry and keeps its saved launch settings. |
| **Download and launch** | Launches the downloaded program using its saved Start assignment when available, then Start defaults or the first available emulator’s default profile. |

Double-click a downloadable catalog row to install or reinstall it. When the catalog supplies multiple packages, choose one before downloading. ZIPs are unpacked together with their companion files. The launcher honors an exact startup PRG path supplied by the catalog. Without a startup hint it selects the sole PRG or prompts if there are several.

A server can block an otherwise listed package. If you see **HTTP 403**, the dialog shows the original URL and offers **Open in browser**. If the browser download succeeds, use **Start → Add a local program → Browse** to import the PRG or ZIP. [X16 Files catalog feed](https://x16files.com/directory/data/launcher.json)

## SD Card Kit

Browse runnable PRGs, BAS files, and ZIP packages from the Commander X16 SD Card Kit in a folder tree. Search program or folder names, or use **Expand all** and **Collapse all** for the current results. The launcher downloads the kit revision on first import so companion files are available, then reuses the local copy. [SD Card Kit source](https://github.com/cx16forum/sdcard/tree/main/sdcard_root)
