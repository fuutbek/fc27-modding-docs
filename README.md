# FC 27 Modding Notes

Practical, unofficial documentation for adding leagues, clubs, competitions, kits and portraits to **EA SPORTS FC 27** on PC with FIFA Editor Tool (FET).

These notes come from building a large offline league mod. They record the asset paths, file formats, import order and failures we actually ran into.

> [!IMPORTANT]
> This is an unofficial community project. It is not affiliated with, endorsed by or supported by Electronic Arts. The repository contains documentation only: no game files, no extracted assets and no ready-made mods.

## Who this is for

- Modders adding new leagues, clubs or cups to FC 27
- Kit, crest and portrait creators who need folder names and texture sizes
- Anyone debugging a modded game that crashes, freezes or shows raw text keys

You should be comfortable with file paths, spreadsheets or CSV-style data, and basic scripting. Python helps for database work but is not needed for image-only mods.

## Documentation

| Document | Contents |
|---|---|
| [Getting started](docs/getting-started.md) | Tools, project setup, first import, installing and testing a mod |
| [Workflow](docs/workflow.md) | Full pipeline: database, competition data, text, images, kits, import order, export |
| [Troubleshooting](docs/troubleshooting.md) | Crashes, import mistakes and game-update problems, with fixes |
| [Contributing](CONTRIBUTING.md) | How to report corrections and add notes |

## Quick start

1. Read [Getting started](docs/getting-started.md) and install FET and FIFA Mod Manager.
2. Create one FET project and back it up.
3. Export the original version of every file you plan to change.
4. Make one small change, such as a single crest, and import it.
5. Export the project to a `.fifamod` with a new file name.
6. Enable only that mod in Mod Manager and check the result offline.
7. Move on to the full [workflow](docs/workflow.md).

## How reliable is each note?

Statements that need a qualifier carry one of these labels:

| Label | Meaning |
|---|---|
| **Confirmed in game** | The result was seen in a running game |
| **File-level only** | Files passed our checks or imported cleanly, but the in-game result was not confirmed |
| **Unproven** | A working theory; test it before relying on it |

`[TODO: ...]` marks information that is still missing. Contributions that fill these gaps are welcome.

## Scope

Covered: offline modding of the database, competition data, localization, 2D images and kit textures.

Not covered:

- Online modes, or anything that disables or bypasses anti-cheat
- Distribution of EA files or other copyrighted assets
- Stadium and 3D trophy import, which we have not completed in game

## Tested versions

| Component | Version |
|---|---|
| Game | Title updates 1.1.0 to 1.3.0 |
| FIFA Editor Tool | 2.2.2 and 2.3.1 |
| FIFA Mod Manager | 2.2.2 (did not launch title update 1.2.0); [TODO: add the version currently in use] |

Paths, limits and IDs can change with any title update. Check them against your own export.

## License

The documentation is released under the [MIT License](LICENSE).

The license covers only the original text in this repository. It grants no rights to EA's game, files or trademarks, or to club, league, sponsor and manufacturer logos.

## Disclaimer

EA SPORTS, EA SPORTS FC and related names are trademarks of Electronic Arts Inc. All other trademarks belong to their owners and are used here for identification only.

Modding can break saves or the game installation, and may conflict with the game's terms. Use these notes at your own risk, keep backups and play modded builds offline.
