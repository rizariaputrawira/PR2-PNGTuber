# PuruPuru PNGTuber

<p align="center"><strong>Expression PNGs + front hair + back hair = a richer moving PNGTuber avatar.</strong></p>

<p align="center">
  <a href="https://github.com/rotejin/PuruPuruPNGTuber/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/rotejin/PuruPuruPNGTuber/actions/workflows/ci.yml/badge.svg"></a>
  <img alt="License: Apache-2.0" src="https://img.shields.io/badge/License-Apache--2.0-blue">
  <img alt="Runs locally" src="https://img.shields.io/badge/Runs-locally-brightgreen">
  <img alt="PNG only" src="https://img.shields.io/badge/Avatar-PNG%20only-orange">
  <a href="https://github.com/sponsors/rotejin"><img alt="Sponsor rotejin" src="https://img.shields.io/badge/Sponsor-rotejin-ea4aaa?logo=githubsponsors&logoColor=white"></a>
  <a href="https://x.com/rotejin"><img alt="X: @rotejin" src="https://img.shields.io/badge/X-%40rotejin-000000?logo=x&logoColor=white"></a>
</p>

<p align="center">
  <img src="./docs/images/purupuru.gif" alt="PuruPuru PNGTuber demo" width="720">
</p>

## Overview

PuruPuru PNGTuber is a local browser app for creating expressive PNGTuber avatars. Add just two layers, front hair and back hair, to ordinary PNGTuber expression images for hair sway, face direction, lip sync, and blinking. The intended workflow is to ask Codex / Claude Code or another AI coding agent to set up the character, then fine-tune the avatar visually in the browser.

## Workflow

1. Prepare aligned, transparent PNGs: the usual PNGTuber expression images, front hair (`front-hair.png`), back hair (`back-hair.png`), and optional items such as a body, hair accessories, or ribbons.
2. Ask Codex / Claude Code or another coding agent to name the files, put them under `assets/`, and set up the character, initial positions, hair bundle lines, and items.
3. Run the app locally and check that the avatar works.
4. Fine-tune expressions, face direction, hair sway, and item positions in the browser.
5. Export a portable `.purupuru` avatar package with images included for backup or transfer.

## Required images

Required PNGs:

```text
back-hair.png                 Back hair
front-hair.png                Front hair
eyes-open-mouth-closed.png    Eyes open, mouth closed
eyes-open-mouth-half.png      Eyes open, mouth half open
eyes-open-mouth-open.png      Eyes open, mouth open
eyes-closed-mouth-closed.png  Eyes closed, mouth closed
eyes-closed-mouth-half.png    Eyes closed, mouth half open
eyes-closed-mouth-open.png    Eyes closed, mouth open
```

Optional PNGs:

```text
body.png      Body
hairpin.png   Hair accessory
ribbon.png    Ribbon
Other item PNGs
```

Image preparation:

- Use transparent PNGs for all images.
- Use the same canvas size and alignment for every PNG in a character.
- Misalignment between the face, eyes, mouth, front hair, back hair, body, and accessories becomes visible during blinking, lip sync, head turns, and hair sway.
- Export front hair and back hair using the same canvas as the face images.

See [Usage](./docs/usage.md) for details.

## Ask Codex or Claude Code

Use a prompt like this when adding a character:

```text
Use the PNG assets in this folder to add a new character to PuruPuru PNGTuber.

Requirements:
- Copy the assets under assets/ with ASCII names.
- Rename the expression, front hair, and back hair PNGs to the corresponding filenames.
- Save any additional items under items/.
- Create default-settings.json and set the initial face center, eyes, nose, mouth, chin, neck pivot, and hair bundle lines.
- If there is a body or there are accessories, register them as initial items.
- If this character needs a hair or face correction, apply it only to this character so existing characters are not affected.
- Finish by running node --check app.js and the relevant tests.
```

See [Usage](./docs/usage.md) for the full setup procedure.

## Features

- Moving PNGTuber avatars made entirely from PNGs
- Separate expression, front hair, and back hair images
- Lip sync driven by microphone volume or a demo
- Automatic blinking
- Mouse follow and camera face tracking (CPU by default, up to 15 fps for stability)
- A built-in drawing avatar editor for creating characters without existing PNG assets
- Hair sway for front hair and back hair
- Face direction, highlights, tear lenses, and shadow controls
- PNG items with layer order, follow, and lock controls
- Transparent display for OBS
- Self-contained `.purupuru` avatar package import and export (images and settings)
- Advanced warp editor for face and hair adjustments

## `.purupuru` avatar package

A `.purupuru` file bundles the character's images and settings in a portable avatar package.

- It includes expression PNGs, front hair, back hair, PNG items, OBS settings, and adjustments such as the face center, eyes, mouth, neck pivot, and hair bundle lines.
- It does not depend on the original PNG asset folder, so you can load it after moving the assets or copying the file to another computer.
- After adjusting a character, use **Save .purupuru with images** for backup or transfer.
- Manually editing the contents is not supported. Use the app to save and load `.purupuru` files.

## Quick start

### Requirements

- Python 3.10 or later
- Google Chrome or Chromium recommended
- Camera permission for face tracking
- Microphone permission for microphone lip sync
- MediaPipe face tracking assets are vendored under `vendor/mediapipe/`

Face tracking uses the CPU delegate by default and limits detection to 15fps to reduce long-running GPU memory risk. If you intentionally want to test the GPU delegate, append `?faceDelegate=gpu` or `?face-delegate=gpu` to the local URL.

### Windows

```powershell
.\run_local_server.bat
```

or:

```powershell
python scripts\run_local_server.py
```

### macOS / Linux

```bash
chmod +x ./run_local_server.sh
./run_local_server.sh
```

or:

```bash
python3 scripts/run_local_server.py
```

The app opens at a local URL such as:

```text
http://127.0.0.1:8223/
```

Use the local server instead of opening `index.html` directly with `file://`. Browser permissions, CSP, and OBS helper APIs behave more consistently through the local server.

## Demo assets

Bundled demo avatars are stored in:

```text
assets/demo-avatar/
assets/demo-avatar02/
assets/demo-avatar03/
```

The bundled demo images are provided so the app can be tested immediately after cloning. Avatar PNGs can use different canvas sizes per character, as long as every required PNG in the same character uses the same size and alignment.

Bundled demo images, favicon, screenshots, thumbnails, and other visual assets are licensed separately from the software code. See [ASSET_LICENSE.md](./ASSET_LICENSE.md).

## Usage

The [Usage guide](./docs/usage.md) covers image preparation, example prompts for Codex / Claude Code, OBS setup, and troubleshooting.

## Development checks

```bash
node --check app.js
node --check standalone_drawing_avatar_export/standalone-drawing-avatar.js
node tests/js_runtime_checks.mjs
python -m py_compile scripts/run_local_server.py
python -m py_compile scripts/verify_vendor_checksums.py
python -m py_compile scripts/fetch_fonts.py
python scripts/verify_vendor_checksums.py
python -m unittest tests.test_project_static
```

## Privacy

PuruPuru PNGTuber runs locally in your browser. Camera and microphone data are processed locally for the app's features. Face tracking loads vendored MediaPipe assets from `vendor/mediapipe/` at runtime when you enable camera tracking. Face tracking defaults to the CPU delegate; GPU is opt-in via `?faceDelegate=gpu`.

Camera-based face tracking is powered by Google MediaPipe Tasks Vision, licensed under Apache License 2.0. See [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md).

## Contributing

Contributions are welcome. Please read [CONTRIBUTING.md](./.github/CONTRIBUTING.md), [SECURITY.md](./.github/SECURITY.md), and [SUPPORT.md](./.github/SUPPORT.md) before opening issues or pull requests.

## License

Software code and documentation text are licensed under the [Apache License 2.0](./LICENSE).

Bundled demo avatar images, favicon, screenshots, thumbnails, and other visual assets are not covered by the software license. They are governed separately by [ASSET_LICENSE.md](./ASSET_LICENSE.md).

Third-party notices are listed in [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md).
