# 01 · Host and ROM architecture

A Pocket ROM is a small, self-contained tool. Rosewood OS is the desk it sits on. This chapter describes the relationship between the two: what the host owns, where a ROM's files live, how ROMs are named and shelved, and how a ROM is packaged, released, and updated.

## The desk host

Rosewood OS is an infinite-desk surface. ROMs open on it as windows that you can move, resize, and arrange, and the desk pans and zooms around them. A launcher knows which ROMs are installed and starts them; the Deck Host window runtime can also open a ROM in its own real window.

The host owns the frame. It draws the single top bar of every hosted ROM window: the ROM's Atari-style cartridge icon, the ROM title, and the centered window controls. It also owns the desk-wide pieces of chrome that every ROM shares: the cartridge menu and its per-ROM Dress-up picker, the standardized toast, tooltips, modal dialogs, and Mira Terminal. A ROM owns its interior: its rail, its canvas, and its own actions, all styled through the shared Mira DSC contract described in [03 · Mira DSC and the visual bar](03-mira-dsc-and-visual-bar.md).

When a ROM is seated on the desk, the host marks the ROM's document:

```html
<html data-rosewood-hosted="true">
```

A hosted ROM hides any standalone header of its own (`[data-rw-standalone-header]`), so the person sees one top bar, never two.

Rosewood OS runs locally. Its servers bind to loopback (`127.0.0.1`) and are not exposed to the network. Python 3.9 or newer is enough; the servers use the Python standard library, and the pages are plain HTML, CSS, and JavaScript.

## Portable Model 2 folders

Rosewood OS keeps a person's things in portable folders that sit beside the installed ROMs, so the whole desk can be moved or backed up as a unit. This layout is called **Model 2**.

```
rosewood/
  roms/              installed Pocket ROMs (code)
  help/              the shared Help binder of booklets
  my-files/          the person's own documents, shown as "My Files"
  app-data/
    datBOX/          working data that belongs to one ROM
    roseDOC/
    <rom>/
  skins/             built-in .dsc skins
  skin-packs/        installable .dsc skin packs
```

| Folder | Shown to the person as | What belongs there |
|---|---|---|
| `my-files/` | **My Files** | The person's documents, letters, books, and notes. This is the default place a file ROM opens. Never label it "Rosewood". |
| `app-data/<rom>/` | A place named after the ROM, for example `datBOX` | Data a ROM keeps for itself: indexes, caches, settings, connector lists. Each ROM gets its own subfolder named with its Alice Case name. |
| `help/` | **Help** | Help booklets, one folder per booklet. |

Three rules follow from this layout:

1. **Code and data are separate.** A `.rom` update replaces a ROM's code. It never deletes or overwrites anything under `my-files/` or `app-data/`.
2. **Connectors are places.** A connector is a named folder on the machine. `fileCAB` lists connectors as Places in its left rail, and it automatically offers each per-ROM folder inside `app-data/` as a Place, using the folder's own name. Files the person makes in a ROM follow rule 3.
3. **One shared folder list (locked December 29, 2026).** Every ROM that has files registers its folder in the desk's shared folder list automatically, without the person setting anything up. `fileCAB` is where the person sees and edits that list, and `fileFIND` searches the same folders. No ROM keeps a separate list of its own. For example, `datBOX` cards appear in `fileCAB` and can be found in `fileFIND` as soon as `datBOX` is installed. Each folder is listed once, and a folder the person removes from the list stays removed, with its files left on disk. Private content, such as locked `roseDIARY` entries, must never be readable through `fileCAB`, `sideCAB`, or `fileFIND`.
   - **Where ROM files live (clarified December 29, 2026).** Each ROM installs one folder for its files at `.mypi/<ROM name>/`, using its Alice Case name, for example `.mypi/datBOX/`. The desk registers each of those folders as a connector. System folders inside `.mypi`, such as `libs` and `skins`, are not listed.
   - **The person never needs to know the path.** They see a place named after the ROM in `fileCAB`. Nobody should have to know what `.mypi` is, or go looking for where a ROM put their files.
   - **Moving from the older layout.** Some ROMs still use `app-data/<rom>/` or another folder such as `.mypi/decks/`. A ROM that moves must copy the files, check them, and keep the originals until the copy is confirmed. Until it moves, the desk registers the folder it uses today.

The host creates `my-files/` and `app-data/` on a fresh desk. A ROM can find them through the environment variables `ROSEWOOD_MY_FILES_DIR` and `ROSEWOOD_APP_DATA_DIR` when it runs inside Rosewood OS. A ROM that also runs on its own may fall back to a local `store/` folder, as `fileCAB` does.

## Alice Case naming

Every ROM display name uses **Alice Case**: a lowercase word followed by an uppercase word, written `lowerUPPER`.

| Shelf | Examples |
|---|---|
| Core OS | `fileCAB`, `sideCAB`, `fileFIND` |
| Rose Suite | `roseDOC`, `roseCELL`, `roseIMG` |
| Planning & Vaults | `datBOX`, `planBIN`, `roadMAP` |
| Media & Skins | `romCAT`, `callSPOT` |
| Studios | `clueSTUDIO` |
| Toys & Games | `firstCOLONY`, `casinoTYCOON` |
| Research | `emsVOYNICH`, `emsGENESIS` |

- All ROMs use Alice Case, including studios (`<thing>STUDIO`) and games (`firstCOLONY`).
- Preserve the casing exactly. Do not force a name into ALL CAPS or Title Case in the Start Menu, the Store, window titles, or documentation.
- A ROM's internal id (its `sku`, such as `cc.tfc` for `fileCAB`) is a separate, stable identifier. People see the Alice Case title, not the id.

## The Start Menu shelves

The Start Menu groups ROMs by software category, not by maker. There are seven shelves:

1. **Core OS**
2. **Rose Suite**
3. **Planning & Vaults**
4. **Catalogs, Media & Skins** (shown as **Media & Skins** in the Store)
5. **Studios**
6. **Toys & Games**
7. **Research**

A ROM declares its shelf in the `category` field of its `rom.manifest`. A ROM with no recognized category falls into a quiet **Other** group after the seven shelves.

## One repository per ROM

Each Pocket ROM lives in its own repository: `meandgrok/<rom>` for public ROMs. A repository is the source of truth for that ROM's code, its manifest, its Help booklet, and its releases.

A typical ROM repository looks like this:

```
file-cabinet-tool/
  rom.manifest         title, id, shelf, window size, port, and how to start the ROM
  run-standalone.py    starts the ROM on its own and opens it in the browser
  run.bat              the same, for Windows
  prod/                the ROM's server and page
  help/                the ROM's Help booklet
  store/               local data when the ROM runs on its own (not tracked)
  README.md
```

### `rom.manifest`

The manifest tells the host how to present and start the ROM. `fileCAB`'s manifest:

```json
{
  "title": "fileCAB",
  "sku": "cc.tfc",
  "id": "cc.tfc",
  "profile": "desk",
  "width": 1060,
  "height": 720,
  "debug": false,
  "port": 43179,
  "spawn": ["python", "prod\\tfc_sys\\server.py"],
  "description": "A cabinet of folder connectors. Open a folder, preview a file, pop it onto the desk.",
  "category": "Core OS"
}
```

| Field | Meaning |
|---|---|
| `title` | The Alice Case display name. |
| `sku` / `id` | The stable internal identifier. |
| `profile` | The window profile. `desk` is the default for carts. |
| `width`, `height` | The ROM's preferred window size. Choose it for your ROM; do not copy another ROM's geometry by habit. |
| `port` | The ROM's stable loopback port. |
| `spawn` | The command that starts a ROM with its own server. A static ROM can use `rom_dir` instead. |
| `category` | The Start Menu shelf. |

Any folder placed in the host's `roms/` folder that contains a `rom.manifest` is discovered automatically and appears in the Start Menu.

## The `.rom` cartridge and GitHub Releases

A downloadable ROM is a **`.rom` file**: a zip archive of the ROM's software with the extension changed. Inside the archive is the same layout as the repository, including `rom.manifest`.

The release model:

1. **Tag a version** in the ROM's repository, using semantic versions such as `v0.1.4`.
2. **Pack the cartridge** from a clean commit. The official packer builds a reproducible `.rom` plus a `.rom.sha256` sidecar, and embeds a `rom-package.json` (`rom_format: 1`) that the installer uses to verify every file. It refuses to pack a dirty working tree, local data folders, symlinks, or anything that looks like a secret or a personal path.
3. **Publish a GitHub Release** for the tag, with the `.rom` and its `.sha256` attached, and a short plain-English description of what changed.
4. **The updater does the rest.** Rosewood OS checks each installed ROM's releases, downloads the new `.rom`, verifies it, and installs it in place, keeping the ROM's data paths untouched. People update when they choose, from the Store's Updates tab.

The Store catalog records, for each ROM, its repository, latest version, release asset, and checksum. Those fields are for the updater. They are never shown to the person using the Store; see [06 · Store and release gate](06-store-and-release-gate.md).

Write every changelog in plain English: what is better for the person, not which files changed.

## Version maturity: `v0.x.x` and `v1.0.0`

Pocket ROMs use semantic versioning.

| Version | Meaning |
|---|---|
| `v0.x.x` | Early and in-progress cartridge packages. The ROM runs, and it may still be changing shape. |
| `v1.0.0` | Reserved for a release that has been tested and judged posh: complete, calm, and finished to the standard in this handbook. |

Do not promote a ROM to `v1.0.0` because the code works. `v1.0.0` means the experience has passed the release gate in [06](06-store-and-release-gate.md) and has been accepted as a finished release.

## How to build a Pocket ROM

1. **Start from a real purpose.** A Pocket ROM does one thing well, locally, for the person at the desk.
2. **Create its repository** with a `rom.manifest`, a standalone launcher, and a page.
3. **Adopt Option 1 chrome.** One host-owned top bar, a calm rail if your ROM has places, and a spacious canvas. See [02](02-chrome-and-layout.md).
4. **Style only with Mira DSC tokens.** Include the skin loader so the ROM follows the desk's skin and can accept a per-ROM Dress-up override:

   ```html
   <script src="http://127.0.0.1:43170/skins/dsc-load.js" data-rom="cc.tfc" data-pick></script>
   ```

   Keep a baked Orbital Obsidian `:root` fallback so the ROM still looks right when it runs on its own.
5. **Keep data in the Model 2 folders** when hosted, and never write user data into the ROM's code folders.
6. **Follow the interaction rules** in [04](04-interaction-and-components.md) and use the shared icons in [05](05-action-icons.md).
7. **Write a Help booklet** if the ROM benefits from one. It becomes **Open Help booklet** in the cartridge menu.

## How to test a Pocket ROM

- **On its own.** Run the standalone launcher and confirm the ROM works in a plain browser window, with its fallback styling.
- **On the desk.** Seat it in Rosewood OS and open it from the Start Menu. Confirm there is exactly one top bar, the cartridge menu works, and Dress-up changes only this ROM.
- **In both default skins.** Check Orbital Obsidian and Solar Alabaster, and at least one community `.dsc` if you have one installed.
- **Data safety.** Create some files, update the ROM, and confirm the files in `my-files/` and `app-data/<rom>/` are untouched.
- **Automated tests.** Run the ROM's own tests.
- **The release gate.** Before release, complete the feature-preservation audit and the live screenshot verification in [06](06-store-and-release-gate.md).
