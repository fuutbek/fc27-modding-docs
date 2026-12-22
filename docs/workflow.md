# Workflow: adding a league

This is the pipeline we used to add leagues with new clubs, players, cups, kits and portraits. For smaller mods, use only the steps that apply.

**Contents**

1. [Plan the league and reserve IDs](#1-plan-the-league-and-reserve-ids)
2. [Build the database](#2-build-the-database)
3. [Build the competition data](#3-build-the-competition-data)
4. [Add the league to quick match](#4-add-the-league-to-quick-match)
5. [Add text](#5-add-text)
6. [Prepare images](#6-prepare-images)
7. [Prepare kits](#7-prepare-kits)
8. [Assemble the import folder](#8-assemble-the-import-folder)
9. [Validate before importing](#9-validate-before-importing)
10. [Import into FET](#10-import-into-fet)
11. [Export and test](#11-export-and-test)
12. [Rebase after a title update](#12-rebase-after-a-title-update)

## 1. Plan the league and reserve IDs

Decide these before generating any files:

- Clubs, including any that already exist in the game
- Season format: rounds, splits, play-offs, promotion and relegation
- Domestic cups and European or continental places
- ID ranges for teams, players, managers, leagues and competitions

Keep every ID in one shared file. If several people or batches work in parallel, give each its own range, because collisions are hard to untangle later.

Check that an ID is free in **both** the database and the competition data. EA already uses some numbers that look free: in our exports, competition IDs `2076` and `2118` were taken.

`teams.cityid` is a 10-bit field, so its maximum value is 1023. Few city IDs are unused, so plan to reuse existing cities.

## 2. Build the database

The main database is two files that belong together:

| File | Role |
|---|---|
| `data/db/fifa_ng_db` | Table data |
| `data/db/fifa_ng_db-meta` | XML with field definitions and table limits |

### Start from the latest working build

Each build should read the previous working database and write to a new file. Afterwards, compare the two and confirm that existing leagues did not change.

### Tables to cover

| Area | Tables |
|---|---|
| League | `leagues`, `competition`, `leagueteamlinks`, `broadcastleague`, `competitionballs`, `leaguerefereelinks` |
| Club | `teams`, `manager`, `teamkits`, `teamstadiumlinks` |
| Squad | `players`, `teamplayerlinks`, `playerloans` |
| Tactics | `formations`, `defaultteamdata`, `default_teamsheets`, `default_mentalities` |

We created new clubs by cloning an existing one and replacing its values. Cloning copies *everything*, including the formation and the manager's head model, so set those explicitly.

### Rules that prevented problems

- **Reuse existing players.** Search the whole database, including free agents, before creating a player. Date of birth plus nationality is not enough to identify someone, so compare names too.
- **Use valid positions only.** EA's players use codes `0, 3, 5, 7, 10, 12, 14, 16, 18, 23, 25, 27`. Codes `2`, `8` and `21` (RWB, LWB and CF) are not used in FC 27.
- **Leave wages and release clauses alone.** They are zero for almost all EA players, and the game appears to calculate them.
- **Move clubs cleanly.** When an existing club changes league, remove its old rows from `leagueteamlinks` and `broadcastleague`.

### Consistency checks

EA's own data follows these rules, so check them after every build:

- [ ] One row per team in `teams`, `formations`, `default_teamsheets`, `defaultteamdata` and `manager`
- [ ] No duplicate team and league pair in `broadcastleague`
- [ ] Every `teamplayerlinks` row points to an existing team and player
- [ ] No player appears twice in a squad, and shirt numbers are unique within it
- [ ] Every player on a team sheet belongs to that club and is listed once
- [ ] Starting positions in `teamplayerlinks` match the club's formation
- [ ] Every club in a league has a `broadcastleague` row
- [ ] No squad exceeds 52 players; we also required at least 18

### Table limits

Each table in the metadata XML has a `maxinsert` value. From EA's figures, we inferred this relationship:

```text
effective limit = EA's row count + maxinsert
```

| Table | Inferred limit |
|---|---|
| `players` | 27000 |
| `teamplayerlinks` | 27000 |
| `teamkits` | 5000 |
| `manager` | 1300 |

Large mods can exceed these. We raised `maxinsert` and `maxdelete` in `fifa_ng_db-meta` and ship that file with the database. **Unproven:** the build with raised limits works in game, but we have not isolated whether the raised limits are required. Background is in [Troubleshooting](troubleshooting.md#settings--squads-crashes-or-freezes).

## 3. Build the competition data

Competition data defines calendars, groups, knockout rounds and qualification. It is a set of comma-separated text files in:

```text
dlc/dlc_FootballCompEng/dlc/FootballCompEng/data/compdata
```

| File | Purpose |
|---|---|
| `compobj.txt` | Object tree: competitions, stages and groups |
| `compids.txt` | List of competition objects |
| `settings.txt` | Rules for each object |
| `standings.txt` | Slots in each group |
| `schedule.txt` | Match days, number of games and kick-off times |
| `advancement.txt` | Which group position feeds which slot |
| `tasks.txt` | Filling competitions from leagues, tables or fixed teams |
| `initteams.txt` | Initial teams |
| `objectives.txt` | Board objectives |
| `weather.txt` | Weather by period |

### Object tree

A `compobj.txt` row is `id,type,code,name,parent`. We worked with these types:

| Type | Object |
|---|---|
| `3` | Competition, such as `C2330` |
| `4` | Stage, such as `S1` |
| `5` | Group |

Object IDs are sequential and can shift in a title update. Look competitions up by code, and never hard-code object IDs.

### Useful patterns

Copy the structure of an EA competition that already behaves the way you need:

| Need | EA example |
|---|---|
| League that splits into groups, keeping points | Scotland, `C50` |
| Domestic cup | Norway `C217`, Austria `C212` |
| One-off super cup | Community Shield, `C228` |
| Separate promotion play-off | `C414` |
| One league with two groups | MLS `C39`, with the `mls_group_structure` table |

Qualification for European cups is driven by `tasks.txt` entries such as `FillFromTopCoefficientCountry` and `FillFromCompTableBackupLeague`. The target pools are priority lists: the first clubs that fit are taken, and the rest act as reserves.

Add `objectives.txt` rows for new leagues and cup stages. Without them, the job offer can show a raw key such as `*CM_LeagueObjective_-1`.

### Real fixtures

Optional fixture files go in the `schedules` subfolder of `compdata`:

```text
C<competition id>_S1_2026.txt
```

```csv
DatePlayed,KickOffTime,HomeTeamId,AwayTeamId
20260410,1915,<home team id>,<away team id>
```

Dates and times must match the stage's rows in `schedule.txt`. Also check that each club plays the right number of matches and that every pairing appears as expected.

## 4. Add the league to quick match

Quick match lists come from `data/kickoff/matchtypes` (XML). Add your league wherever comparable leagues are listed:

```xml
<task id="FillFromLeague" data="CSMH:S1:G1,<league id>,0"/>
```

Check the UCL, UEL and UECL blocks separately. A league can appear in the general list and still be missing there.

## 5. Add text

Text lives in `data/loc`, with one `.db` per language. Our exports contained 21.

- Add new keys to **every** language file, or raw keys appear in the missing ones.
- Do not overwrite existing strings unless you mean to rename something.
- Each language table can encode only certain characters. Azerbaijani `ə` failed for us, so we used Latin replacements there.
- The files are encrypted and compressed. Use a tool that can read and write them. [TODO: name a recommended public tool]

New leagues and cups need names for the competition, its stages and its info card, not just the league title.

## 6. Prepare images

All paths below are under `data/ui/imgAssets`. We used uncompressed 32-bit DDS files with alpha.

### Crests and competition logos

Each folder has `dark` and `light` subfolders, and both need a file. Crests are named `l<team id>.dds` and competition logos `l<competition id>.dds`.

| Folder | Size | Content |
|---|---|---|
| `crest` | 256×256 | Club crest |
| `crest50x50` | 50×50 | Club crest |
| `crest32x32` | 32×32 | Club crest |
| `crest16x16` | 16×16 | Club crest |
| `league` | 256×256 | Competition logo |
| `league512x512` | 512×512 | Competition logo |
| `league1024x1024` | 1024×1024 | Competition logo |
| `league512x128` | 512×128 | Horizontal logo |
| `leagueLogos_tiny` | 64×64 | Competition logo |

> [!CAUTION]
> Provide all eight crest files for a new club. Missing crests froze the game on the kit selection screen.

### Portraits

| Folder | File name | Size |
|---|---|---|
| `heads` | `p<player id>.dds` | 256×256 |
| `heads_staff` | `heads_staff_<headassetid>.dds` | 256×256 |

`headassetid` is a field in the `manager` table.

A portrait is only a 2D menu image. The in-match appearance comes from database fields such as `hairtypecode`, `haircolorcode` and `facialhairtypecode`. We left players with an EA face scan (`hashighqualityhead`) unchanged.

### Sleeve badge

A 256×256 PNG, in a folder of its own:

```text
<competition id>_0/badge_<competition id>_0_0_0_1_color.png
```

## 7. Prepare kits

**Batch Add Kits** expects one folder per kit, named `<team id>_<variation>`:

| Variation | Kit |
|---|---|
| `0` | Home |
| `1` | Away |
| `2` | Goalkeeper |
| `3` | Third |

Each folder holds seven PNG textures:

| File | Size |
|---|---|
| `jersey_<team>_<variation>_0_color.png` | 2048×2048 |
| `shorts_<team>_<variation>_0_color.png` | 1024×512 |
| `socks_<team>_<variation>_0_color.png` | 512×256 |
| `crest_<team>_<variation>_0_color.png` | 256×256 |
| `crest_shorts_<team>_<variation>_0_color.png` | 256×256 |
| `brand_jersey_<team>_<variation>_0_color.png` | 256×256 |
| `brand_shorts_<team>_<variation>_0_color.png` | 256×256 |

Notes on the jersey texture:

- The crest and manufacturer logo are separate layers. Do not paint them on the jersey.
- In the EA jerseys we examined, sponsors were part of the jersey texture itself.
- On the template we used, the front is upright in the lower middle and the back is rotated 180° above it. Export an EA jersey and use it as your layout guide.
- Each club also needs `teamkits` rows. Choose number colours that contrast with the shirt.

### Kit thumbnails

| Property | Value |
|---|---|
| Folder | `data/ui/imgAssets/kits` |
| Name | `j<variation>_<team id>_0.dds` |
| Size | 256×256 |
| Mipmaps | 4 levels |

## 8. Assemble the import folder

Collect finished files in one folder, numbered in import order:

```text
import/
├── 1_db/                 fifa_ng_db.db, plus fifa_ng_db-meta.xml if changed
├── 2_compdata_batch/     the 10 .txt files and nothing else
├── 3_schedules_batch/    C<id>_S1_2026.txt
├── 4_kickoff/            matchtypes.xml
├── 5_loc_batch/          one .db per language
├── 6_assets/             <image folder>/<dark|light>/*.dds
├── 7_heads/              p<player id>.dds
├── 8_kits_batch/         <team id>_<variation>/*.png
├── 8_thumbs/             j<variation>_<team id>_0.dds
└── 9_badges_batch/       <competition id>_0/*.png
```

The database, competition data, text and `matchtypes.xml` are **cumulative**: each import replaces the whole file. Build them on top of your previous versions, or earlier work is lost. Images and kits are added individually, so a batch needs only the new ones.

## 9. Validate before importing

Testing in game is slow, so catch what you can offline:

- [ ] The [database checks](#consistency-checks) pass
- [ ] Earlier leagues are unchanged compared with the previous build
- [ ] No row count exceeds its table limit
- [ ] Every object referenced in the competition data exists
- [ ] No slot is filled twice, and no knockout slot is empty
- [ ] Every team ID in the competition data exists in the database
- [ ] Every new competition and stage name exists in every language
- [ ] Every new club has eight crest files, its kits and matching thumbnails

## 10. Import into FET

Back up the project, then import in this order:

| # | Content | Explorer and target | Command |
|---|---|---|---|
| 1 | Database | Legacy: `data/db` → file `fifa_ng_db` | Import |
| 2 | Metadata, if changed | Legacy: `data/db` → file `fifa_ng_db-meta` | Import |
| 3 | Competition data | Legacy: `dlc/dlc_FootballCompEng/dlc/FootballCompEng/data/compdata` | Batch Import |
| 4 | Fixtures | Legacy: `schedules` inside `compdata` | Batch Import |
| 5 | Quick match | Legacy: `data/kickoff` → file `matchtypes` | Import |
| 6 | Text | Legacy: `data/loc` | Batch Import |
| 7 | Crests and logos | Legacy: `data/ui/imgAssets/<folder>/<dark or light>` | Batch Import, once per folder |
| 8 | Player portraits | Legacy: `data/ui/imgAssets/heads` | Batch Import |
| 9 | Manager portraits | Legacy: `data/ui/imgAssets/heads_staff` | Batch Import |
| 10 | Kits | Data: `content/character/kit` | Batch Add Kits |
| 11 | Kit thumbnails | Legacy: `data/ui/imgAssets/kits` | Batch Import |
| 12 | Sleeve badges | Data: `content/character/badge` | Batch Add Badges |

> [!WARNING]
> `fifa_ng_db` and `fifa_ng_db-meta` sit next to each other. Importing the XML into the wrong one stopped our game from booting.

Read the result message after each step. The ten competition files, for example, should report `10 existing assets imported`. A different count usually means the wrong folder or missing files.

To replace the textures of a kit that already exists, use **Batch Import** on that club's own folder below `content/character/kit` instead of adding the kit again.

## 11. Export and test

1. Save with `Ctrl+S`.
2. Choose **File → Export to Mod** and use a new name.
3. Re-export the database from the project and compare it with your build file. This catches imports that went to the wrong place.
4. Disable the old mod, enable the new one and follow the [test order](getting-started.md#test).

## 12. Rebase after a title update

1. Launch the unmodified game once.
2. Let FET rebuild its cache, then export the new originals without a project loaded.
3. Compare them with the originals from the previous version.
4. Re-export the mod, even if nothing relevant changed. Mod Manager warned us about mods made for a different game version.

If EA changed a file that you also changed, merge three versions: old EA, yours and new EA.

| File | Merge approach |
|---|---|
| Database | By record, using table keys |
| Text | Take the new EA strings, then add yours again |
| Competition data | Regenerate from the new EA files |
| `matchtypes.xml` | Compare, then apply your entries again |

Do not use a line-based merge such as `git merge-file` for competition data. In title update 1.2.0, EA's changes shifted later object IDs by one, so matching lines no longer meant the same object.
