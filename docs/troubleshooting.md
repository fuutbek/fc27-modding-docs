# Troubleshooting

Problems we met while building a large FC 27 league mod. Labels such as **Confirmed in game** are explained in the [README](../README.md#how-reliable-is-each-note).

## Quick reference

| Symptom | Likely cause | Section |
|---|---|---|
| Crash at startup after a title update | Unmodified game not launched yet | [Details](#game-crashes-at-startup-after-a-title-update) |
| Crash at startup after a database import | Metadata imported into the database file | [Details](#game-does-not-boot-after-a-database-import) |
| **Settings → Squads** crashes or freezes | Saved settings from another database, or inconsistent data | [Details](#settings--squads-crashes-or-freezes) |
| Freeze on the kit selection screen | Missing crest files | [Details](#freeze-on-the-kit-selection-screen) |
| Raw keys such as `*CM_LeagueObjective_-1` | Missing objectives or text | [Details](#raw-text-keys-on-screen) |
| League missing from quick match | `matchtypes.xml` not updated | [Details](#league-missing-from-quick-match) |
| **Batch Add** command not shown | Wrong folder selected | [Details](#batch-add-command-is-missing) |
| `Failed to load SDK` in FET | Missing SDK file | [Details](#fet-failed-to-load-sdk) |
| Old content still appears in game | Mod Manager uses an old copy | [Details](#changes-do-not-appear-in-game) |

## Start here

1. Launch the game without mods. If it still fails, repair the game first.
2. Go back to the last mod that worked. If that now fails too, suspect the environment (saves, settings, title update) and not your new changes.
3. If the old mod works, split your changes in half and test each part.
4. Check timestamps and logs to be sure the build you think you tested is the one that ran.

Step 2 saved us the most time. We had blamed a new database until a previously working build started to fail in the same way.

## Crashes and freezes

### Game crashes at startup after a title update

**Symptom:** the mod worked before the update. After re-exporting, the game crashes early in startup, while the unmodified game works.

**Fix:** launch the game once without mods, close it, and then launch the modded build.

The same mod file worked afterwards, so its contents were not the cause. Why the unmodified launch helps is **unproven**; we suspect a first-run step for the new version.

### Game does not boot after a database import

**Cause:** `fifa_ng_db-meta.xml` was imported into `fifa_ng_db`. The two entries differ only by the `-meta` suffix.

**Fix:** import the correct file into each entry and export again. To verify, export both from the project and compare them with your build files. The size difference is obvious: in our build the database was about 22 MB and the metadata about 1.4 MB.

### Settings → Squads crashes or freezes

We hit this repeatedly, and more than one factor was involved. Check them in this order.

**1. Saved settings from another mod. Confirmed in game.**

Saved custom tactics can refer to a team ID that does not exist in your database. In our case the ID belonged to a different mod, and it appeared in the same register in every crash dump.

1. Close the game.
2. Open `%LOCALAPPDATA%\EA SPORTS FC 27\settings`.
3. **Move** the `Settings*` files to a backup folder. Do not delete them.
4. Launch the game and open the screen again.

If the crash returns, check whether the files came back. EA app cloud sync restored ours at launch, because another device on the same account had uploaded them. We switched the EA app to offline mode, and the crash did not return. Career saves (`CmMgrC*`, `CmPlr*`) and squad files (`Squads*`) are stored in the same folder and can also depend on a specific database.

**2. Inconsistent database rows.**

We found and fixed the following, although none was proven to cause the crash on its own:

- Clubs linked to two leagues
- Players without a `teamplayerlinks` row
- Duplicate IDs in `default_teamsheets`
- Starting positions that did not match the formation

Run the full [consistency checks](workflow.md#consistency-checks).

**3. Table limits. Unproven.**

Our mod exceeded the inferred limits of several tables. The screen worked after we raised `maxinsert`, but old settings files had been removed around the same time. The later crash with the same signature was traced to those files. We keep the raised limits as a precaution. See [Table limits](workflow.md#table-limits).

### Freeze on the kit selection screen

**Cause:** the new club has no crest images.

**Fix:** import all eight files: four sizes, each in `dark` and `light`. See [Crests and competition logos](workflow.md#crests-and-competition-logos).

### Reading crash dumps

The game writes dumps to:

```text
%LOCALAPPDATA%\EA SPORTS FC 27\CrashDumps
```

Compare the crash address and registers between dumps. If one register holds the same number every time, search for it as a team, player or competition ID in your database **and** in your saved settings.

## Data and display problems

### Raw text keys on screen

- `*CM_LeagueObjective_-1` in a job offer: add rows for the league and cup stages to `objectives.txt`.
- Any other raw key: add the string to every language file. Note the complete key shown on screen before searching.
- Some keys may be absent from EA's own files. We had to add titles for the press conference settings.

### League missing from quick match

Add the league to `data/kickoff/matchtypes`. The UCL, UEL and UECL lists are separate blocks, and we missed them once even though the league appeared elsewhere.

### Club listed under the wrong competition

Check for a second `broadcastleague` row left over from the club's previous league.

### Kit thumbnails display incorrectly

Save them with 4 mipmap levels. See [Kit thumbnails](workflow.md#kit-thumbnails).

### All new managers look the same

Clubs cloned from one template inherit the same manager head. Assign a head model, hair and facial hair to each manager.

### All new clubs play the same formation

This is also a cloning side effect. Update `formations`, `defaultteamdata`, `default_mentalities` and the starting line-up for each club.

### Text import fails on certain characters

The character is not in that language's encoding table. Replace it with a Latin equivalent.

## FET problems

### Batch Add command is missing

The commands appear only on one exact folder in **Data Explorer**:

| Command | Folder |
|---|---|
| Batch Add Kits | `content/character/kit` |
| Batch Add Badges | `content/character/badge`, not `badge_0` or similar |

### Batch Import finds too few files

Batch Import does not search subfolders. Select the folder that directly contains the files, and right-click the matching folder in FET.

### FET stops responding to clicks

Look for an open **Batch Import Complete** message, possibly behind the main window, and close it.

### FET: `Failed to load SDK`

**Cause in our case:** `SDKs\FC27SDK.dll` was missing from the FET folder after a disk clean-up.

**Fix:** reinstall FET from its official source. We recovered by copying the file from another FET installation, and then had to skip the SDK update prompt because that file was older.

### Invalid `PECM bundle-manifest magic`

**Cause:** a manual downgrade left the game with files from two title updates. FET and Mod Manager both failed.

**Fix:** use Steam's **Verify integrity of game files**. For us this was not enough until we renamed `Patch\Win32\cranium_sb.toc`, so that Steam downloaded it again. Avoid downgrading the game by hand.

## Mod Manager problems

### Changes do not appear in game

1. Confirm that the exported `.fifamod` has a new timestamp.
2. Remove the old entry from Mod Manager and add the file again.
3. Make sure only the intended build is enabled.
4. Re-export the changed file from the FET project to confirm that the import worked.

### `Failed to extract anti-cheat launcher`

Mod Manager 2.2.2 showed this error with title update 1.2.0, even with no mods enabled. We found no fix within that version. Use a release that supports your title update. [TODO: add the first working version]

This repository does not cover replacing or bypassing anti-cheat files.

### Warning about a different game version

Open the project in FET after the title update, let the cache rebuild and export the mod again. See [Rebase after a title update](workflow.md#12-rebase-after-a-title-update).

## Still stuck?

Open an issue with the details listed in [Contributing](../CONTRIBUTING.md#report-a-problem-or-correction).
