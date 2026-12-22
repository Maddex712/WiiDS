# Super Mario Galaxy and Kaizo in WiiDS

Use an ARM64 AYN Thor with both displays, Vulkan and Android 12L or newer. WiiDS prepares Galaxy on the handheld.

## Fresh setup

1. Install the [WiiDS ARM64 APK](../../README.md#quick-start). Update in place to keep your saves. In 2.1, choose **Get engine → Download** on Galaxy’s game card if prompted.
2. Copy a clean **USA RMGE01 revision 0 ISO** to the device. The 2.1 importer also accepts the **European RMGP01 revision 0** disc for the base game. Use the USA disc for Rebalanced. NKit and patched discs cannot be used for setup.
3. Open **WiiDS Settings → Your games → Super Mario Galaxy**, select the ISO and choose **Set up Galaxy**. Allow storage access and keep setup open until it finishes.
4. Keep WiiDS open while it prepares the game and maps. This can take several minutes. After copying the disc, allow **7.6 GB** of free space with movies or **2.8 GB** without them. RVZ requires the full space. Use a clean ISO for the low-space option.
5. Launch Galaxy from the Wii Home Menu. Press **Back** for Quick Save, Controls or Return to WiiDS.

Close Galaxy before importing again. If setup stops, retry with the original disc and keep your app data.

## Kaizo Mario Galaxy Rebalanced 2.1

1. Use the same clean **USA RMGE01 revision 0** Galaxy disc as above.
2. Select **Kaizo Mario Galaxy Rebalanced 2.1** in **WiiDS Settings → Your games**, then
   choose **Set up Rebalanced**.
3. Select the creator's original **Rebalanced 2.1 ZIP** using **Choose ZIP**.
   The dialog includes an **Official download** link if you need the patch.
   WiiDS accepts the exact supported archive; other versions and repacked ZIPs
   are refused. Its SHA-256 is
   b0b43ee39e3b2c2b7a3dcc4bc33d77718cb97da4b95f490146ec8a80ceddd548.
4. Keep setup open while WiiDS applies the patch and
   generates its own lower-screen art/models. Wait until the card reports ready.

The creator's patch ZIP is not bundled. Kaizo has its own NAND, saves, settings,
import state and lower-screen data. Original Galaxy progress is not copied into
the mod, and the author's optional Luigi-unlocked save is not installed. Keep
additional room for this separate game profile and its prepared files.

## Controls and picture settings

The lower-screen mode hint appears for five seconds after playable control begins;
it stays hidden after Home/resume. Change modes later through **Controls > Lower
screen**. Right-stick Camera mode uses the game's permitted horizontal turns;
camera elevation stays under game control.

**Display > Picture** offers Original, neutral Smooth and optional Smooth + glow.

For save backups, restore and supported Dolphin imports, use the shared
[Save manager](../SAVE_MANAGER.md). Choose Galaxy or Kaizo explicitly.

## Existing standalone-helper profiles

The old helper stays installed and untouched. Android isolates its private data,
so an ordinary WiiDS update cannot silently read its NAND. Existing users can
import a **copy** before importing a disc into the new WiiDS Galaxy profile:

1. Copy the old helper's external `files/` and internal `files/nand/` using your
   backup tools. Its debuggable package can be exported with `adb pull` and
   `adb exec-out run-as io.github.maddex712.wiids.galaxy tar`. Close Galaxy first;
   never uninstall or clear it to migrate.
2. From the named source ZIP, run:

```powershell
python -I experiments/galaxy-thor/Export-LegacyProfile.py --external C:/GalaxyBackup/files --nand C:/GalaxyBackup/nand --out C:/GalaxyBackup/Galaxy-profile.zip
```

3. Copy that private ZIP to shared storage and choose **Import legacy Galaxy
   backup** on WiiDS's Galaxy card. It verifies every SHA-256 and copies the
   profile transactionally. It refuses to overwrite an existing WiiDS Galaxy
   profile. Keep the helper and backup until a normal save/reload has passed.

This ZIP contains game/save data: do not publish it. Fresh users never need it
or the helper. The integrated roots are WiiDS internal `files/galaxy/nand` and
external `files/galaxy/GalaxyData`, with generated `ThorHud` inside it. No global
GalaxyData folder or another game's save directory is used.

## Map coverage

Castle Gardens has a flat map. The 3D planet view shows a marker for your character and omits animated enemies and NPCs. Some surfaces may appear dark or be missing.

## Credits

OpenPort-Labs Galaxy-Android (GPL-3.0), SMGCommunity Petari (CC0), bigmak94/GalaxyQuest, CPython, NumPy, Pillow, FreeType and included dependencies. This software is based in part on the work of the FreeType Team.
