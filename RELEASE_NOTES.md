# MyJDownloader UnUglifier 1.1.0

- Optional Filecrypt Click’n’Load handoff to your selected MyJDownloader device.
- Design, theme and CNL settings inside **Settings → UnUglifier**, directly below General, with an aligned icon and menu layout.
- The first LinkGrabber refresh now waits **three seconds** after adding links or containers.
- The CNL bridge recognizes the native add-links control and waits until Continue is enabled before reporting the dialog ready.

## Enable Click’n’Load

Open your connected device in MyJDownloader. Under **Settings → UnUglifier**, select **Use this device for Click’n’Load**, enable the bridge and save. Reload Filecrypt container pages that were already open.

Click **Click’n Load** on a supported Filecrypt.cc container page, then **Open in LinkGrabber** in MyJDownloader. Check the native add-links dialog and click **Continue** yourself. The long DummyCNL transport URL is expected: JDownloader decodes its encrypted package data. Auto Start is controlled by the native dialog, not changed by the script.

Currently supports compatible `https://filecrypt.cc/Container/*` pages, not every CNL provider. No separate browser extension, local listener or additional account credentials are needed.

[Install from Greasy Fork](https://greasyfork.org/en/scripts/598605-myjdownloader-unuglifier), or update your existing installation in Tampermonkey. Disable duplicate copies and reload MyJDownloader.

An unchanged list still has limited refresh retries; checking stops when package names or link counts change. No full-page reload or duplicate link submission. Visible list changes do not confirm completed link analysis. ETA still depends on the values supplied by MyJDownloader.

Copyright © 2026 Holger Teichmann · MIT License
