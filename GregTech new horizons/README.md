# GregTech: New Horizons Pelican Eggs

Choose the egg for your server:

- [GTNH universal](Pelican-GTNH-egg.json) for the standard modpack.
- [GTNH universal + Twist Space Technology](Pelican-GTNH-twist-space-technology-egg.json) for GTNH with TST.

Both support stable, beta, release-candidate and daily modern-Java GTNH server packs. Java 17, 21, 25 and 26 images are included. Choose a Java version within the range shown in the selected server pack's filename.

## Install

1. Import the chosen JSON into Pelican and create a server using that egg.
2. Select a compatible Java image and the wanted versions below.
3. Wait for installation to finish, then start the server and accept the Minecraft EULA when prompted.

For stable, beta or RC releases, set `GTNH_DAILY=false` and enter a `GTVERSION`, for example `2.8.4`, `2.9.0-beta-3` or `2.9.0-RC-2`. Use `latest` for the newest stable release.

For daily builds, set `GTNH_DAILY=true` and `GTNH_DAILY_BUILD=latest` or an available build number. `GTVERSION` is ignored in daily mode.

## Update the server

1. Stop the server and create a **full server backup**.
2. Select the wanted GTNH version, a compatible Java image and, for TST servers, a compatible TST version.
3. Click **Reinstall** and wait for installation to complete successfully.
4. Refresh the panel page and start the server.

The installer does not start the server automatically after reinstalling.

## What is preserved?

World folders are left untouched. The installer backs up and restores:

- `config/JourneyMapServer`
- `server.properties`
- Operators, whitelist and ban files
- `serverutilities/server/ranks.txt` and `players.txt`

The modpack's other configs, libraries and mods are replaced. **Save custom mods and custom configuration separately.** Check that ServerUtilities ranks are enabled again after updating if you use them. TST settings follow the rules above.

These copies are not a full server backup. If installation reports an **unmarked backup**, keep `.gtnh-install-work/backup` and recover its contents or use your full backup before removing the temporary folder and retrying.

## Update an existing egg

Import the new JSON to update the matching Pelican egg, or use its configured update URL once the new files have been published. The universal TST egg retains the old TST egg's UUID so it can update existing installations.

Check the server's startup settings after updating. For the first TST migration test, keep the current GTNH version and set `TST_VERSION` to the currently installed TST version. Set `GTNH_DAILY=false` and `GTNH_DAILY_BUILD=latest` for an ordinary release. Existing values may remain after updating, so check them manually.

If the server still uses an older startup command, reset it to the egg's new default. The new command uses 95% of the container memory limit and automatically confirms Forge/FML update prompts. The old TST egg used 90%; you can retain that limit in a custom startup command if needed. `SERVER_MAXRAM` and `TST_UPDATE` are no longer used.

Updating a shared egg affects every server using it. Use a separate test installation when needed. To add TST to a standard GTNH server, switch it to the TST egg, check its version settings and reinstall after taking a full backup.

When using **Change Egg** to switch between these GTNH eggs, leave **Keep old variables if possible?** enabled. This keeps matching startup values, such as the GTNH version and world name; new settings use the new egg's defaults. Check all version settings, set `TST_VERSION` when adding TST, and select a compatible Java image before reinstalling. Changing the egg resets the Java image and startup command to the new egg's defaults. This toggle does not preserve server files during reinstall.

## Twist Space Technology

`TST_VERSION` is required and has an empty default. Enter a compatible TST release tag, for example `0.7.16`, `0.8.0-beta3.2` or `0.8.0-RC2.3`, or explicitly enter `latest`. Check the [TST releases](https://github.com/Nxer/Twist-Space-Technology-Mod/releases) and [GTNH compatibility table](https://github.com/Nxer/Twist-Space-Technology-Mod#downloads--requirements) before choosing. Players also need a compatible TST version in their clients.

TST is installed on every reinstall:

- The same detected TST version preserves its config and GregTech language files.
- A version change saves those files in `.gtnh-tst-backups` and resets them. Review and reapply your custom settings after the server creates the new config.
- If the installed version cannot be detected, existing settings are preserved and the installer reports it in the log.

With `latest`, a new release can change the version and reset settings during any reinstall. Pin a version to control when this happens.

## Legacy eggs

Historical versions are kept in [legacy](legacy/) for reference. Use the universal eggs for new installations.

The old root filenames [Pelican-GTNH-2.8.X-egg.json](Pelican-GTNH-2.8.X-egg.json) and [Pelican-GTNH-2.8.X-twist-space-technology-egg.json](Pelican-GTNH-2.8.X-twist-space-technology-egg.json) are compatibility copies of the new universal eggs. Their update URLs point to the universal filenames.

## More information

- [GTNH server setup and update guide](https://wiki.gtnewhorizons.com/wiki/Server_Setup#Server_Update)
- [Official GTNH downloads](https://www.gtnewhorizons.com/downloads/)
- [GTNH Discord](https://discord.gg/gtnh)
- [Pterodactyl versions](https://github.com/Loordi/Pterodactyl-eggs/tree/main/GregTech%20new%20horizons)

Future changes to GTNH download locations, archive names or server layout may require an egg update.
