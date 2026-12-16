# BRICKBENCH

*A little space to build big things.*

BRICKBENCH is an offline 3D brick-building studio in a single HTML file. You can pick parts, snap them together, take models apart, rebuild them, and follow building tutorials from another browser tab. It uses the LDraw parts format, so it works with the community LDraw library and with existing LDraw models.

Version 2.0.0

---

## Quick start

1. Download `index.html`.
2. Open it directly in a desktop browser (double-click it, or drag it into a browser window). No server, install or internet connection is needed.
3. On the welcome screen, choose one of:
   - **Start building**: an empty bench with 36 built-in starter parts
   - **Import LDraw library**: unlock thousands of parts (see below)
   - **Load an example model**: a small cottage you can take apart

**Requirements:** a desktop browser with WebGL 2 and hardware acceleration turned on.

> **Tested on:** Google Chrome only (headless, software rendering). Edge should behave the same because it uses the same engine. Firefox and Safari have not been tested.

---

## Getting more parts (optional)

The app works without anything extra, using its starter bricks, plates, tiles, round parts and a slope. For the full catalogue:

### 1. LDraw parts library
1. In your browser, go to **ldraw.org** and download the complete library (`complete.zip`).
2. In BRICKBENCH: **Import → LDraw library zip**, and pick `complete.zip`.
   *Or unzip it and use* **Import → LDraw library folder** *and pick the `ldraw` folder, the one that contains `parts/` and `p/`.*

The library is indexed once, which can take a while for the full library (there is a progress bar and a Cancel button). After that, parts are parsed only when you use them. Your library files are never changed.

The `LDConfig.ldr` inside the library is loaded automatically, so colours use the official LDraw values.

### 2. LDCad Shadow Library (for snapping non-starter parts)
LDraw files describe shapes, not how parts connect. The LDCad Shadow Library adds connection data (studs, pins, axles, clips, hinges) for many parts.

1. Download it from GitHub: `RolandMelkert/LDCadShadowLibrary`.
2. In BRICKBENCH: **Import → LDCad Shadow Library folder**, and pick the downloaded folder.

> BRICKBENCH itself never downloads anything. A Content-Security-Policy in the file blocks every external network request.

---

## Controls

| Action | How |
|---|---|
| Place a part | Click a part card, then click the canvas. It stays selected so you can keep placing. |
| Drag-and-drop one part | Drag a part card onto the canvas |
| Move a piece | Drag it. Everything rigidly connected to it moves too. |
| Pull a piece off | **Alt + drag** (detaches it and lifts whatever sits on top of it) |
| Rotate / tilt 90° | **R / Shift+R**, **T / Shift+T** (while placing, or on an unconnected selection) |
| Rotate about a hinge | **[** and **]** (only for hinge/rotation joints from the shadow library) |
| Detach selection | **D** |
| Duplicate | **Ctrl+D** (the copy follows the pointer) |
| Delete | **Delete** |
| Select connected assembly / all | **A** / **Ctrl+A**, or double-click a piece |
| Box select | **Shift + drag** on empty space |
| Hide / show all | **H** / **Shift+H** |
| Lock / unlock | **L** |
| Group / ungroup | **Ctrl+G** / **Ctrl+Shift+G** |
| Nudge | Arrow keys (one stud), **PgUp / PgDn** (one plate) |
| Frame selection | **F** |
| Views | **1** front, **3** side, **7** top, **5** perspective/orthographic, **0** reset |
| Undo / redo | **Ctrl+Z** / **Ctrl+Shift+Z** |
| Save now | **Ctrl+S** |
| Stop placing / cancel | **Esc** or right-click |
| Camera | Drag empty space to orbit, right- or middle-drag to pan, scroll to zoom toward the cursor |
| Touch | One finger orbits or moves a piece, two fingers pan and pinch-zoom |

Click a colour swatch to choose the colour for new parts, or to recolour the selected pieces.

---

## How connections work

Every connection is labelled with where its data came from:

| Label | Meaning |
|---|---|
| **Verified** | Built-in starter parts. Their stud and receptor definitions are checked by self-tests every time the app starts. |
| **Shadow library** | Data from the LDCad Shadow Library: curated, but BRICKBENCH matches it in a simplified way. |
| **Unverified / no connector data** | The part has no connection data. It can still be placed on the grid or rested on a surface, but no connection is invented. |

Rules the app follows:

- **Moving and detaching:** moving a piece moves its whole connected assembly. To move one piece on its own, detach it first (**D**) or pull it off (**Alt + drag**). Undo restores everything, including connections.
- **Ground:** the ground acts like a table, so parts can't be placed below it unless the camera is below the ground.
- **Collisions:** checked with real triangle-intersection tests, ignoring the intended contact around connected studs. If a part has no connector data, an overlap is reported as "suspected" rather than "confirmed".

---

## Projects and files

- **Autosave:** projects are saved in your browser storage. The project name in the top bar opens rename, new, duplicate and the project list.
- **Browser storage is not permanent.** Browsers can clear it. Use **Export → Project (.bbproj.json)** for a real backup, and **Export → Full backup** to save every project at once.

| File | Use |
|---|---|
| `.bbproj.json` | Complete BRICKBENCH project: parts, positions, colours, connection graph, joints, groups, checkpoints, tutorial notes, reference image, and source versions. **This is the authoritative backup.** |
| `.ldr` / `.mpd` | Standard LDraw models for other LDraw software. They hold parts, positions, colours, submodels and steps, but **not** connections, checkpoints or notes. When you re-import one, connections are rebuilt where connector data allows and marked "inferred". |
| Parts list `.csv` / `.json` | Inventory export |

Imported `.ldr`/`.mpd` models open as a new project. Missing parts are shown as striped placeholders and kept, so nothing is lost. Any limitations the file itself reports (for example, Official Model Repository notes about missing stickers) are listed after import.

---

## Tutorial companion

Open it with the **Tutorial** button, then watch the video in another tab and build here step by step. It gives you:

- a step counter, with a title, timestamp and notes for each step
- a count of parts added in each step
- **Open at time**, which opens your tutorial link at a step's timestamp
- build checkpoints you can restore (restoring can be undone)
- a floating reference image you can drag and fade
- project notes

BRICKBENCH does not read or analyse videos.

---

## Other imports

- **LDConfig.ldr colours**: load an LDraw colour file on its own.
- **Connector overrides (.json)**: add your own connection data for specific parts:
  ```json
  { "format": "brickbench-connector-overrides", "version": 1, "source": "my data",
    "parts": { "3001.dat": { "connectors": [ ... ] } } }
  ```
- **Production colour inventory (.csv)**: columns `ldraw_part,ldraw_colour`. Without this file, physical colour availability is shown as "unknown": a colour you can pick digitally is not proof the real part was made in it.

---

## Self-tests

**Help → Run self-tests** runs the specification's acceptance tests inside your browser: coordinates, parser, BFC, colours, conditional lines, MPD, connectors, library import, search, projects, LDraw round-trip, missing parts, idle rendering and storage failure.

- **Last run:** 48 passed, 0 failed, 2 manual (the two need you to switch Wi-Fi off yourself).
- **Real data:** 17 official LDraw set models (up to 1,249 pieces) and the real LDCad Shadow Library. The starter connector definitions matched the official meshes for every starter part found in those models.

---

## Known simplifications

- Starter part meshes are generated approximations (no tile grooves or stud logos). Importing the LDraw library replaces them with official meshes, and the starter connectors are re-checked against those meshes.
- Shadow-library matching is simpler than LDCad's:
  - sections are compared pairwise
  - the male's base meets the female opening, though partly-inserted pins are recognised in existing models
  - clips centre on bars
  - hinge fingers need equal radius and total width
- Some parts are missing from the shadow library, or have incomplete data, so they won't snap.
- Collision detection can't find a part sealed completely inside another part's hollow interior. Very complex pairs are reported as "suspected".
- Stud connections are rigid. Only hinge/rotation joints can be turned. There is no physics or Technic simulation.
- `!TEXMAP` textures are not rendered (untextured and fallback geometry is shown, and the part is flagged). Glitter and speckle materials look like plain plastic.
- Embedded `!DATA` images in MPD files are ignored. MPD export writes each submodel occurrence as its own sub-file.
- Without an imported `LDConfig.ldr`, colours come from a small built-in table of approximate values.

---

## Code layout

Everything is in `index.html`, as readable, unminified vanilla JavaScript with no external libraries. Custom WebGL 2 shaders do the rendering and WebAudio synthesises the sounds. The script is split into numbered sections:

| Sections | Contents |
|---|---|
| 1–4 | HTML, CSS, SVG icons, interface |
| 5–7 | LDraw constants and units, vector, matrix and quaternion maths |
| 8–10 | LDraw parser, BFC and colour handling, MPD |
| 11–13 | Library manager (folder + zip import), LDCad shadow parser, connector metadata and matching |
| 14 | Geometry flattening and the built-in starter library |
| 15–17 | WebGL renderer, camera, raycasting |
| 18–22 | Snapping, connection graph, collision, editing tools, undo/redo |
| 23–28 | Audio, tutorial, inventory, storage, LDraw and project export/import |
| 29–30 | UI wiring and start-up (including the starter connector verification) |

The whole app uses LDraw units (1 LDU = 0.4 mm) and the real LDraw coordinate system: right-handed, with −Y pointing up. Stud pitch is 20 LDU, a brick is 24, a plate is 8, and a stud is 12 × 4. The camera uses −Y as its up direction, so no coordinate conversion happens anywhere.

---

## Credits and licences

- **LDraw parts** you import are by LDraw.org contributors (current files are licensed CC BY 4.0).
- **LDCad Shadow Library** is by Roland Melkert and contributors, licensed CC BY-SA 4.0.
- LEGO® is a trademark of the LEGO Group, which does not sponsor, authorise or endorse this application.
