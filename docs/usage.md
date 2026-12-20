# Usage

PuruPuru PNGTuber is a local browser app that adds hair sway, face direction, lip sync, and blinking to ordinary PNGTuber expression images by layering front hair and back hair. Prepare aligned, transparent PNGs, ask Codex / Claude Code or another AI coding agent to set up the character, then fine-tune the avatar in the browser.

## 1. Prepare your images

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
other.png     Other item
```

Image preparation:

- Use transparent PNGs for all images.
- Use the same canvas size and alignment for every PNG in a character.
- Misalignment between the face, eyes, mouth, front hair, back hair, body, and accessories becomes visible during blinking, lip sync, head turns, and hair sway.
- Export front hair and back hair using the same canvas as the face images.
- If you plan to publish your avatar, confirm that you have the rights to use the assets.

### Draw a character without existing PNGs

You can draw in the app and turn your layers directly into an avatar.

1. Open **Get started** or the character menu, then select **Draw a new character**.
2. Switch between layers as you draw: **Face base**, **Eyes open**, **Eyes closed**, **Mouth closed**, **Mouth half open**, **Mouth open**, **Front hair**, **Back hair**, and items.
   - Use the brush or eraser, adjust brush size and color, undo or redo, or clear a layer.
   - Use the eye button to hide a layer temporarily. Hidden layers still appear in the finished export.
   - Enable **Dim other layers** to see the other layers at reduced opacity while you draw.
3. Select **Create character**.
   - The app combines the face base, eyes, and mouth into six expression PNGs and adds a new character with front hair and back hair.
   - Drawn items work like imported PNG items. You can adjust their position, size, rotation, opacity, and other settings.
   - The new character setup wizard opens next. Align the face center, eyes, mouth, neck pivot, and hair bundle lines.
4. Use **Save .purupuru with images** to save a portable avatar package with the generated expression PNGs and items included.

The canvas exports as 1024 × 1536 transparent PNGs. A blank expression layer uses the closest available layer; for example, if **Eyes closed** is blank, it uses **Eyes open**.

## 2. Understand the layer order

The layers are drawn roughly in this order, from back to front:

```text
1. Items behind the character
2. Back hair
3. Face and expression
4. Items in front of the face
5. Front hair
6. Items in front of the front hair
7. Foreground items
```

Separating front hair and back hair from standard PNGTuber expression images lets you control face direction and hair sway independently.

## 3. Ask a coding agent for initial setup

Use a prompt like this when adding a character with Codex / Claude Code or another coding agent:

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

Have the coding agent:

- Check the source files and PNG dimensions.
- Copy the assets to `assets/<character-name>/` and rename them using ASCII filenames.
- Create `default-settings.json`.
- Set the initial positions for the face center, eyes, nose, mouth, chin, and neck pivot.
- Set the initial hair bundle lines.
- Set the initial positions for items such as the body, ribbons, and hair accessories.
- Add character-specific compatibility corrections only if necessary.
- Run static checks and the relevant tests.

Do not commit working folders with Japanese names or original asset folders to the public repository.

## 4. Run the app locally

### Windows

```powershell
.\run_local_server.bat
```

Or:

```powershell
python scripts\run_local_server.py
```

### macOS / Linux

```bash
chmod +x ./run_local_server.sh
./run_local_server.sh
```

Or:

```bash
python3 scripts/run_local_server.py
```

After starting the server, open the local URL it prints:

```text
http://127.0.0.1:8223/
```

Use the local server rather than opening `index.html` directly with `file://`. Browser permissions, CSP, and OBS integration work more reliably through the server.

## 5. Check the basics

1. Confirm that a demo avatar or the character you added appears.
2. Select **Face forward** to reset the avatar's direction.
3. Turn on **Lip sync demo** and check that the mouth moves.
4. Select **Start mic** and check that lip sync responds to your microphone.
5. Select **Start face tracking** and check that the avatar follows your head movement.
   - For stability during long sessions, face tracking uses the CPU delegate by default and runs at up to 15 fps.
   - Append `?faceDelegate=gpu` or `?face-delegate=gpu` to the URL only if you explicitly want to test the GPU delegate.
6. Switch between background presets. The default is `Cream (#FFF8EE)`.
7. Use **Save .purupuru with images** and check that you can load the exported file.

## 6. Fine-tune the avatar

The initial setup is a starting point. Check the following in the browser:

- Facial features and hair roots stay aligned when the avatar looks left, right, up, or down.
- The front hair does not lift away from the head like a wig.
- Only the hair tips lag behind naturally as they sway.
- The jaw and mouth stay aligned during lip sync.
- The body and accessories have natural positions, sizes, and layer order.
- The OBS view does not clip the avatar or show transparency problems.

## 7. Make character-specific hair and face corrections

The shape of the front hair, the area covered by the back hair, and the way the body item is handled can vary considerably by character. For example, when front hair covers much of the upper face, its roots need to follow the face or head closely so it does not look like a wig.

Adding that correction to shared code can break the front hair warp for existing characters. Use these approaches in order of preference:

1. Use `default-settings.json` or a character-specific condition so the correction affects only that character.
2. Add an explicit compatibility flag that is enabled only for the affected character.
3. Avoid changing the shared hair or face warp unconditionally for a single character.

## 8. Use OBS

Add the OBS URL from the local server to OBS as a Browser Source:

1. Adjust the character in the main editor.
2. Copy the OBS URL.
3. Paste it into your OBS Browser Source.
4. Use the transparent OBS URL if you want a transparent background.

If the OBS view has problems, return to the editor and select **Send current character to OBS** again.

When OBS integration is on, the editor continues processing and sending face direction and voice input for lip sync even while it is hidden (for example, when another tab is selected, the window is minimized, or another window covers it completely). The browser stops drawing the hidden editor but continues processing input.

- If face direction stops changing while the editor is hidden, the browser may have paused its camera feed. Lip sync continues. Keep the editor visible, for example behind OBS without covering it completely.
- The editor does not send input to OBS while you adjust pupils, highlights, face depth, the neck, or hair bundles, while the new character setup wizard is open, or while you preview the motion range. The OBS view uses idle motion during those adjustments.
- **Send current character to OBS** is unavailable while switching characters, loading a `.purupuru` file, or initializing the character library at startup. Try again once the operation finishes.

## 9. Save and load `.purupuru` files

A `.purupuru` file is a **portable avatar package with images included** for this app.

It does not depend on the original PNG asset folder. If you move the folder after saving or switch to another computer, you can still load the character from the `.purupuru` file.

The package includes:

- Expression PNGs, front hair, and back hair
- Adjustments, background color, and hair color
- Face center, eyes, mouth, neck pivot, and hair bundle lines
- Warp edits, face direction, motion range, and face depth
- PNG items and their position, size, rotation, and opacity
- OBS settings and presets

Recommended use:

- After adjusting a character, save a `.purupuru` file as a backup.
- When moving to another computer, transfer the `.purupuru` file rather than the asset folder.
- Do not edit the contents manually. Use the app to save and load `.purupuru` files.

To replace the current character, select **Replace this character** and load a `.purupuru` file. The file's images and settings replace the current character's and are saved to the browser immediately.

- The app treats the replacement as an imported character. It does not resync the replacement to bundled defaults on startup or offer **Edit drawing avatar** for it. Replacing bundled Character 2 or Character 3 also prevents the app from adding that bundled character again at the next startup, just as deleting it would.
- While a file loads, you cannot switch, add, duplicate, or delete characters, export a `.purupuru` file, or send the current character to OBS. You cannot replace a character while the character library is initializing at startup.

## 10. Troubleshoot common problems

### “Save failed” appears and you cannot switch characters

- If the browser cannot save changes to the current character, the app blocks switching and duplication. Otherwise, changes that exist only on screen, such as adjustments or replaced images, could be lost. The current contents stay on screen.
- First, select **Save .purupuru with images** to back up the current character.
- If the browser is out of storage space, free space by deleting characters you no longer need. The app tries to save again at the next autosave or character switch.

### Images do not appear

- Check that the PNGs are not corrupted.
- Make sure all required files are present.
- Make sure the PNGs for that character have the same dimensions.
- Check the browser console for loading errors.

### Images shift during blinking or lip sync

- The face may not line up across the expression PNGs.
- Export all expressions using the same canvas and coordinates.

### The front hair looks like a wig

- The roots may not be following the face or head correctly.
- Check the root positions of the hair bundle lines.
- If a character needs a correction, apply it only to that character.

### Bundled Character 2 or Character 3 moves incorrectly or uses old settings

- The app stores bundled characters in IndexedDB, so profiles for Character 2 or Character 3 from older versions may still be present.
- At startup, the app normally resyncs them to the bundled `default-settings.json`. Characters replaced with a `.purupuru` file do not resync.
- If the problem persists, save any characters you need as `.purupuru` files before clearing the browser's site data.
- In Chrome or Edge, open `http://127.0.0.1:8223/`. Use the site information icon to the left of the address bar, then **Site settings** → **Delete data**, or use **DevTools** → **Application** → **Storage** → **Clear site data**.

### The microphone or camera does not work

- Open the local server URL instead of `file://`.
- Allow microphone or camera access in the browser.
- Face tracking uses the bundled MediaPipe files under `vendor/mediapipe/`. Check that they have not been removed.
- Face tracking uses the CPU delegate by default. Add `?faceDelegate=gpu` to try the GPU delegate, but return to the normal URL if it becomes unstable during long sessions.

### A `.purupuru` file fails to load

- Use a `.purupuru` file exported from this app.
- Do not edit the ZIP contents manually.
- Check whether the embedded PNGs are too large or corrupted.

## 11. Run development checks

Run at least these checks before publishing or after changing the code:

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
