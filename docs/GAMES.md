# WiiDS game guide

Choose a game or mod from the Wii Home Menu. Each has its own channel. Open **WiiDS Settings → Your games** to import a disc or set up a mod.

Check the [disc region and revision](../README.md#exact-game-files-for-each-game) before copying a game. WiiDS requires Android 11 or newer on ARM64. The first Super Mario Galaxy and Rebalanced require Android 12L or newer.

With WiiDS 2.1, open the game card under **Your games**. If it offers **Get engine**, tap **Download** before importing the disc. To install engines offline, choose **Offline bundle** and select the matching `.apks` file from the [2.1 offline kit](https://github.com/Maddex712/WiiDS/releases/tag/v2.1.0).

For split WBFS imports, keep the `.wbfs` file and its `.wbf1`/later numbered parts together in the
same folder. Grant storage access and use **Search again** in **Your games**, which collects sibling
parts. **Choose file** opens only the single selected file.

## Project+ setup

Import USA Brawl revision 2 (`RSBE01`). In **Your games**, choose **Install Project+** for the official 3.2.1 pack. To use an existing Dolphin ZIP or a matching `sd.raw` and `RSBE01.gct`, select **Other Project+ setup options**.

## Mario Kart Wii

Race on the upper display. Follow the course map, racer portraits, standings, held items and timer below.

Import your **Europe/PAL `RMCP01`, revision 0** dump through **Your games**. The USA disc is not the
supported input for this build. There is no mod-content download for Original Mario Kart Wii.

## Retro Rewind

Import **PAL `RMCP01`, revision 0** first. Open **Retro Rewind updates** in WiiDS Settings to download the latest compatible pack from the Retro Rewind team. Allow space for the extra tracks and keep your internet connection active during installation.

The lower screen shows a course map when it matches the installed track. If a new release of Retro Rewind requires a newer WiiDS version, update WiiDS first.

## New Super Mario Bros. Wii

The original side-scrolling Wii adventure. Its companion uses an NSMB2-style arrangement built from
the game's own art. In a course, it shows the course name and lives, a progress track ending at the
Bowser flag, a large Star Coin tray, score and a tall stored-item box. Coins and time stay on the
upper display. On the world map, the lower screen shows the route and Mario's position above linked
world bubbles. Press **R3** to drop the stored power-up above Mario. The course progress marker is an
approximation of horizontal position within the current zone, not an exact checkpoint indicator.

Import your **USA `SMNE01`, revision 1** dump. Revisions 0 and 2 are not interchangeable with this
runtime. Required disc metadata must come from your own dump.

## MSMBWii: Just a Little Adventure

MidiGuyDP and Fredo’s level pack has its own courses and save file. It shares the [New Super Mario Bros. Wii controls and lower screen](#new-super-mario-bros-wii).

Import the **USA revision 1 NSMB Wii disc** above. Installation of the bundled MSMBWii mod starts
automatically after that import. If it was cancelled or did not finish, open MSMBWii's card in
**Your games** and choose **Install mod** or **Retry mod installation**. On 2.1, install the game engine if WiiDS offers **Get engine**. WiiDS prepares the included level pack from your own NSMB Wii disc.

## Super Mario Sunshine

Mario's GameCube adventure on Isle Delfino, running through the native Sunshine port. The lower
screen pairs a postcard with a live overhead area map built from the game's collision floor, with
a moving Mario marker. It also shows the area and episode, original-art Shine/blue-coin/coin counters
and episode Shine slots in the supported retail areas. The menu companion uses the game's live title
sky.

The Airstrip map focuses on the main island. The small outlying island is outside the map.

Import your **USA `GMSE01`, revision 0** dump. The 2.1 importer also accepts **Europe `GMSP01`, revision 0** for base Sunshine. Use the USA disc for Eclipse and Sunburn. Each mod keeps its own settings and saves.

## Super Mario Eclipse 1.1.0

Eclipse has its own channel and progress. The touchscreen shows Mario’s position, the area name and a postcard.

Import **USA Sunshine `GMSE01`, revision 0**. Open **Your games → Choose Eclipse patch** and select the official **1.1.0 xdelta**. You can also import the exact supported prepatched `GMSE04` image. [Eclipse setup](release/ECLIPSE.md)

Regular Sunshine's image, settings and saves stay separate. Existing standalone Sunshine or Eclipse
apps are not replaced, and their saves are not automatically copied into WiiDS.

## Display settings

Use **WiiDS Settings → Screen setup** to assign the two displays. For games that offer 120 FPS interpolation, the extra frames smooth motion while gameplay runs at its original speed.

## Case artwork

Case plastic follows the shelf's hardware style: white for Mario Kart Wii/Retro Rewind, red for
NSMB Wii/MSMBWii, black for Sunshine/Eclipse. Printed spines use the following full-cover sources:

| Case | Spine source |
|---|---|
| Mario Kart Wii | [GameTDB retail cover scan](https://www.gametdb.com/Wii/RMCE01) |
| New Super Mario Bros. Wii | [GameTDB retail cover scan](https://www.gametdb.com/Wii/SMNE01) |
| Super Mario Sunshine | [GameTDB retail cover scan](https://www.gametdb.com/Wii/GMSE01) |
| Retro Rewind | [GameTDB community cover](https://www.gametdb.com/Wii/RMCETO) |
| Super Mario Eclipse | [GameTDB community cover](https://www.gametdb.com/Wii/GMSE04) |
| MSMBWii | Custom adaptation of the NSMB Wii scanned spine and the selected mod title artwork |

These are image crops applied to the projected case spine, rather than text labels standing in for
the printed packaging. Community/custom covers are not Nintendo retail releases. The Mario Kart
spine scan is USA artwork; that presentation choice does not change the PAL game-input requirement.
Nintendo and the respective fan-art creators retain their artwork rights. See the
[component notices](release/WIIDS-NOTICE.md) for the other presentation and runtime credits.

## Super Mario Galaxy 1

Choose **Set up Galaxy** and follow the [setup and save transfer guide](release/GALAXY-SETUP.md). Use a clean **USA `RMGE01`, revision 0** ISO. The 2.1 importer also accepts **Europe `RMGP01`, revision 0** for the base game.

The lower screen shows Mario or Luigi on a 3D planet. Castle Gardens uses a flat map. Moving enemies and other characters do not appear on the map.

## Kaizo Mario Galaxy Rebalanced 2.1

Rebalanced has its own channel, saves and settings.

Use your clean **USA RMGE01 revision 0** Galaxy disc. In **Your games**, choose
Kaizo's card and **Set up Rebalanced**. Select the creator's original **Rebalanced
2.1 ZIP** when prompted; the dialog's **Official download** opens its download
page. The patch ZIP is not bundled. Other versions or repacked ZIPs are refused.
See the [Galaxy/Kaizo setup guide](release/GALAXY-SETUP.md#kaizo-mario-galaxy-rebalanced-21).

Rebalanced starts with its own progress. It does not automatically import your Galaxy progress or the optional Luigi save.

## Shared tools

- [Save manager](SAVE_MANAGER.md): dated WiiDS backups, export/restore and supported Dolphin in-game save imports.
- [Game shortcuts](FRONTEND_LAUNCHING.md): individual pinned shortcuts for Cocoon and compatible Android launchers.
- RetroAchievements is unavailable in WiiDS 2.1.
- Galaxy **Controls > Lower screen** selects Trackpad or Planet. Trackpad moves the Star Pointer relatively; lifting your finger keeps the cursor in place. Planet retains orbit/zoom controls.
- NSMB tilt and physical shake start enabled unless you saved an explicit Off setting.

## Controller remapping

- **Galaxy** · Back → Controls → Buttons
- **NSMB Wii and MSMBWii** · Settings → Controller
- **Sunshine and Eclipse** · Open the game’s controller settings from WiiDS.
- **Mario Kart Wii and Retro Rewind** · Back → Controller. Button labels follow the Xbox layout.

## Pokémon XD: Gale of Darkness

Choose the USA `GXXE01` revision 0 disc in **Your games**. The lower screen holds the field and battle menus, items and party. Use **Save Manager** to back up or restore your progress.

## Pokémon XG: NeXt Gen

Import the supported XD disc, select **Choose XG 1.2.1 patch** and choose StarsMmd’s UPS file. XG uses its own save slots, move types and effectiveness.

## Pokémon Colosseum

Import USA `GC6E01` revision 0. Check the area map between battles. In combat, use the touchscreen to pick your Pokémon’s moves and targets.

## Animal Crossing: City Folk

Import the European **Animal Crossing: Let’s Go to the City** disc (`RUUP01`, revision 1). Use the lower screen as a Wii Remote trackpad, find landmarks on the town map and manage items in Pockets.

## Resident Evil 4 Wii Edition

Import **USA `RB4E08`** or **Europe `RB4P08`**, both revision 0. Use **Your games → Manage versions** to switch editions. Each edition keeps a separate save. To bring progress over from Dolphin, use [Save Manager](SAVE_MANAGER.md#importing-from-dolphin).

## The Wind Waker

Import **USA `GZLE01`** or **Europe `GZLP01`**, both revision 0. Switch editions under **Your games → Manage versions**. Each edition keeps a separate save.

## Pikmin, Pikmin 2 and Super Paper Mario

Use the **New Play Control!** Wii releases for Pikmin and Pikmin 2. Import USA `R9IE01` for Pikmin and USA `R92E01` for Pikmin 2, both revision 0. Super Paper Mario uses Europe `R8PP01`, revision 1.

## Super Mario Galaxy 2

Import a complete USA `SB4E01`, revision 0 disc. Keep WiiDS open while it imports the game and prepares its maps. For **Neo Mario Galaxy**, use Aurum's official `nmg_v1.6.1.zip` and the same supported Galaxy 2 disc.

## Setting up the other 2.1 mods

| Mod | What to select in Your games |
|---|---|
| Newer Super Mario Bros. Wii | Your creator-patched Newer 1.30 USA `SMNE03` revision 1 disc on the Newer card |
| Super Mario Sunburn | Your creator-patched Sunburn 1.8 USA `GMSE03` disc on the Sunburn card |
| Super Smash Bros. REX | **REX setup → Import REX console ZIP**, then the official REX 0½ Hotfix 1 Wii ZIP. Start with USA Brawl revision 2 |
| Pokémon XD Director's Cut | A USA Pokémon XD disc patched with `DX_3_0_2.xdelta`, selected under the Director's Cut card |
| Pokémon Grand Colosseum | A USA Colosseum disc patched with the Johto, Hoenn or Kanto 3.1 non-Nuzlocke UPS, selected under **Grand Colosseum** |
| Animal Crossing: City Folk Deluxe | Aurum's official Deluxe 1.1.2 download and the supported Europe City Folk revision 1 disc |

If a mod asks for an engine, install it from the original game's card and reopen WiiDS before importing the mod. Grand Colosseum's three regions share one engine.
