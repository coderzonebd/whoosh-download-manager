# Changelog

All notable changes are listed here, newest first. Versions follow [Semantic Versioning](https://semver.org); releases are cut on `pub` (see [ADR 0006](docs/adr/0006-dev-and-pub-branches.md)).

## 1.0.0-beta.5 (2026-12-02)

A tidier main window, and the extension on the Chrome Web Store.

### The main window
- **One look across the window.** The yellow button is the web's pill again; buttons with only an icon are square; checkboxes follow the app's colours (the system ones lost their label colour after switching theme); Settings, History and "Connect your browser" share one header and one column; "Clear history?" dims the whole window like "Remove?".
- **The library:** categories and queues have their icons, so labels line up; "Connect your browser", History and Settings stay at the bottom while the rest scrolls; a label too long for the sidebar (Bangla "Connect your browser") takes a second line instead of being cut short.
- **The details:** names wrap between words, and only long paths and addresses break anywhere; the × sits in the title row. Between 900 and 1200 px, where the details open over the list, Speed and Time left make way for the name. Completed downloads show a full bar; in Arabic the percentage sits at the far end.
- **"Connect your browser"** shows a browser's link error on its own card, with Check again and Done at the top.
- **The download dialog:** a line above its buttons, even margins, and the progress facts in two aligned columns.

### Browser extension
- **Publishing a release submits the extension to the Chrome Web Store too,** as it does to Firefox Add-ons and Edge Add-ons (API v2, a service account; `.github/scripts/cws-submit.mjs`). A version still waiting for review is withdrawn first, so the newest one is reviewed.
- **The extension is on the Chrome Web Store:** https://chromewebstore.google.com/detail/mpcllangiikiaedbgpmadpomfdnnlejj. "Connect your browser" now sends Chrome, Brave and Vivaldi users there instead of the GitHub release page, and the installers offer it to Chrome and Chromium (on Windows through the browser's external-extension key; on Linux from `/usr/share/google-chrome/extensions/` and `/usr/share/chromium/extensions/`). The browser asks once before enabling it.

## 1.0.0-beta.4 (2026-11-26)

The tray, the main window and the browser's prompt are native: about 20 MB in the tray instead of 220 MB. The extension is on its way to the Chrome Web Store.

### Less memory in the tray
- **The tray icon is now a small process of its own** (`wdm-tray`, a few megabytes, no web view). The app with its window (`wdm-desktop`) runs only while a window is open: closing the window ends it, and the tray starts it again when you open WDM, a `whoosh://` link arrives or the browser hands over a download. Started at login, only the tray runs. Measured on Linux (all of WDM's processes): **about 20 MB in the tray**, down from about 220 MB with the window hidden in 1.0.0-beta.3 (or 70 MB when it was never opened); the window itself still takes about 220 MB while it is open.
- **The main window is native too.** Opening WDM shows a window drawn without a web view: the downloads by state, category and queue, the list with its progress, sorting and selection (Ctrl, Shift, right click), the details of the selected download and the status bar, in every language and light or dark. About 25 MB while it is open, against about 220 MB for the web window. Settings are native as well (language, theme, folders, downloads at once, connections, speed limit, browser confirmation, launch at login, keeping WDM in the tray, updates, crash reports); History (search, completed or failed, Retry, Show, clearing entries) and "Connect your browser" (link each browser, get the extension) are native too, and the first run opens on "Connect your browser" in the native window. The speed by time of day, and checking for and installing a new version, are native as well, so the main window no longer opens the web window for anything.
- **The main window opens at a comfortable size and keeps yours:** 1240×780 the first time, then the size it was closed at. It still fits down to 760×440: the toolbar's buttons turn into icons when their words do not fit, the details open over the list instead of beside it below 1200 px, and below 900 px the list leaves out Speed and Time left. The library scrolls when the window is short.
- **A click on a download shows its details,** a click on another switches them to it, and their × hides them until the next click. Long names, folders and addresses wrap inside the panel.
- **Downloading takes a third of the memory.** With 8 files of 200 MB downloading at once, the daemon's peak fell from 71.6 MB to about 21 MB, and the batch finished faster (4.7 s instead of 7.8 s on GitHub's Windows runner, where IDM took 5–8 s). The comparison with IDM runs as a workflow (`apps-vs-idm.yml`).
- **The prompt window is native.** A download caught in the browser, or a page sent with "Download with WDM", is now asked about in a small window drawn without a web view (`wdm-prompt`): about 20 MB while it is open, instead of starting the whole app with its browser engine, and nothing once it closes. It looks and works as before: the confirmation, the add dialog with the video format picker, then the progress and "Download complete", in every language (right to left for Arabic and Urdu), light or dark.
- The tray starts the daemon and starts it again if it stops, keeps the tooltip up to date, sends the "finished" and "failed" notifications while no window is open, opens the prompt window for the browser, and once a day has the app look for an update with no window. "A new version is available" (where installing needs the password) comes as a notification too, and the window shows it when it opens. Quit in the tray closes everything, a window included. Closing "Sort downloads into folders?" without an answer is remembered until WDM quits, not asked again each time the window comes back.

### Video and audio sites
- **yt-dlp, ffmpeg and the JavaScript runtimes look after themselves.** Missing ones were already fetched in the background; now WDM also installs every newer version it finds (checked once a day), instead of showing "available" until the next day's check. Settings no longer has a section for them. Only the copies WDM installed are updated: a program you put there yourself, or the system's own, is left alone.

### Release
- **The Chrome Web Store extension can reach the app.** The store assigned the extension's ID (`mpcllangiikiaedbgpmadpomfdnnlejj`) and every browser host manifest now allows it, so the copy from the Chrome Web Store (in review) connects like the GitHub build. Until the listing is live, "Connect your browser" keeps pointing Chrome, Brave and Vivaldi to the release page.
- **The browser extension reaches Firefox and Edge users by itself.** Publishing a release now submits the extension to Firefox Add-ons and Microsoft Edge Add-ons (`publish-channels.yml`); once a store has reviewed it, the browser updates everyone's extension. From 1.0.0 on only full releases go to the stores (until then the 1.0.0 betas do), so the stores always list a plain version. CI no longer runs on pushes to `pub`, which only takes tested PRs from `dev`.
- **The release page lists only what people need** to install and run WDM: 19 files instead of 28. The command-line archive now includes the browser's native host (`wdm-nmhost`), so the five separate host archives are gone. What only the release jobs use (`latest.json`, the store uploads, the package manifests, the SBOMs) is kept with the release run as its `release-internal` artifact.

## 1.0.0-beta.3 (2026-11-22)

Found by testing beta.2 on a clean Windows 11 and by hand on Linux: on a fresh Windows the browser connection and the background downloads did not start at all, and that is fixed here.

### Downloads sorted into folders by type
- **Like Internet Download Manager, downloads can go into a folder for their type** inside the download folder: `Programs`, `Compressed`, `Images`, `Video`, `Music` and `Documents`; other files stay in the download folder. The type comes from the final name, so a link without one (`download.php`) still lands in the right folder once the server names the file. A folder you pick for a download is used as it is.
- The desktop app asks once before it creates any folder ("Sort downloads into folders?"), and Settings → Downloads can turn it on or off. The add dialog shows which folder a file will go to. `wdm settings set organizeByCategory=true` does the same from the command line.

### Quit closes WDM completely
- **Quit in the tray stops everything:** the app, its daemon and the browser's host. Until WDM is opened again the browser keeps its downloads to itself; the browser's host no longer starts the app for a caught download after a quit. Downloads go on in the background while WDM runs in the tray (closing the window keeps it there); a daemon for the command line alone is `wdm daemon start`. The "Quitting also stops downloads" switch is gone.
- **No crash report on Linux.** The app exited while its window's page was alive, so WebKitGTK's web process crashed and Ubuntu showed "WebKitWebProcess closed unexpectedly" on every Quit. The windows are now closed first.

### Windows
- **The daemon and the browser connection start on a fresh Windows.** `wdm-daemon.exe` and `wdm-nmhost.exe` needed the Visual C++ runtime (`VCRUNTIME140.dll`), which a fresh Windows does not have: downloads did not start and the extension showed "Not connected". The C runtime is now linked into them, and the release fails if a Windows executable still imports it.
- **The install script works in Windows PowerShell 5.1.** `irm https://coderzonebd.github.io/wdm/install.txt | iex` stopped with "…-setup.exe is not in SHA256SUMS": PowerShell 5.1 returns GitHub's checksum file as bytes, not text. It is now decoded first.
- **Installing over WDM works while it runs.** The installer stopped with "Error opening file for writing: …\\wdm-daemon.exe". The installer and the uninstaller now stop the app, the daemon and the browser's host first, in that order, since the app starts the daemon again while it runs (a download resumes from its journal).
- **Uninstalling cleans up.** It removes the logon entries and the browser host manifests, and with "Delete the application data" ticked, all of WDM's data for that user (`%LOCALAPPDATA%\wdm`: download list and history, settings, resume journal, logs, media tools) and the WebView data. Downloaded files are never touched. Updates keep everything.
- **The browser host manifest holds a plain path** (`C:\…`, not `\\?\C:\…`); the app rewrites manifests written by earlier versions.

### Downloads
- **Files a server builds before it answers now download.** A report, an export or a zip made on request can take more than a minute before the server's first byte. WDM gave up after 60 s and asked again, which made such a server start over, so the download never began (seen with a PDF report). It now waits up to 5 minutes for the first answer, as Firefox does; a body that goes silent is still retried after 60 s.

### The app
- **The download list loads once the daemon is up.** When the app started before the daemon, "Couldn't load downloads: download.list timed out" stayed on screen; the list also did not load again after a reconnect. It now loads again on every reconnection, and when the first load failed.
- **The small prompt window no longer stays open with "Nothing is waiting."** It is destroyed rather than asked to close, asks again every two seconds while it is still there, and has a Close button.
- **The version shows in the status bar**, to the right of the connection state (with the daemon's too when they differ).
- **QuickJS no longer looks like a failed download.** It is only Deno's stand-in for YouTube: while Deno is ready, Settings says so instead of offering to download it.

## 1.0.0-beta.2 (2026-11-20)

### Faster on Windows
- **Large downloads on Windows are about twice as fast.** NTFS fills a file with zeroes up to wherever it is written, so the segments WDM writes near the end of a big file made Windows write most of it twice. The file being downloaded is now a sparse file (where the filesystem has them: NTFS, ReFS), which has no such fill. A 1 GiB download on a GitHub Windows machine went from 12.9 s to 6.2–7.6 s, ahead of curl and Internet Download Manager.

### Measured against IDM
- **WDM vs Internet Download Manager on Windows**, in public: the benchmark drives IDM 6.43 resident, as people use it (`idm-warm`), next to WDM and curl. In six scenarios (1 GiB on a fast server; flaky, stalling and slow-drip servers; a per-connection throttle; high latency), 5 runs each and four run sets, WDM finished first in every one. The data is in `docs/bench/data/2026-11-19-gh-windows-idm-*`, the summary in the README.
- A *Bench kit* workflow builds the benchmark for Windows with a script, so anyone with IDM can repeat it, and runs the comparison on a GitHub runner, handling IDM's pop-ups (the completion dialog, the browser-integration notice, the trial reminder) that otherwise stop it taking new downloads.

### Usage numbers, without tracking
- The desktop app now asks its update feed at `wdm.coderzonebd.com` first (GitHub stays the fallback). The feed counts update checks per day, operating system, processor type and version, and nothing else: no IP address, no ID, no logs. That count is how we know roughly how many copies are in use; it is public, and docs/privacy.md explains it. You can turn the daily check off in Settings → Updates.
- Release download counts are recorded daily on the repository's `stats` branch.

## 1.0.0-beta.1 (2026-11-18)

The first public beta: Windows (x64, ARM64), macOS (universal), Linux (x64, ARM64; AppImage, .deb, .rpm), Android (arm64) and the browser extension. Installers are not code-signed yet (Windows SmartScreen and macOS Gatekeeper warn on first start).

### Release
- **Versions:** the browser extension's version is numbers only, so a pre-release `X.Y.Z-beta.N` ships as a version just below `X.Y.Z` (`1.0.0-beta.1` → `0.65535.65535.1`, shown as `1.0.0-beta.1` in Chromium), and stores accept the release after it. Android's versionCode gets two more digits so each beta and its release differ (`1.0.0-beta.1` → 100000001, `1.0.0` → 100000099).
- **Install script on macOS:** a Mac with Homebrew installed no longer stops at our tap, which carries full releases only: a beta, a pinned version or a failed `brew install` takes the `.dmg` instead.
- **No .rpm and no MSI for pre-releases:** RPM and WiX refuse the `-` of a pre-release version. Fedora and openSUSE get the AppImage during the beta (the install script picks it); Windows gets the NSIS installer.

### Installing and updating
- **One command to install on every system:** `winget install --id CoderZoneBD.WDM -e`, `brew install --cask coderzonebd/tap/whoosh-download-manager`, or one universal script, `packaging/install/install`, which is both a shell and a PowerShell script and works out the system itself: `curl -fsSL …/install | sh` on Linux and macOS (apt, dnf or zypper through the signed WDM repository, else the AppImage; Homebrew, else the `.dmg`) and `irm …/install | iex` on Windows (winget, else the per-user installer). It checks every download against the release's `SHA256SUMS`.
- **The app keeps itself up to date.** It downloads a new version quietly and installs it when nothing is downloading and the window is closed, or when you quit; downloads resume after the restart. A Linux package (.deb, .rpm) asks first, since installing needs the password, and is installed through dpkg/rpm so apt and dnf know the version. Copies a package manager owns (Flatpak, Scoop, the AUR) leave updating to it, and Settings shows its command.
- **Release automation:** a published release goes to the apt/rpm repository (Cloudsmith), winget (Komac), the Homebrew tap and the AUR, each once its secret is set. The cask says `auto_updates`.

### Android
- Fixed on a phone (TECNO BG6, Android 13): the release app's video tools failed to unpack (R8 had broken the library's unzip; it is kept now); the UI never reached the engine ("Reconnecting…") because the network config allowing ws://127.0.0.1 had not been merged; and every download into the Download folder ended in "Permission denied", since Android's shared storage refuses hard links (`EACCES`) and the engine now falls back to claiming the name and renaming. A link shared while the add dialog is open replaces the one in it.
- **Video and audio sites on the phone:** YouTube, Facebook and every other site yt-dlp knows work as on the desktop (quality picker, playlists, audio only). yt-dlp, ffmpeg and QuickJS come inside the app (youtubedl-android's Python build, GPL-3.0), are unpacked on the first start after an install (a few seconds), and the engine runs them as separate programs. yt-dlp updates itself from its GitHub releases at most once a day. The APK is now 64-bit ARM only (every phone on Android 11+), since these tools add about 50 MB per processor type.
- **Downloads go on in the background:** while something downloads or waits, a foreground service keeps the app (and the engine in it) alive with a notification ("Downloading 2 files · 3.4 MB/s"); it goes away when nothing is left. The engine drives it (`WdmPlugin.setActive`), so it works with the app's screen closed. Android 13+ asks once to allow the notification.
- **Files land in the phone's Download folder**, where every file manager finds them (was the app's private folder under `Android/data`).
- **Share → Whoosh Download Manager:** a link shared from any app (browser, YouTube, chat) opens the add dialog with it.
- **New versions install from the app:** it looks for a newer GitHub release that has an Android app (betas while it is a beta) and offers *Update*: the app downloads the release's APK, checks it against the SHA-256 GitHub lists, and hands it to Android's installer, which asks once to confirm (the first time, also to allow installs from WDM). On Android 12+ later updates may install without asking. Android refuses an APK signed with another key. Without a checksum, *Get it* opens the release page.
- **Release builds of the Android app:** the release workflow builds `Whoosh-Download-Manager_<v>_android.apk` (64-bit ARM) and an `.aab` for Google Play, signed with the upload keystore from the `release` environment (a dry run uses a throwaway debug key; a tagged release without the keystore ships no Android app). The tag check covers the app's version too.
- Release builds of the Android app connect to their own download engine: plain `ws://` is allowed to `127.0.0.1` only (a network security config); everything else stays HTTPS-only. Debug builds keep plain HTTP for `tauri android dev`.
- **First Android app** (`apps/mobile`, Tauri 2): the shared UI over the same download engine, which runs inside the app (the daemon's library, on 127.0.0.1 with its token) since a phone keeps no second process alive. Builds for arm64, 32-bit ARM and x86_64 phones, Android 11 and later. HTTPS is checked against Mozilla's root certificates for now. Not yet: downloads that keep going with the app closed, saving to the shared Download folder (files go to the app's own folder), share-to-WDM, a phone layout, and media downloads.
- **A phone layout** (`MobileApp`): a top bar with the live total speed, search and a menu (History, Settings); filter chips with counts; cards with progress, speed and time left and one round button for the next step (pause, resume, retry); an Add button at thumb's reach; a download's details in a sheet. Every dialog becomes a bottom sheet on a narrow touch screen, which follows a finger dragging it down and closes when let go far or fast enough. Android's back gesture closes the topmost sheet or page. The app keeps clear of the status bar, the navigation bar and the keyboard (the Android shell passes their sizes as CSS variables) and colours the bars' icons to match the theme. Touch-sized text and controls; Settings leave out the list layout and the folder path.
- Dialogs scroll their body when taller than the window (a long add form, a phone in landscape) instead of running off the bottom; a dialog title holding one long file name wraps.
- History: on a narrow window the buttons go under each entry instead of squeezing its size and date.
- The daemon's engine start-up moved into the library (`wdm_daemon::engine`) so the Android app can run it in-process; `wdm-net` builds for Android.

### Downloads from the browser
- **Small installers (about 20 MB instead of 170–240 MB):** yt-dlp, ffmpeg and Deno are no longer inside them. The app fetches them quietly in the background soon after its first start, from their projects' releases and checked against the checksums those publish, retrying every ten minutes when offline; ordinary downloads work from the first second. `wdm-media-bundle` and `--media-tools-dir` stay for distribution packages and offline setups.
- **Deno** is yt-dlp's JavaScript runtime for YouTube on the desktop, fetched with the other tools: it solves YouTube's challenges several times faster than QuickJS (a format list in about 7 s instead of 20–30), and QuickJS stays as the fallback. A Deno, Node.js or Bun already on the computer still wins. Zip archives are unpacked in-process (Linux's tar cannot read them).
- **A download from the browser while WDM is closed** (app and daemon both stopped) is no longer left to the browser: the native host starts the app, holds the hand-over until its daemon answers (up to 15 s), then hands it over; the extension waits up to 20 s instead of 4 when it last saw no daemon.
- AppImage: programs started from it (`xdg-open`, the file's app, yt-dlp, ffmpeg) no longer inherit the image's library paths, which made system programs load the image's `libsystemd` and fail.
- **Playlists.** A video opened from a playlist or a YouTube mix (`list=` in the address) offers *This video* or *Whole playlist (N)*; a playlist page offers the playlist. The whole playlist becomes one download per video, named after its title, at the chosen quality (or the nearest below) or as audio. yt-dlp lists it without opening each video (`--flat-playlist`): at most 1000 videos, 100 for a mix, which never ends. The daemon prepares two media downloads at a time, so a playlist does not start dozens of yt-dlp processes. Protocol: `MediaProbeResult.playlist`.
- YouTube pages no longer fail with "media.probe timed out after 30000 ms" when yt-dlp solves YouTube's challenges with QuickJS (20–30 s): the app waits as long as the daemon does (200 s for `media.probe` and `media.add`), and after 8 seconds says that some sites take up to half a minute.
- A long post caption as the video title (Facebook, Instagram) stops at two lines instead of widening the add dialog.
- Linux: the folder picker is the system's own dialog (the desktop portal) instead of GTK's in-process one, which could abort the app when the icon theme's images failed to load.
- "Check for a new version" before any release is published says the app is up to date instead of "Could not fetch a valid release JSON"; a message already showing is not shown twice.
- **Videos that need you signed in.** "Download with WDM" now hands the app the browser's cookies for that site with the page, so Instagram, Facebook, Reddit, Vimeo, members-only and age-restricted videos probe and download as they play in the browser. The daemon keeps them in memory for an hour, never shows them to the app's windows, and gives yt-dlp a cookie file for that site only.
- **YouTube's JavaScript challenges are solved.** yt-dlp now gets a JavaScript runtime: the computer's own when it has one (Deno, Node.js 20+, Bun), else **QuickJS**, a third managed tool next to yt-dlp and ffmpeg (shipped in the installers, fetched from quickjs-ng's releases on the first YouTube page otherwise, checked against GitHub's SHA-256 for the file, updated with the others, shown in Settings → Video and audio sites). Without one YouTube offers fewer formats. The daemon logs which one it uses.
- **Download videos from the browser, like IDM.** Pointing at a video of a reasonable size (or starting one) shows a small "Download with WDM" button at its top-right corner (only its icon on narrow videos; in fullscreen, embedded players and single-page sites such as YouTube too). It works on sites that stream through MSE, where there is no file to catch: the button hands the page to the app, whose add dialog probes it with yt-dlp and lets you choose video or audio, the quality and subtitles. The toolbar popup has the same as "Download this video with WDM" at the top of *Media on this page* on every web page. The button lives in a closed shadow root, never shifts the page, can be reached with the keyboard, stays away from excluded sites and can be turned off on the options page ("Show a download button on videos", on by default). The store builds of the extension show neither on YouTube and the other store-blocked sites.
- *Media on this page* leaves out audio and video files under 100 KiB (page sounds such as YouTube's own UI clicks); streams and files of unknown size are still listed.
- **The prompt window.** What the browser hands over is asked about in a small window of its own (about 520×440, always on top, not in the Dock or taskbar), like IDM's "Download File Info": downloads waiting for confirmation and pages offered by the video button, one at a time; it closes itself when nothing is left. The main window no longer comes up for them, whether it is open or hidden in the tray, and starting a download from the prompt does not show it. When the app is not running, the native host starts it with `--prompt`: it stays in the tray with its main window hidden and opens only the prompt window; a running app gets `--prompt` from a second start and opens (or brings forward) the one prompt window, whichever window heard of it first.
- **Progress and "Download complete" in the prompt window, like IDM.** A download started there (a confirmed browser download, a video page from the button) is followed: the window shows its progress, speed and time left with Pause/Resume and **Hide**. Hidden, it goes on in the background, and when it ends the window comes back with **Download complete** (size, time taken, where it was saved; **Open**, **Open folder**, **Close**) or the reason it failed (**Retry**). Open and Open folder go through the shell, which asks the daemon where that download's file is: the window names a download, never a path, and only a completed one opens.
- **Cancel in the progress window**, next to Pause and Hide. It takes two clicks (the first turns it into "Click again to cancel" for a few seconds), so a stray click never throws away a nearly finished download; it removes the download and its partial file.
- The progress window says "Waiting for the server… WDM tries again by itself" (with "—" for speed and time left) while a download has no connection open, instead of a "Downloading" that sits at 0 B/s; how a download ended (complete, failed) eases in.
- Completed downloads get **Open** and **Open folder** in the main window's details too.
- Long values no longer break the layout: the details heading stops at three lines (the full name is under "Saved to"), the history keeps "412 MB" and the date whole next to a long folder, the classic list's default columns fit a default window (and a number wider than its column loses its end with an ellipsis, never its start: "1,072 days" no longer read "072 days"), times left of ten days or more show only days, and the folder field no longer hides the start of the path under its icon in right-to-left languages.
- The daemon logs (at `info`, kept in release builds) when a failure makes a download wait a second or more before opening new connections, with the reason, so a download stuck at 0 B/s can be explained.
- The prompt window now also comes up while the app sleeps in the tray (closed, or ⌘Q on macOS). The system may suspend a hidden window's page while it stays connected, so the daemon counted the app as there and nothing opened the prompt; the shell now watches the daemon itself and opens it for a waiting download, an offered page or a followed download that ended.
- Protocol: `media.offer` (the extension's session only; answers `needsApp` when no desktop window is connected, so the native host starts the app), `media.offers`, `media.takeOffer` and `event.media.offered`. The daemon keeps offered pages in memory for 10 minutes, at most 16. See PROTOCOL.md, "Pages offered by the extension".
- "Ask before downloading from the browser" (on by default; Settings → Browsers, `wdm settings set confirmBrowserDownloads=false`): a download the extension hands over waits for you, like IDM's "Download File Info". A dialog (now in the prompt window, above) shows the size, whether it can pause and resume, and where it comes from; you can change the file name, folder, category and queue, then **Start download**, **Download later** (kept paused, or with its queue when that queue is stopped; also Escape) or **Cancel**. Several waiting downloads are asked about one at a time, oldest first, also ones that were waiting when the app opened. Downloads from the app, the command line and `whoosh://` links never ask.
- When no app window is open, the native host starts the desktop app for it (with `--prompt`, see above): the app bundle on macOS, `wdm-desktop` next to the host on Windows and Linux. Command-line-only installs and AppImages start nothing; the download waits until the app is opened.
- Protocol: `download.confirm`, `AddResult.awaitingConfirmation`/`needsApp`, `DownloadSummary.awaitingConfirmation`, `Settings.confirmBrowserDownloads`; the daemon itself marks the extension's downloads (`AddParams.fromBrowser`), whatever the request says. See PROTOCOL.md, "Downloads from the browser".

### Download details
- "Time taken" for a finished download: how long it actually downloaded, without the time it was paused, queued or waiting, with its average speed. The daemon keeps the active time per download across restarts (`DownloadSummary.activeMs`); downloads from older versions, and media downloads, do not show it.

### Release engineering
- The Homebrew cask, Scoop manifest and AUR package are named `whoosh-download-manager`, after the app (Homebrew derives cask tokens from the app name); they install the `wdm` command.
- The Windows MSI has a fixed upgrade code (`bundle.windows.wix.upgradeCode`), so a later rename can still upgrade existing MSI installs in place.
- Desktop release assets are named after the full product name, with hyphens instead of spaces: `Whoosh-Download-Manager_<version>_x64-setup.exe`, `…_x64_en-US.msi`, `…_x64_portable.zip`, `…_universal.dmg`, `…_universal.app.tar.gz`, `…_amd64.AppImage`, `…_amd64.deb`, `Whoosh-Download-Manager-<version>-1.x86_64.rpm` (and the arm64/aarch64 ones), with their updater `.sig` files; `latest.json`, SHA256SUMS, the attestations and the generated package manifests use the same names. The deb and rpm package name is now `whoosh-download-manager`, and the media tools are installed under `/usr/lib/Whoosh Download Manager/media-tools`.
- Releases ship the command line: `wdm-<version>-<platform>` archives with `wdm` and `wdm-daemon` (and `wdm-autostart.exe` on Windows) for Linux x64/arm64, macOS universal and Windows x64/arm64, next to the `wdm-nmhost` archives. `wdm-labserver` is a test server and is no longer released.
- Desktop builds for Linux ARM64 (AppImage, `.deb`, `.rpm`) and Windows ARM64 (NSIS installer, portable zip) on GitHub's free arm64 runners. The Windows portable zip now carries the daemon and the native host next to the app.
- The installers connect the browsers: the NSIS installer registers the native messaging host for the user (`wdm-nmhost --register --offer-extension`), the MSI and the `.deb`/`.rpm` install it for every user, and each asks Microsoft Edge to offer the extension from Edge Add-ons once its ID is known. Chrome, Brave and Vivaldi get the same offer through the Chrome Web Store behind a switch that stays off until a Chrome Web Store ID exists. Uninstalling removes all of it. The store IDs live in one file, `packaging/browsers/extension-ids.json`; `packaging/browsers/README.md` says how to fill them in.
- `wdm-nmhost` allows the store IDs from that file, offers the extension with `--offer-extension` (Windows registry, macOS `External Extensions`), and `--unregister` withdraws the offer.
- A "Connect your browser" page in the desktop app, on the first run and in Settings → Browsers: for each browser in use, whether it is linked to Whoosh Download Manager and has the extension, with one button for the next step (link it, or open the store; until a store lists the extension, the release page with the GitHub Chromium zip to load unpacked). The app also registers the host for the user at start where no installer did (macOS, AppImage).
- In-app updates through `tauri-plugin-updater`: our minisign public key is pinned in `tauri.conf.json`, updates come from a feed that every published release updates, pre-releases included (`latest.json` on the `updater` branch, kept by the new *Updater feed* workflow; full releases also go to `stable.json`), Settings → Updates checks on request and installs with a restart, and a daily check (on by default, can be turned off) only shows a notice.
- Each release carries `wdm-<version>-package-manifests.tar.gz`: the winget, Scoop, Homebrew cask, Flathub and AUR manifests filled in with that release's version, URLs and SHA-256s (`.github/scripts/package-manifests.mjs`). Nothing is submitted automatically. The AUR package now also builds and installs `wdm-daemon` and `wdm`.
- Releases also carry `wdm-chromium-<version>.zip`, the GitHub build of the extension for Chrome, Brave and Vivaldi until the Chrome Web Store listing: it keeps the public key, so the native host accepts it when loaded unpacked.
- A release workflow dry run (*Run workflow* on a branch) no longer touches the `release` environment: it builds everything unsigned without any secret, and never drafts a release. The Windows installers' `wdm-daemon.exe` and `wdm-nmhost.exe` are now signed by SignPath along with the app (once SignPath is set up).
- Internal names follow the product name (**WDM**): the command is `wdm`, the binaries `wdm-daemon`, `wdm-nmhost`, `wdm-autostart`, `wdm-desktop`, `wdm-media-bundle` and `wdm-labserver`, the crates `wdm-*` (`wdm_core`, …), the npm packages `@wdm/*`, the environment variables `WDM_*` (`WDM_DATA_DIR`, `WDM_DAEMON_BIN`, `WDM_CRASH_DSN`, `WDM_BUILD_SLOTS`, …; the GitHub secret is still `WHOOSH_CRASH_DSN`), in-progress files `<name>.wdm-part`, the release archives `wdm-<version>-…`, and the Homebrew cask, Scoop manifest and AUR package `wdm`. The data directory is now `wdm` (`~/.local/share/wdm`, `~/Library/Application Support/wdm`, `%LOCALAPPDATA%\wdm`): the first daemon, command, native host or app to start after the update moves an existing `whoosh` directory there (downloads, history, settings and token keep working; while an old daemon still holds it open, the old one is used until the next start), and the daemon then renames the `.whoosh-part` files of unfinished downloads once, so they resume. `wdm daemon autostart on|off` also removes the old `Whoosh daemon` logon entry, and the extension reads a saved Alt+click choice of `whoosh` as `wdm`. Unchanged: the app id and native messaging host name `com.coderzonebd.whoosh`, the extension IDs, the `whoosh://` links, the repository, the winget id and the `Whoosh-Download-Manager_` asset names.
- `docs/release.md` lists exactly what the owner sets up for a free release: the updater key secret, SignPath, Firefox Add-ons and Edge Add-ons.

### Accessibility and QA
- Automated accessibility checks: axe-core (WCAG 2.2 A/AA and best practices) runs in Chrome for Testing on the download list (Classic and Modern), the add dialog, settings, a queue with its schedule and the queue dialog, history and the media format picker, in English and Bangla, in the light, dark and high-contrast themes (`pnpm --filter @wdm/ui test:a11y`). It is a blocking CI job.
- Fixed what it found: progress bars had no accessible name; the sidebar's three groups were landmarks with the same names as sections of Settings; the download list had no page heading (each view now has one, the queue's name in a queue).
- End-to-end tests drive the UI against a real `wdm-daemon` on a temporary data directory, downloading from the labserver: add, pause and resume, bulk remove with the row checkboxes, creating a queue, and a media probe through a fake yt-dlp (`pnpm --filter @wdm/ui test:e2e`; a CI job, non-blocking for now). The page connects through a relay in the test process that drops the browser's `Origin`; the daemon's origin check is unchanged and nothing test-only ships.
- A manual screen-reader checklist for NVDA, VoiceOver and Orca: [docs/qa/screen-reader.md](docs/qa/screen-reader.md). Not run yet.

### Crash reports
- Crash reports are **on by default and can be turned off** (Settings → Privacy → *Send crash reports* in the desktop app; the owner's decision of 2026-11-14, amending MASTER-PLAN §5 and ADR 0007). Panics in the app or the daemon and uncaught errors in the app's window are reported to the project's hosted GlitchTip (Sentry protocol), to help fix bugs and so the beta can measure its crash-free rate.
- Told once: on first run a short, dismissable notice ("Whoosh Download Manager sends anonymous crash reports to help fix bugs. No file names or links. Turn off in Settings.") links to the switch. A choice the user saved is always kept.
- A scrubber runs on every report and breadcrumb before it is sent and removes links, query strings, file names and paths, cookies, headers, tokens, e-mail and IP addresses, and the user and computer names; stack frames keep only `crate/src/file.rs` and the line. No performance tracing, no sessions, no default PII. See [docs/privacy.md](docs/privacy.md).
- The service's address comes from the build-time `WDM_CRASH_DSN`. Builds without it contain no active reporter, hide the switch and the notice, and send nothing.

### Video and audio sites (yt-dlp, ffmpeg)
- Desktop and GitHub builds download from video and audio sites. The add dialog notices a video page and offers a format picker: video at a chosen quality (or the best), audio only (as it is, or MP3), and subtitles. Store builds of the extension never offer it.
- yt-dlp and ffmpeg are separate programs, fetched by the daemon the first time they are needed from their official releases (yt-dlp's GitHub releases; ffmpeg's LGPL builds from BtbN on Windows and Linux, and Martin Riedl's release build on macOS) and checked against the published SHA-256 before use. Linux uses the system's yt-dlp and ffmpeg when there is no managed copy; macOS uses a Homebrew ffmpeg if present.
- Every desktop installer (NSIS, MSI, portable zip, dmg, AppImage, `.deb`, `.rpm`; x64 and ARM64, macOS universal) now ships yt-dlp and ffmpeg, so video and audio sites work right after installation with nothing to download first. The release workflow fetches them with the new `wdm-media-bundle` from the same upstreams and with the same checksum checks as the first-use download, joins the two macOS ffmpeg builds into one universal program, signs them on macOS like the app, packs them in uncompressed tars on Linux (the AppImage bundler rewrites every ELF program it finds), records the versions in `media-tools/manifest.json` and the job summary, and checks the copies inside the built bundles. The app passes them to the daemon (`--media-tools-dir`), which shows them as ready at once, copies them into its data directory (checked against the manifest) and updates them there as before; an app update with newer tools replaces older copies. The command line and source builds keep the first-use download. Licence texts, a notice and a written source offer for ffmpeg ship next to them ([packaging/media-tools](packaging/media-tools)).
- Settings → Video and audio sites shows both tools with their version, source and licence, checks for updates on request, updates them, and can check once a day.
- Formats with a plain HTTP(S) link download through Whoosh Download Manager's engine (several connections, resumable, crash-safe, in queues and under the scheduler); ffmpeg then joins video and audio without re-encoding. Expired links are refreshed through yt-dlp automatically. Streaming formats (HLS, DASH fragments) are downloaded by yt-dlp itself.
- No shell, no config files, no browser cookies unless the extension passed one for the page, no DRM circumvention.

### Desktop app
- Fixed: launch at login kept the path of the program it was set up with, so after the update that renamed `whoosh-desktop` to `wdm-desktop` it pointed at nothing. While it is on, every start now writes it again with the current path.
- Fixed: *Start download* / *Download later* in the browser-download confirmation failed with "download.confirm is not supported by this daemon": the media layer the daemon serves the engine through did not pass `download.confirm` on. And a long host or file name no longer widens the confirmation and add dialogs past their edge (it truncates).
- Fixed: the segment map of a large finished download showed only its first few blocks filled (float steps of the block size drifted and stopped the loop; each block now takes its own overlap). Seen on a 689 MB video.
- Video and audio downloads (yt-dlp) also show *Time taken* and *Average speed*: the time each run spends preparing, downloading and finishing is added up, pauses excluded.
- macOS: ⌘Q keeps the app in the menu bar, the same as closing the window (when "Closing the window keeps Whoosh Download Manager in the tray" is on); the app leaves the Dock while only its menu bar icon is showing and comes back when the window opens. The menu bar icon's *Quit* quits. Tauri's built-in Quit item ended the process at once, so the app menu now has its own.
- Launch at login is on by default: an installed build turns it on at its first start, once, and says so with a link to Settings, where turning it off sticks.
- *Add download* fills in a download link from the clipboard (http, https or ftp), selected so typing replaces it; nothing else on the clipboard is used.
- The app is called **Whoosh Download Manager** everywhere it shows its name, or **WDM** where space is short; never "Whoosh" alone. `productName` is now "Whoosh Download Manager", so that is the name of the macOS app (`Whoosh Download Manager.app`, menu bar, Dock), of the Windows Start menu entry, shortcuts and *Apps & features* entry, and of the Linux desktop entry. The sidebar shows "Whoosh" with "Download Manager" under it; the tray menu, tray tooltip (`WDM — ↓ …` while downloading), notifications, window titles, every UI language, the browser extension (popup, options, menus as "Download link with WDM", short name "WDM"), the macOS quarantine mark of downloaded files (Gatekeeper's "downloaded by"), the command line's `--help`, the installers' metadata (cask, Scoop, winget, Flathub metainfo, desktop entry) and the user documentation follow. The app id keeps its `whoosh` name; commands, binaries, packages and the data directory were renamed to `wdm` afterwards (*Release engineering*).
- If the background service (`wdm-daemon`) crashes or is killed, the app starts it again within about 5 seconds, also while the window is hidden in the tray (the webview's own reconnect is throttled there, so downloads stayed stopped until the window was opened). Found by killing the daemon mid-download on macOS.
- Fixed from a visual pass over every screen: action buttons in Settings, History, the queue bar, the add dialog and "Connect your browser" (Browse…, Add a time window, Connect your browser…, Check for a new version, Check again…) were drawn as plain text and now look like buttons; an input no longer grows taller when the field next to it has a longer hint (Settings, the queue dialog); on "Connect your browser" only *Done* is the yellow button, each browser's own step is a normal one. The accessibility suite now covers that page and fails when text is squeezed into a narrow column.
- Fixed: the labels of checkboxes (Settings, the add, queue and remove dialogs, the media picker) were squeezed into a 1rem column and overlapped, because the new selection checkbox shared their class name. The selection checkbox is now `.vy-pick`.
- New look, shared with the website: navy ink on white with a soft blue sidebar in light mode, deep navy in dark mode; a brand-yellow "Add download" pill; rounder controls; Baloo Da 2 for the wordmark and the primary button. Colours pass the contrast tests in every theme.
- Bulk selection you can see: a checkbox on every row and card adds it to the selection, and a box in the toolbar selects everything or clears the selection and shows how many are ticked.
- The desktop app is a client of the daemon ([ADR 0007](docs/adr/0007-phase2-plan.md)). It starts the bundled `wdm-daemon` when none is running, and finds it again after a restart.
- One instance per user: a second launch shows the first window.
- Closing the window hides it to the tray and downloads go on. Quit leaves the daemon running unless the user chose otherwise.
- System notifications when a download finishes or fails while the window is in the background.
- Installers ship `wdm-daemon` and `wdm-nmhost` next to the app.
- Named queues in the sidebar: create, rename and delete them, move downloads between queues (context menu, or the queue picker in the add dialog), start and stop a queue.
- A schedule per queue: start and stop times on chosen days, and what to do when the queue is done (nothing, sleep, shut down), with a one-minute countdown and a Cancel button.
- Speed limits by time of day in Settings.
- A history view of finished and failed downloads, with search and a filter; entries can be cleared one by one or all at once, and the files stay on disk.
- A native folder picker for the default folder and in the add dialog.
- `whoosh://add?url=…` links open the add dialog with the address filled in.
- Launch at login (off by default; it starts in the tray), and settings for "close to tray" and "Quit also stops downloads".
- Against a daemon without the `queues` capability, the queue and scheduler controls are hidden and no error is shown.
- Saving Settings no longer drops fields the screen does not show (such as `durability`).

### Languages
- Strings moved to Weblate-friendly files: the UI's in `packages/ui/src/lib/i18n/locales/<lang>.json` (i18next JSON v4, CLDR plurals), the extension's in `apps/extension/_locales/<lang>/messages.json` (WebExtension i18n, including the store name and description). Translations will be done on hosted Weblate; see [docs/translating.md](docs/translating.md) for how to help, the glossary and the Weblate setup.
- Ten more languages, seeded by machine translation and marked as such in the language picker with a link to help improve them: Arabic, Chinese (Simplified), Hindi, Indonesian, Portuguese (Brazil), Russian, Spanish, Turkish, Urdu and Vietnamese. English and Bangla are written by people; the Bangla was reviewed for consistent terms.
- The tray menu follows the app's language.
- Arabic and Urdu lay the app out right to left; context menus now open toward the reading direction.
- Percentages are formatted for each language (`%42,3` in Turkish), and "Remove “name”?" versus "Remove 3 downloads?" no longer relies on the plural form "one", which in Russian also covers 21.
- `scripts/i18n-import-ts.mjs` converts strings still written in the old `en.ts`/`bn.ts` format.

### Engine
- A download that already has bytes on disk no longer fails after ten failure rounds (about 80 s) of a dropped connection: it fails only once nothing has arrived for 5 minutes as well (`error_patience`), and keeps retrying every 30 s until then. Seen on a 1 GiB download that failed at 99 % when its last range stalled. Fatal errors (404 and the like) still fail at once.
- Servers that accept extra connections but starve them are learned: a connection that got its headers and then trickles (under 5 % of the median streaming connection, for about a second or 8 round trips) while others stream counts as refused, so the count is capped at the connections that stream and the starved ones' ranges go to them. Seen on a server that parks every connection beyond two per client at ~190 B/s, where WDM settled on one connection instead of two. The labserver reproduces it with `refuse = "trickle"` (scenario `conn-cap-trickle`).
- Queues and the scheduler: named queues, each running up to its own `maxActive`, kept across restarts; queues started and stopped at local clock times on chosen days (DST, time-zone changes and a sleeping machine handled); speed-limit windows by time of day, also over midnight; after-done actions (sleep or shut down) announced with `event.queue.finished` and run 60 s later unless cancelled. The daemon now advertises the `queues` capability.

### Browser extension
- The extension is named "Whoosh Download Manager (WDM)" in the browser and the stores (`extName`, all languages); the short name is "WDM". Version 0.1.2.
- Microsoft Edge Add-ons assigned the extension its ID (`lbcnfampnnfcbfacehkdjlggmbigpbdh`). It is in `packaging/browsers/extension-ids.json`, so the native host accepts the Edge store build and the installers offer it to Edge from the next release.
- The toolbar icon is the Whoosh Download Manager logo instead of the placeholder arrow. The Firefox manifest sets Firefox for Android 142 as its minimum, the first version that reads `data_collection_permissions` (an AMO validation warning). Version 0.1.1 across the app and the extension.
- Self-healing links: when a captured download's address expires (`needs_refresh`), the extension retries it with fresh cookies, then finds the fresh link on the page it came from (an open tab or a muted background tab), or takes over a new browser download of the same file, and hands it to the daemon with `download.refreshUrl`. When unsure it asks in the popup (badge `!`). Can be turned off.
- No more lost events after the native port's idle close: the port stays open while handed-over downloads run, and each time it opens the extension lists unfinished downloads to catch up.
- Options page: capture on/off, private windows, minimum size, file types, excluded sites, Alt+click behaviour (browser / send to Whoosh Download Manager / nothing), media detection, hover preconnect, self-healing.
- Store build (`build:store`, `package:store`): never captures, detects, offers or repairs anything on YouTube and similar streaming sites; the GitHub build is unchanged.
- Privacy policy (`apps/extension/PRIVACY.md`), store listing text, permission justifications and screenshots (`apps/extension/store/`).
- The e2e suite runs on macOS too, and covers self-healing, catch-up and the options page.

### Native messaging host
- `--register --browser brave` also writes Chrome's location (macOS: `~/Library/Application Support/Google/Chrome/NativeMessagingHosts`), which is where Brave looks; Brave never found the host before. Verified on macOS with Brave 1.99. `--unregister` removes each location once.

### Windows
- The engine, daemon and CLI are ported: the whole Rust test suite runs on Windows in CI and blocks a merge, like Linux and macOS ([docs/windows.md](docs/windows.md)).
- The data directory, `runtime.json`, logs, journal and state database are owner-only on Windows too: created with an owner-only access control list, checked by every client the way the Unix 0700/0600 modes are, and tightened when loose.
- `wdm daemon autostart on|off|status`: start the daemon at logon, per user and without administrator rights, through the new windowless `wdm-autostart` launcher. It sees, and can undo, Task Manager's "disabled" switch.
- `wdm get` and `wdm watch` treat Ctrl-Break like Ctrl-C.
- The journal's crash safety without a directory fsync is explained in the store (NTFS's ordered metadata log, `MOVEFILE_WRITE_THROUGH`).
- The state database tells WAL files apart on Windows too (volume serial and file index), so its once-per-file directory step runs once, as on Unix.

### Downloads
- Finished downloads carry the mark of the web, so the OS warns before running them: a `Zone.Identifier` stream on Windows (`ZoneId=3`, with the referrer and the download URL, minus user info, query and fragment), `com.apple.quarantine` on macOS, `user.xdg.origin.url` on Linux.

### Internal
- New crate `wdm-media`: the yt-dlp/ffmpeg tools, checksums, and the media layer over the engine. Its tests run a fake yt-dlp and ffmpeg (the test binary itself, printing canned JSON) against the labserver, without the network.
- New crate `wdm-client`: finding, starting, stopping and talking to the daemon, shared by the CLI and the desktop app.
- `Storage::mark_origin` in `wdm-core` (default: does nothing): the engine calls it before a download's final move.
- labserver: HTTP/3 tests no longer fail on Windows when the TLS port's number falls in a reserved UDP port range (`WSAEACCES`).

### Protocol
- Media ([PROTOCOL.md](docs/api/PROTOCOL.md#media-video-and-audio-sites)): `media.probe`, `media.add`, `media.tools`, `media.checkUpdates`, `media.updateTools`, `media.configure`, `event.media.tools`, `DownloadSummary.media`, and the `media` capability. The daemon implements them with the `media` feature (default on; `--no-media` turns it off at run time); the mock client too.
- Queues and the scheduler ([PROTOCOL.md](docs/api/PROTOCOL.md#queues-and-the-scheduler)): `queue.list/create/update/rename/remove/start/stop/cancelAction`, `download.setQueue`, `event.queues`, `event.queue.finished`, and `Settings.speedSchedule`. The engine implements them (see Engine above); the mock client supports them too.
- `download.add` with `queue: "main"` means the main queue.

## 0.1.0: Phase 1, the engine

Tagged `v0.1.0` as the engine milestone; not published as a release. The first public release comes with the desktop app (Phase 2). Contents: the download engine, its daemon and the command line, all measured against nine other downloaders in a public, reproducible benchmark (gate: [MASTER-PLAN §8](MASTER-PLAN.md#phase-1--engine-months-13)).

Gate result ([gate run 4](docs/bench/data/2026-11-13-pop-os-phase1-gate4/report.md)): all 25 labserver rows pass, with 175 of 175 runs byte-exact. The 1,000-kill crash test leaves 0 corrupt and 0 duplicate files. On three real CDNs no competitor is significantly faster, and Whoosh uses the least CPU. Two 1 MiB rows pass under the small-file allowance added to rule 3 on 2026-11-13: wget is 4.7 and 8.1 ms faster there, because Whoosh forces the file to disk before calling it done.

### Engine (`whoosh-engine`, `whoosh-net`, `whoosh-store`)
- HTTP/1.1, HTTP/2 and HTTP/3 over TLS, with Happy Eyeballs and per-host profiles.
- Adaptive connections: the first connection is measured alone, and more are added only when they beat it by at least 25 %.
- Work-stealing segments and hedged requests, for flaky, stalling and rate-limited servers.
- Crash-proof resume:
  - preallocation and a write-ahead journal;
  - tail verification;
  - detection of a file that changed on the server;
  - no duplicate files after a crash, even one around the final rename.
- Power-safe by default: a download is reported done only once the file and its name are on disk. The end-of-download sync chain is kept short (early finish intent, no redundant syncs).
- Under a limit shared by all connections (a global throttle), it adds no connections that would cut the first one's throughput.
- Inline writes on the caller's thread while the data is still in the CPU cache; flushes on a thread of their own.
- Cookies, referers, custom headers, redirect chains, expiring signed URLs, servers without ranges or lengths, and Unicode (RFC 5987) file names with path-traversal protection.
- Queues, categories, a global speed limit, checksums and mirrors.

### Daemon, CLI and integrations
- `whoosh-daemon`: a resident service with a token-protected local JSON-RPC/WebSocket API ([protocol](docs/api/PROTOCOL.md)).
- `whoosh`: `get`, `add`, `list`, `info`, `pause`, `resume`, `rm`, `watch`, `settings`, `preconnect` and `daemon`.
- `whoosh-nmhost`: a native-messaging host for the browser extension.

### Tooling
- `labserver`: a fault-injecting HTTP/1.1, HTTP/2 and HTTP/3 test server with more than 20 scenarios.
- `whoosh-bench`: a benchmark harness (Mann-Whitney U, timing to durability, CPU per GiB, idle-machine guard), the Phase 1 gate verdict in every report, and a 1,000-SIGKILL crash test.

### Repository
- The project is named **Whoosh Download Manager (WDM)**. The command is `whoosh`, and the crates and packages are `whoosh-*` and `@whoosh/*`. Until 2026-11-13 it had the codename `vayu`, and benchmark run sets recorded before then use that name.
- Two branches: `dev` for all work, and `pub` for releases, which takes release PRs from `dev` only. Enforced by workflows and rulesets.

