# Changelog

## 1.1.0 — 2026-10-11

- Add an optional Filecrypt.cc Click’n’Load bridge to the selected MyJDownloader device.
- Prepare the native add-links dialog without submitting automatically or overwriting existing links.
- Trigger native text validation and wait for Continue to become enabled before acknowledging the handoff.
- Add design, theme and CNL target controls to Settings → UnUglifier, with a matching menu icon, size and spacing.
- Keep Tampermonkey settings as a fallback and provide German/English settings and CNL messages.
- Change the first LinkGrabber refresh delay from two to three seconds.

## 1.0.5 — 2026-10-08

- Keep LinkGrabber refresh on the selected device and collector view.
- Support container selection and drag-and-drop in the native add-links dialog.
- Stop checking and remove the countdown as soon as package names or link counts change.
- Retry only while the list is unchanged; cancel on navigation or timeout.
- Remove development diagnostics and old code annotations; shorten the documentation.

## 1.0.4 — 2026-10-07

- Replace the empty “No Packages” panel temporarily with a prominent amber countdown and large, high-contrast text.
- When packages exist, place the status above the list without covering rows; restore the native empty state after dismissal.

## 1.0.3 — 2026-10-07

- Added a light/dark-aware countdown and status notice for the automatic LinkGrabber refresh.
- Show when refresh waits for dialogs or editing, is interrupted, or has been requested; do not imply link analysis is complete.

## 1.0.2 — 2026-10-04

- Refresh LinkGrabber once after submitting text links, using native view navigation instead of reloading the page.
- Avoid interrupting open dialogs, editing, background tabs and user navigation; expire pending refreshes after 15 seconds.
- This is a display workaround only; no links are resubmitted and no downloads are started.

## 1.0.1 — 2026-10-03

- Added German name and description metadata for German-language userscript searches.
- English remains the default; the script name and interface behavior are unchanged.

## 1.0 — 2026-10-03

First public release of **MyJDownloader UnUglifier**.

- Light/dark styling, initial loading screen and responsive table layouts.
- Persistent manual column widths and a taller, readable column header.
- ETA and extraction display improvements.
- Aligned account-management headers and rows.
- Contained general-settings and system-information layouts.
- Moved account actions closer to their headings, including HTTP/FTP authentication.
- English project metadata, installation documentation and an MIT license with attribution to Holger Teichmann.
