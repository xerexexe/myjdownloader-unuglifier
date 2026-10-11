# MyJDownloader UnUglifier

Optional light/dark design, resizable columns, readable download and extraction status, and Filecrypt Click’n’Load for [MyJDownloader](https://my.jdownloader.org/).

**Version 1.1.0 · Holger Teichmann · MIT License**

[![Greasy Fork installs](https://img.shields.io/greasyfork/dt/598605?label=Greasy%20Fork%20installs)](https://greasyfork.org/en/scripts/598605-myjdownloader-unuglifier/stats)
[![GitHub release downloads](https://img.shields.io/github/downloads/xerexexe/myjdownloader-unuglifier/total?label=GitHub%20release%20downloads)](https://github.com/xerexexe/myjdownloader-unuglifier/releases)

## Install

1. Install Tampermonkey.
2. [Install the script from Greasy Fork](https://greasyfork.org/en/scripts/598605-myjdownloader-unuglifier).
3. Disable older copies or overlapping theme scripts, then reload MyJDownloader and any open Filecrypt container pages.

The script runs on `https://my.jdownloader.org/*` and `https://filecrypt.cc/Container/*`. Tampermonkey provides styling, settings storage, cross-tab notifications, a fallback settings menu and the ability to open a MyJDownloader tab. No separate browser extension or local Click’n’Load listener is required.

Source and updates are maintained on [GitHub](https://github.com/xerexexe/myjdownloader-unuglifier). Greasy Fork checks the `main` branch for updates. Installations from GitHub keep their GitHub update source.

## Features

- Optional design with light, dark and system themes.
- Responsive tables and saved column widths. Drag a divider to resize, use arrow keys for fine adjustments, or double-click to reset.
- Readable headers, progress bars, ETA and extraction status.
- Layout fixes for dialogs, accounts, settings, system information and the loading screen.
- Automatic LinkGrabber refresh after adding links or containers through the native dialog.
- Settings inside MyJDownloader, including the Click’n’Load destination device.
- Optional Filecrypt Click’n’Load handoff to the selected MyJDownloader device.

## Settings

Open your connected device, then go to **Settings → UnUglifier** (directly below General). Choose the theme, switch the design on or off, or enable the Filecrypt Click’n’Load bridge. Save your changes. Switching the design on or off requires a page reload.

The same settings are available from the Tampermonkey menu as a fallback. Click’n’Load is off by default.

## Filecrypt Click’n’Load

1. Open the destination device in MyJDownloader.
2. In **Settings → UnUglifier**, select **Use this device for Click’n’Load**, enable the bridge and save.
3. Reload any Filecrypt container pages that were already open.
4. Click **Click’n Load** on a supported `https://filecrypt.cc/Container/…` page.
5. In the opened MyJDownloader tab, click **Open in LinkGrabber**. The script prepares the native add-links dialog.
6. Check the destination folder and options, then click **Continue** to submit the package.

The long `https://dummycnl.jdownloader.org/#…` URL in the dialog is expected: it carries the encrypted container data for JDownloader's native decoder. It is not a file to download and the script does not open that URL in a browser.

The script never clicks Continue or changes Auto Start for you. Whether downloads start after confirmation depends on the native dialog's options. It will not overwrite an occupied link field. A pending handoff expires after five minutes; finish or cancel it before sending another package.

This currently supports Filecrypt.cc container pages with a compatible CNL form, not every Click’n’Load provider or Filecrypt domain. Captchas and access checks remain on Filecrypt. Filecrypt season/episode selections are retained when that format is supported; an unavailable selection is not replaced with the whole container.

## LinkGrabber refresh

An amber countdown replaces “No Packages”, or appears above an existing list. The first refresh starts about three seconds after adding links. Container selection and drag-and-drop are supported in the native add-links dialog.

Refresh stays on the selected device and LinkGrabber view. If the list is unchanged, it retries up to three times. Once package names or link counts change, checking and the notice stop immediately.

Open dialogs, text entry and background tabs pause the refresh. Leaving LinkGrabber cancels it. The script does not reload the page, resubmit links or start downloads.

Links added by other apps are not detected. Visible list changes do not confirm completed link analysis, and footer totals may remain stale.

## Limitations

ETA and extraction information come from the web interface. The script cannot correct missing or stale backend values; elapsed time is not an ETA. A finished download is not treated as active extraction.

MyJDownloader uses generated GWT selectors. Site updates can break styling, and some narrow-window layouts may still need adjustments.

Existing MyJDownloader labels keep their original language. New settings and CNL messages use German for a German browser language, otherwise English. Download/extraction and refresh labels are currently German. This is not a full translation.

## Privacy and statistics

Theme and column preferences use browser storage. Temporary extraction display state uses session storage. Tampermonkey stores the optional CNL setting, selected device ID and pending encrypted container data so supported tabs can exchange a handoff. Pending container data is removed after preparation or cancellation; expired handoffs are rejected.

The script adds no telemetry, clipboard access, credential collection or direct download-management API calls. It uses MyJDownloader's existing signed-in interface for the import. No additional account login is stored by the script.

The badges count Greasy Fork installs and GitHub release-asset downloads separately. They are not unique-user counts; GitHub Raw downloads are not included. Badges are served by Shields.io.

## Contributing

For bug reports, include the script version, browser, affected page and reproduction steps. Remove private details from screenshots and logs.

## License

Copyright © 2026 Holger Teichmann. [MIT License](LICENSE). Keep the copyright and license notices when distributing the script.

Unofficial community project, not affiliated with JDownloader or AppWork. Their names, logos and original interface assets remain theirs.
