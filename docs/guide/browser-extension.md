# Installing the FDM browser extension

The extension is what makes FDM feel like magic in the browser:

* clicking a download link opens FDM's **Download File** window instead of the browser's
  download bar (hold **Alt** while clicking to let the browser handle it),
* a **Download** button appears in the top-right corner of videos (choose **MP4 + quality** or
  **MP3**), pictures and audio players,
* right-click menu: *Download with FDM*, *Download all links / images / videos*,
* the toolbar popup lists every video and audio stream found on the page, one row per stream
  with its qualities to pick from; it follows the page as you move around a site, and **Clear**
  empties it.

> The FDM **app must be installed first** — the extension talks to it through a small
> helper that the installer registers. FDM → **Settings → Browser integration** shows the
> status of every browser and repairs it with one click.

## Chrome, Edge, Brave, Opera, Vivaldi, Helium

FDM's own extension isn't in the browser stores yet, so you add it by hand:

1. Get the extension folder: download `filicon-chromium.zip` from the
   [latest release](https://github.com/TariqMehmood1004/Filicon-Download-Manager-FDM-Releases/releases/latest) and
   unzip it into a folder that stays.
2. Open the browser's extensions page (`chrome://extensions`, `edge://extensions`, `brave://extensions`, …)
   and turn on **Developer mode**.
3. Click **Load unpacked** and pick that folder.
4. Pin the FDM icon (puzzle icon in the toolbar) and click it: it should say **Connected**.

FDM → Settings → Browser integration shows the same steps, with the folder ready to copy. A copy added by hand
doesn't update by itself: click ↻ next to it after an FDM update.

## Firefox, Zen and Waterfox

Firefox keeps an extension added by hand only until it restarts, unless it is a Developer
Edition, Nightly or ESR:

* **Try it now (until restart):** open **`about:debugging#/runtime/this-firefox`** →
  **Load Temporary Add-on…** → pick `manifest.json` inside the **`firefox`** folder. FDM →
  Settings → Browser integration shows the folder (it's also in `filicon-firefox.zip` on the
  [releases page](https://github.com/TariqMehmood1004/Filicon-Download-Manager-FDM-Releases/releases)).
* **Permanent (Firefox Developer Edition / Nightly / ESR):** open `about:config`, set
  `xpinstall.signatures.required` to `false`, then open `about:addons` → gear icon →
  **Install Add-on From File…** → pick `filicon-firefox.zip`.

## Already using IDM or another download manager?

Their browser extensions compete for the same downloads. Disable (or remove) the
*IDM Integration Module* or similar extensions in `chrome://extensions`, otherwise they may
grab downloads before FDM sees them.

## Troubleshooting

| Symptom | Fix |
|---|---|
| Popup says **Not connected** / *FDM isn't reachable* | Start FDM (it lives in the tray), then click **Retry** in the popup. Still failing → FDM → Settings → Browser integration → **Repair**, then restart the browser. |
| *Failed to start native messaging host* (Windows) while FDM runs and Browser integration is green | The browser couldn't start FDM's helper. Usually Windows lacks the `ComSpec` variable, which Chrome needs to start any helper: run `setx ComSpec "%SystemRoot%\system32\cmd.exe"` in a terminal, then quit the browser completely and start it again. Chrome started with `--enable-logging --v=1` writes the reason to its log (search for `launch_context_win`). |
| Downloads still go to the browser | Make sure *Capture downloads* is on in the popup; check the file type is in Settings → File types (e.g. images are not captured by default); `blob:` downloads (some web apps) can't be handed over. |
| No **Download video** button | Hover the video; check *Show video button* in the extension options; reload the page after installing. |
| "Extension ID" mismatch in Browser integration | You loaded a changed copy: build it again from this repository; the ID is `gdcnafopncmahdgnjcepgfdekffkjagj`. |
| Linux Flatpak/Snap browsers | Flatpak browsers can't run native helpers (browser limitation). Snap Firefox asks for permission once. Use a deb/rpm browser for full integration. |

## Privacy

The extension sends a download's address, the page it came from, the browser's user agent
and that site's cookies **only to the FDM app on your own computer** (through native
messaging — no network, no servers, no analytics). This is what lets downloads that need
your login continue in FDM.
