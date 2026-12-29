# PS5 Download & Transfer

**Download on your PC. Transfer over your local network. Manage everything from one Windows app.**

[Download the latest release](https://github.com/OnSomeInsulin/PS5-Download-and-Transfer/releases) · [Report an issue](https://github.com/OnSomeInsulin/PS5-Download-and-Transfer/issues)

## Why I built this

I got tired of starting large downloads directly on my console, coming back hours later and finding that the downloader had stopped and was waiting for me to press Retry. I wanted a more reliable way to manage long-running downloads on my PC, then transfer the completed files to my console without having to juggle a browser, an archive extractor and an FTP client.

PS5 Download & Transfer combines those steps into one app. It is designed for your own files, homebrew and other content you are authorised to download and transfer. It does not include games, ROMs, licenses, or an installer for console software.

## Features

- Up to three concurrent PC downloads, with automatic retries for transient connection errors, progress, speed and ETA.
- Resume supported downloads after pausing or reopening the app, subject to source/server support.
- Add individual links or manage JSON catalog APIs from within the app.
- Embedded browser for legitimate download pages requiring interaction; pop-up protection remains enabled.
- Saved console profiles for different devices or connections, including Wi-Fi and Ethernet.
- FTP transfer queue with storage checks, selectable files, overwrite/skip/resume decisions and live progress.
- Upload an extracted file or folder, or extract a supported archive while transferring to save PC disk space.
- Optional connection and integrity diagnostic, including a resume test.
- Separate upload and verification percentages so a readback check never looks like the upload has restarted.
- GitHub release notifications and optional verified update download.

## Requirements

- A 64-bit Windows PC. The standalone EXE bundles Python and the application helpers; no separate Python installation is required.
- A PS5 with an FTP server already configured and running, accessible on the same trusted local network. The app does not modify firmware, configure a jailbreak or install a server.
- The console's local IP address and FTP port (default: 2121). Use your own server settings.
- Sufficient storage on the PC and console for the files you select.
- Microsoft Edge WebView2 Runtime for the embedded browser.
- Optional: 7-Zip for streaming supported .7z and .rar archives. ZIP extraction is built in.

Ethernet is recommended for large local transfers. Internet download speed still depends on your connection and the file host.

## Getting started

1. Open the [Releases page](https://github.com/OnSomeInsulin/PS5-Download-and-Transfer/releases) and download `PS5-Download-and-Transfer.exe` from the latest stable release.
2. Save the EXE to a convenient folder, then double-click it. Administrator privileges are not required.
3. Choose **Downloads** to obtain an authorised file, or go straight to **PS5 Transfers** if the file is already on your PC.

The main window shows your installed version in grey at the top right. Your downloads and transfers can run while you switch between sections.

## 1. Downloads

### Choose a save location

At the top of Downloads, use **Browse** next to **Save to** to choose a drive or folder with enough free space. **Open folder** opens that location in Explorer.

### Add a download

1. Click **Add link** and paste a direct file URL or the legitimate page from which your file downloads.
2. Optionally enter a display name and a link name (the group heading).
3. Choose **Add and download** to start, or **Add to list** to save the link for later.

If a site requires interaction, the embedded browser opens. Follow the website's normal instructions. A page claiming that a download started does not mean that a file transfer has actually begun. The app waits until it detects the real transfer.

### Catalog APIs and download sources

Catalogs are JSON lists of files and links from sources you choose. The app supports preconfigured API/catalog lists and lets you update those lists without changing the EXE. Any sources already configured will appear in **Download sources**. A clean installation without a supplied source configuration starts with an empty list.

- Click **Download sources** to open the editor.
- Add a named HTTP(S) JSON endpoint or select a local JSON file using **Browse JSON**.
- Remove outdated sources or import, export, and edit the `download_sources.json` configuration.
- Click **Save & refresh** to apply changes, then use **Refresh list** whenever you want to retrieve the latest catalog entries.
- Search or filter the list by API, link, status and sort order.

The source configuration is editable independently of the installed application version. Only add trusted sources and files you have permission to access.

### Manage downloads

**All items** displays your saved links and catalog entries; **My downloads** shows your download activity. Each entry shows its status, downloaded amount, speed and ETA when available.

- **Pause / Resume**: stop or continue a particular download. **Pause all / Resume all** applies to the download queue.
- **Try again**: retry a failed download. Temporary connection failures can be retried automatically, with a waiting countdown.
- **Show page**: return to the website when human interaction is required.
- **Show file**: find the finished download on your PC.
- **Upload to PS5**: hand the completed file to the transfer section.
- **Clear finished**: remove completed entries from the activity list, not the downloaded file.

The app keeps the PC awake while work is active, but it cannot prevent a power cut, a manually closed session or a server from refusing access. Some servers do not support resuming, and no downloader can guarantee that a host will remain available.

## 2. Connect to your PS5

Open **PS5 Transfers**. In **Console connection**:

1. Click **+ New profile**.
2. Enter a unique profile name, such as My PS5 Ethernet, the console's current local IP, and its FTP port.
3. Click **Create profile**. The new profile is saved and selected.
4. Click **Connect**. The connection graphic will indicate the result.

You can create separate Wi-Fi and Ethernet profiles because their IP addresses may differ. Use the **Saved console** dropdown to switch between them, **Save profile** to update an existing profile, or **Remove profile** to remove a saved connection. Removing a profile does not erase transfer history.

**Settings** contains advanced options: FTP username, session-only FTP password, optional storage reporting port and a custom 7-Zip executable path. The storage reporting port is only used to retrieve available space; it is not the FTP port. Leave the defaults unless your setup requires something different.

Use **Refresh** to check connection/storage again and **Disconnect** when finished. Pause or finish active work before switching consoles.

### Test connection (recommended)

Before sending a very large file, use **Test connection** while other transfers are idle. Select the storage you intend to use. The diagnostic creates a small temporary test file outside the app folders, simulates an interruption, checks whether a transfer can resume, reads the completed test file back for SHA-256 comparison, and checks cleanup.

This helps identify servers that do not support safe resuming before you commit to a lengthy transfer. Passing the test is not a guarantee against later network failures.

## 3. Choose what to transfer

Start from Downloads using **Upload to PS5**, or browse directly in **Source & transfer mode** with **File** or **Folder**.

If you hand over an archive from Downloads, the app checks nearby locations and remembered extraction paths for a matching extracted copy. If it cannot find one, use **Locate extracted** to select the matching file or folder. It does not scan your entire PC.

Choose whichever transfer mode suits you:

| Mode | How it works | Best for |
| --- | --- | --- |
| Upload extracted | Sends existing local files and folders. Resume is supported when the server and source allow it. | Large files, unreliable networks, or content already extracted |
| Extract & transfer | Reads supported archive members and sends them as they are extracted, without storing a second full extracted copy on the PC. | Saving PC disk space, especially smaller archives |

For streaming transfers, if the current archive member is interrupted, that member starts from the beginning when you resume. Previously verified staged members are retained. For a large single file, extracting first and then uploading is usually safer if your connection is unreliable.

## 4. Choose destination and review

Select **Main storage** or **M.2 SSD**, if available. The app shows used/free capacity and an estimate after the selected transfer, whenever the console can report this information. If space cannot be verified, check it yourself before proceeding.

Click **Inspect** to see the proposed items, sizes and destinations. Review all paths, especially any unfamiliar file types. Select eligible items or deselect items you do not want to upload.

Homebrew image files (.exfat) and complete folders ending in -app are recognised automatically; check the proposed homebrew destination for the selected storage. Other recognised items must be reviewed, particularly unfamiliar file types.

Package files (.pkg or .fpkg) require an explicitly chosen existing destination folder rather than being automatically installed. If the expected folder is missing on your console, choose a suitable existing location or leave those items unselected. The transfer application only copies selected files; it does not mount, install, activate, or launch them.

Click **Review & queue** to see the transfer plan, available capacity and existing-file conflicts before starting.

### Existing files

When a destination already exists, choose:

- **Overwrite**: replace the selected destination after the new copy has been staged. The old copy is retained as a backup, so allow extra storage.
- **Skip**: do not transfer that item.
- **Resume**: continue a compatible existing partial upload after checking the bytes already present. This option is not offered for streaming archive members.

Tick **Do for current queue** to apply the decision to the remaining compatible conflicts in that plan only.

## 5. Transfer queue and verification

The queue displays each job, its current file, uploaded amount, speed, ETA and destination. **Details** opens per-file/folder progress and recent events.

- **Pause** stops an active operation safely.
- **Start / resume** starts a selected queued or paused job after checking the console and destination again.
- **Cancel** cancels a selected job without silently deleting retained files or staged partials.
- **Clear finished** removes completed queue entries.

Incomplete transfers are staged separately before the finished file or folder is published to its final destination. Your PC originals remain intact.

When a resumed upload reaches 100%, the app may enter **Verifying**. It reads the remote data back and compares it with the local source. The queue's uploaded percentage remains separate from the check percentage. For example, **Uploaded 100% / Verifying 27%** means all bytes are on the console, but the integrity check is still underway.

A large readback can take several minutes or longer. Wait for **Completed** before treating the file as ready. If you pause during verification, the staged upload is retained; the comparison may start again when you resume. Do not delete or move the local source during a transfer or resume.

## Updates

The app checks the official repository for a newer stable release when opened and offers an update notification when one is available. You can also choose **Check for updates** on Home.

When an update includes the expected EXE and a SHA-256 digest, you can choose **Download update**. The app checks the published file size and digest before saving it. Close the old version after active work is finished, then run the new verified EXE. The app does not overwrite or launch the executable automatically. Existing settings and queue history are retained.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| Console does not connect | FTP server running, correct current local IP and port, both devices on the same network, and correct credentials. |
| Storage shows unknown | Storage reporting may not be supported by your server. Check free space on the console before transferring. |
| Download does not start | Confirm the website actually begins sending a file. Follow its normal access and verification requirements; wait if the host is busy. |
| Transfer appears to go backwards | Check the state. Verifying refers to readback progress, separate from uploaded bytes. |
| Resume is unavailable | The source, server or transfer mode may not support safe resuming. Run the connection diagnostic with a small test first. |
| Archive cannot be inspected | Check the archive is complete and supported, and that 7-Zip is available for supported .7z/.rar archives. |
| Transfer is slow | Ethernet, PC disk speed, console storage and the FTP server all affect throughput. Internet and FTP are separate bottlenecks. |
| Closing the app | Pause or finish active work first. Reopen it, reconnect to the same console, select the saved job and choose Start / resume. |

## Privacy and safety

The app stores settings, source configuration, download/transfer history and its browser profile per Windows user under `%LOCALAPPDATA%\PS5DownloadTransfer`. FTP passwords entered in Settings are session-only. Do not share your personal app-data directory or exported sources if they contain private links. No private console IP, account data or download history is bundled into the standalone release.

FTP is not encrypted. Use a trusted local network; do not expose your console FTP server to the public internet. The EXE is currently unsigned; download only from the official Releases page and respect Windows security warnings. Verify the publisher and release integrity before running.

This is an independent utility, not affiliated with Sony or PlayStation. Use it only for content and devices you are authorised to access.

## For maintainers

The source-list JSON is a configuration object with a sources array. Each source has a name and an address containing an absolute local path or an HTTP(S) JSON endpoint. A compatible catalog contains a packages array, with title, titleId and downloadLinks records (name and URL) and optional description, category, version, creation date and size metadata. Use only catalog data you are authorised to distribute.

- Set `APP_VERSION` in `update_config.py` before each release; the version label and updater use this single value.
- The official repository is `OnSomeInsulin/PS5-Download-and-Transfer`.
- Build from source in Windows x64 with Python 3.11, Tkinter and PyInstaller 6.22.3 using `Build EXE.ps1`. The output is in `dist`.
- Publish a stable GitHub Release tagged `v1.0.0` (or the matching incremented release version), marked latest, with an asset named exactly `PS5-Download-and-Transfer.exe`.
- Local regression tests use synthetic files and a local FTP fixture; install `pyftpdlib` in the test environment and run `py -3 -m unittest -v test_ps5_transfer test_source_config test_updater`. Use a disposable `PS5_DOWNLOAD_TRANSFER_DATA_DIR` in development to avoid touching real settings.
- The packaged EXE supports an isolated `--self-test <report.json>` mode for local smoke testing. Code signing is recommended for public distribution.
