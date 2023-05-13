# Description  
  
  In order to keep things "simple" i tried to generate an "all-in-one" script that can guide you through almost every step of setting up your Game-and-Watch.
  
## Main Menu
<kbd>![Main_Menu](https://github.com/ManCloud/game-and-watch-msys2/assets/12699580/d7d311cb-333c-4a52-913c-e263a724f195)</kbd>

The Main Menu has the following options:
 * Install Build-Environment
 * Init/Update Repos
 * GnW-Backup Menu
 * Flash GnW-Patch (needs Backup)
 * Flash GnW-Retro-Go
 * Flash GnW-Zelda3
 * Settings Menu
 * Quit

The *-Menu options will take yo to their corresponding Menus (see below) and the Quit option... well... have a guess ;)

Option "1. Install Build-Environment" will install all neccessary tools and toolchains to be able to build and upload the hacks, patches, emulators etc.
Option "2. Init/Update Repos" will download/update the "Backzp/Patch/Retro-Go/Zelda3" repos as well as copy some build scripts and other files to the folders for this script to work.

**The steps 1 and 2 should be done in order and must be done prior to anything else!**

The other steps will do as they say and (besides Patch) have no underlying Menus. Simply connect your Game-and-Watch system to your Programmer and let the script do its magic ^^

Option "4. Flash GnW-Patch" requires that either the GnW-Backup process was done (having the backups in "./game-and-watch-backup/backups/") or that the backup files (flash_backup_{system}.bin and internal_flash_backup_{system}.bin) are present in "./game-and-watch-patch/"

Option "6. Flash GnW-Zelda3" requires that a dump of "Zelda - A link to the Past" (USA) is placed as "zelda3.sfc" inside "./game-and-watch-zelda3/zelda3/tables/"

If the files are missing the script will inform you!

## Backup Menu
<kbd>![GnW-Backup_Menu](https://github.com/ManCloud/game-and-watch-msys2/assets/12699580/b76995ec-411c-4d0a-a737-1c400cdb3776)</kbd>

The Backup Menu will guide you through the process of backing up the content of your Game-and-Watch system as well as unlocking it and therefore open it for the world of Custom-Firmware and mods.

The steps are pretty self explainatory therefore i will not go into detail.
Please make sure that the "system settings" as well as the "programmer" are set properly (see Settings Menu)

## Settings Menu
<kbd>![Settings_Menu](https://github.com/ManCloud/game-and-watch-msys2/assets/12699580/f1323707-4425-4309-a303-ee3411c08818)</kbd>

The Settings Menu gives you the option to specify what your target configuration shall look like and which hardware you have.

 * System: choose between "mario" and "zelda" (default: zelda)
 * Adapter: choose between pico(probe) and stlink
 * Storage: set EXTFLASH capacity (between 4 and 512 Mbytes - in powers of 2)
 * Triple Boot: choose, whether you want to have dual-boot or triple-boot functionality (e.g. Stock + Retro-Go; Stock + Retro-Go + Zelda3)
 * Clean Build: Set if you always want to clean the project before you build (should be enabled after you changed Storage or System Settings)