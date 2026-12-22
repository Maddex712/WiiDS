# WiiDS Save Manager

Open **WiiDS Settings → Save Manager**, choose a game, and use:

- **Back up now** to create a dated, verified backup inside WiiDS.
- **Export a backup** to copy a selected backup through Android's file picker.
- **Restore a local backup** to return to an earlier dated backup.
- **Restore a backup file** to select an exported WiiDS backup ZIP.
- **Import a Dolphin save** to select an in-game save through Android's file picker,
  without root. Choose the destination game first; originals and mods stay separate.

Close the running game and any importer before managing saves. If Mario Kart Wii or Retro Rewind is still running in the background, close and reopen WiiDS first. Export a copy to another location before uninstalling WiiDS or switching devices.

WiiDS creates a backup of your current progress before a restore or import. Use the same game, mod and edition that the backup came from.

## Importing from Dolphin

In Dolphin, export the Wii game save as `data.bin`. For GameCube games, use Dolphin's Memory Card Manager to export the individual save as `.gci`. In WiiDS, select the destination game first, choose **Import a Dolphin save**, then pick the exported file. The game card shows which formats it accepts.

| Destination | Accepted import |
| --- | --- |
| Mario Kart Wii | `rksys.dat`, or PAL RMCP Wii `data.bin` export |
| Retro Rewind | Its own `rksys.dat`, or a matching PAL RMCP Wii export; updates both RetroWFC save locations and preserves Pulsar settings |
| NSMB Wii | USA SMNE `wiimj2d.sav`, or its Wii `data.bin` export |
| MSMBWii | Its own USA SMNE `wiimj2d.sav`, or matching Wii export |
| Sunshine | USA GMSE01 seven-block game save exported as `.gci` |
| Eclipse | GMSE04 seven-block `super_mario_sunshine` game save exported as `.gci`; mod settings files are kept |
| Galaxy | Retail big-endian `GameData.bin`, native WiiDS `GameData.bin`, or Galaxy Wii `data.bin` export |
| Kaizo Galaxy | The same containers, selected explicitly for Kaizo's separate profile |
| Resident Evil 4 Wii Edition | Wii `data.bin` exported from Dolphin for the matching USA or European edition |

For Resident Evil 4, select the matching edition before importing. For Retro Rewind, open **Player profiles** after importing the license to bring over a matching Mii or local ratings from the same Dolphin profile. Full memory-card images, complete NANDs and emulator save states cannot be imported.
