# Getting started

This guide takes you from an unmodified game to one small, tested mod. For the full league pipeline, continue with [Workflow](workflow.md).

## Requirements

| Tool | Used for | Notes |
|---|---|---|
| EA SPORTS FC 27 (PC) | Running the mod | Keep the installation unmodified and up to date |
| [FIFA Editor Tool](https://www.fifaeditortool.com/download) (FET) | Browsing, exporting and importing game assets | We used 2.2.2, then 2.3.1 |
| FIFA Mod Manager | Enabling `.fifamod` files and launching the game | Must support your title update; [TODO: add confirmed version] |
| Python 3 | Database, competition data and batch image scripts | We used 3.11 |
| Pillow, NumPy, SciPy | Kit textures, crests, thumbnails | Only needed for scripted images |
| rembg | Removing backgrounds from portraits | Optional |

Our Python scripts are not part of this repository. [TODO: add a link if they are published]

## Prepare your workspace

### 1. Start from a clean game

Launch the game once **without mods** after installing it and after every title update. In one case, modded launches crashed at startup after an update and stopped crashing once the unmodified game had been run. See [Troubleshooting](troubleshooting.md#game-crashes-at-startup-after-a-title-update).

### 2. Create one FET project

- Keep all changes in a single `.fifaproject`, and import new batches on top of it.
- Copy the project file before every import session.
- Do not mix several FET versions. Note which copy you launch, because each has its own folder.

We ran FET as administrator. [TODO: confirm whether this is required]

### 3. Export the originals

Export from FET **without a project loaded**, so that you get EA's files and not your own edits. Keep one folder per title update:

```text
originals/
└── <title-update>/
    ├── db/          fifa_ng_db.db, fifa_ng_db-meta.xml
    ├── loc/         one .db per language
    ├── compdata/    competition .txt files
    └── kickoff/     matchtypes.xml
```

You need these to compare changes, to recover from mistakes and to rebuild after a title update.

> [!WARNING]
> Exported originals are copyrighted by EA. Keep them local and never commit them.

### 4. Set up a build folder

Generate files into a separate folder that mirrors the import order. [Workflow](workflow.md#8-assemble-the-import-folder) shows the layout we use.

## Find your way around FET

| Tab | Contents | Example |
|---|---|---|
| **Legacy Explorer** | Files under `data/` and `dlc/` | Database, text, crests, portraits |
| **Data Explorer** | Assets under `content/` | Kits, sleeve badges |

- **Import** replaces one file. Right-click the file itself.
- **Batch Import** loads a folder of files. Right-click the *exact* target folder; subfolders are not searched.
- **Batch Add** creates new assets, such as kits for a new club. Each command appears only on its own folder in Data Explorer. For example, **Batch Add Kits** appears on `content/character/kit`.
- Clear the search box before navigating. An old filter can hide files.
- Close the **Batch Import Complete** message before continuing, because it blocks the window.

## Make a first mod

Replacing one existing crest is a good first test because it touches a single type of asset.

1. In Legacy Explorer, open `data/ui/imgAssets/crest/dark`.
2. Export a crest and note its file name, size and format.
3. Edit it, keeping the name, dimensions and alpha channel.
4. Right-click the original file, choose **Import** and select your version.
5. Repeat for `crest/light` and the smaller crest folders. See the [size table](workflow.md#crests-and-competition-logos).
6. Save the project with `Ctrl+S`.

## Export and install

1. In FET, choose **File → Export to Mod**.
2. Enter a **new** file name for each build. Overwriting the last working mod removes your rollback.
3. Check that the new `.fifamod` exists and has a plausible size and timestamp.
4. In Mod Manager, disable the previous build, then add and enable the new one.
5. Launch the game from Mod Manager.

If you re-export under an existing name, remove the old entry from Mod Manager and add the file again. Mod Manager can keep using its own older copy.

## Test

Test offline and in this order, so that a failure points to a small set of causes:

| Step | What it exercises |
|---|---|
| Game reaches the main menu | Database, metadata, overall mod integrity |
| **Settings → Squads** opens | Database consistency and saved user settings |
| Quick match with a new club | Crests, kits, thumbnails, `matchtypes.xml` |
| New career with a new club | Competition data, fixtures, board objectives, text |
| Simulating a full season | Promotion, play-offs, cups, European qualification |

Use a **new** career for each build that changes the database or competition data.

When something fails, record the exact build name, the title update and the last screen you saw, then see [Troubleshooting](troubleshooting.md).
