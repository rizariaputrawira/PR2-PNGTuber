# Changelog

Notable changes to PuruPuru PNGTuber are documented here.

## Unreleased

### Fixed

- Applying drawing edits after switching to another character no longer copies that character's motion settings to the drawn character or loses the other character's unsaved changes. The editor saves the current character's changes and switches back to the drawn character before applying the edit. If the switch fails, it does not apply the edit.
- Automatically adding bundled Character 2 no longer overwrites a user's character, such as a copy or an imported character. Like Character 3, it is added only as a new character.
- The standalone drawing avatar could save a project JSON successfully and then fail to reopen it with 17 or more PNGs in a layer, more than 16 MB in total, or a PNG close to 3 MB. Saving now validates the project using the same rules as loading, reports errors, and leaves the project unsaved if it would not load. Loading now accepts up to 64 PNGs per layer and 64 MB in total, including PNGs close to 3 MB, so previously saved files can reopen. Importing PNGs still allows only 16 per layer and reports an error rather than importing more.
- Trimming transparent margins and re-encoding a PNG item could push it past 3 MB; a palette-based PNG could grow to several times its original size. The oversized image was saved, but the exported `.purupuru` failed to load with a 3 MB limit error. The app now keeps the original PNG if the re-encoded image exceeds 3 MB. Packages accept items up to 12 MB so previously exported files can load.
- Sending the current character to OBS could report success in the editor even though OBS kept showing the old avatar when an incoming avatar image was about 3.75 MB or more as a PNG. The OBS view now uses the avatar limit of 12 MB per image as a data URL and the package limit of 12 MB per PNG item. The editor uses the same rules before sending and reports why it cannot send an oversized snapshot.
- Controls for automatic pupil, highlight, face depth, and neck placement; the default hair bundle template; resetting a warp key, resetting all warp settings, and loading a warp; restoring the saved baseline; and changing view size or position in the new character wizard now mark character changes as unsaved and trigger autosave. Previously the app saved those changes only when switching characters or closing the tab, and could lose them if the save did not finish before the tab closed. Mouse follow and idle motion remain shared toggles and do not mark a character as unsaved.
- Exported `.purupuru` packages now contain the same reduced-size thumbnail used in the character list (512 px on the longest side). Previously the full-size thumbnail was discarded on import and the list showed a placeholder (☆).
- Automatic pupil placement no longer uses fixed positions for 1024 × 1536 images, which could place the markers on the chin or chest of characters of other sizes, including bundled Character 2 and Character 3. It now estimates pupil centers from the difference between eyes-open and eyes-closed images. On all three bundled characters, the estimates differ from the saved positions by less than 10% of the distance between the eyes. If it cannot estimate the centers, it uses positions scaled to the character's size.
- The `[` and `]` drawing shortcuts now keep brush size in the same 2–160 px range as the slider in both apps. Previously the shortcuts could display sizes as small as 1 px or as large as 400 px while the slider stopped at its limits.
- The Windows local server launcher now tries `python` when `py` is present but cannot run Python 3.10 or later.
- OBS character updates and preset changes are no longer lost when the editor sends 20–30 face direction updates per second. The server keeps the latest event of each type. It no longer sends empty input or resends stale input after a restart, which could briefly freeze the OBS avatar facing forward for about 1.2 seconds. When the OBS view reconnects, the server resends missed events without reloading the same character. The OBS view also applies character snapshots and presets in the order they arrive, so an older preset bundled with a character cannot override a preset selected afterward.
- Switching or duplicating characters now stops if the current character cannot be saved to browser storage, for example when storage is full. The app keeps the changes and their unsaved status, explains the failure, and recommends backing up to `.purupuru`. Previously a switch lost changes that existed only on screen, and duplication reported success after copying an older saved record. Adding or drawing a character no longer reports success without mentioning a failed switch to that character, and retrying does not create a second copy of a drawn character.
- **Replace this character** now records the replacement as an imported character in the same write as its images. Before, the app kept its original source. On the next launch it could restore bundled Character 2 or Character 3, or mix bundled images with imported settings if the image sizes differed. Redrawing a replaced character could also reopen its previous drawing. Replacing a bundled Character 2 or Character 3 now prevents it from being automatically added again, just like deleting it.
- While **Replace this character** is loading a file, the app blocks switching, adding, duplicating, deleting, exporting, and sending the current character to OBS. Previously a switch during import could cause the wrong character to be replaced. The app also refuses replacement while initializing the character library at startup, rather than silently overwriting the replacement when it restores the saved character.
- Exporting a `.purupuru`, sending the current character to OBS, and autosaving now capture the images, settings, items, and thumbnail together before converting the images. Previously, switching or replacing a character mid-conversion could mix images and settings from different characters, and mismatched image sizes made the result unreadable, including in OBS. Exporting and sending to OBS are blocked during a switch, import, or library initialization.
- When OBS integration is on, a hidden editor now keeps processing and sending face direction and voice input without rendering. Previously, switching tabs, minimizing, or fully covering the editor with other windows on Windows stopped input and caused the OBS view to fall back to idle motion and stop lip sync after about 1.2 seconds. Input processing now uses a Worker timer rather than a page timer that the browser can throttle. Face detection continues too, but the avatar holds its last pose if the browser pauses the hidden editor's camera feed.

### Other

- Made the security, support, and contributing guides and the issue and pull request templates bilingual (Japanese and English), removed wording left over from before the public release, and added the author's contact on X. The current documentation and templates use English only.
- Updated GitHub Actions: checkout v7.0.1, setup-python v7.1.0, and setup-node v7.1.0.
- Disabled blank issues so contributors choose a template.
- Restricted push-triggered CI to `main` so CI runs once instead of twice for each pull request.
- Added Host header validation for static files to protect against DNS rebinding. The OBS server-sent event stream now sends `Cache-Control` once rather than twice.
- Static tests now inspect only tracked files and untracked files that Git does not ignore, so local `.venv` and `node_modules` contents no longer cause failures. Vendor checksum verification now rejects empty checksum lists, malformed hashes, and unlisted files.
- Updated references to the old Adjustment tab in the usage guide and the old Streaming & save section in the baseline status message to **Get started**. Added missing `items/hairpin.png` and `default-settings.json` entries to the bundled characters' file lists.

## [0.1.0] - 2026-07-04

First public release.

- Enriched hair spring physics for a snappier, more elastic look (reference-video based): stiffer tip springs with lower damping ratio (★5), vertical squash-and-stretch that fans hair outward on downward head motion (★9), and an S-curve bend term that propagates head motion from root to tip as a whip-like wave (★10).
- Added **Draw a new character**: paint face, eye, mouth, and hair layers in the browser and combine them automatically into six expression PNGs for a new character. Drawing supports brush stabilization, pen pressure, zoom and pan, expression previews, and keyboard shortcuts.
- Added **Edit drawing avatar** to the character menu for characters drawn in the app.
- Added character deletion from the character switcher. Deleted demo characters are not automatically added again.
- Added a one-time refresh to resync the bundled Character 2 and Character 3 profiles stored in the browser with the repository's default settings.
- Added the standalone drawing avatar export under `standalone_drawing_avatar_export/`.
- Vendored MediaPipe Tasks Vision assets locally for camera-based face tracking.
- Changed face tracking to CPU delegate by default, limited detection to 15fps, and kept GPU as explicit opt-in via `?faceDelegate=gpu`.
- Hardened autosave, IndexedDB profile writes, OBS helper communication, SSE reconnect handling, and local-server request body handling.
- Added CI, Dependabot, security headers/guards, and regression coverage for package/import/server safety checks.
- Prepared repository structure for a future public release.
- Renamed the bundled sample character directory to `assets/demo-avatar/`.
- Added public-facing documentation, support, security, contribution, and GitHub template files.
- Switched software code and documentation text to Apache License 2.0.
- Kept bundled visual assets under a separate asset license.

[0.1.0]: https://github.com/rotejin/PuruPuruPNGTuber/releases/tag/v0.1.0
