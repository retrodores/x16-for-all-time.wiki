# X16 Files catalog

**X16 Files** sits between **Start** and **Emulators**. Search by program name, category, or author. Turn on **Downloadable only** to display entries with a supported package link. The visible count follows search and filter changes. Use **Refresh from X16 Files** to request the current feed. If refresh fails after a successful load, you can continue browsing the list already in memory.

| Action | What it does |
| --- | --- |
| **Open project page** | Opens the source catalog entry in your browser. |
| **Install to Start** | Downloads the package and adds a Start entry. |
| **Reinstall to Start** | Replaces the registered program path for that catalog entry and keeps its saved launch settings. |
| **Download and launch** | Starts the downloaded PRG using Start defaults, or the sole registered emulator’s default profile, with run-after-load enabled. |

Double-click a downloadable catalog row to install or reinstall it. When the catalog supplies multiple packages, choose one before downloading. ZIPs are unpacked together with their companion files. The launcher honors an exact startup PRG path supplied by the catalog. Without a startup hint it selects the sole PRG or prompts if there are several.

A server can block an otherwise listed package. If you see **HTTP 403**, the dialog shows the original URL and offers **Open in browser**. If the browser download succeeds, use **Start → Add PRG → Browse** to import the PRG or ZIP. [X16 Files catalog feed](https://x16files.com/directory/data/launcher.json)
