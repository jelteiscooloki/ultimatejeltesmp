# UltimateJelteSMP Edition

This is a custom-branded edition of the supplied UltimateDonutSMP V2 project.

## Rebrand changes
- Bukkit plugin display name: `UltimateJelteSMP`.
- New cyan/blue console startup banner and custom SVG logo.
- Main admin command is available as `/ultimatejeltesmp` and `/ujelte`.
- Existing `/uds` and `/udsmp` aliases remain available.
- Existing `ultimatedonutsmp2.*` permission nodes and Java package names are retained for compatibility.

## First launch after rebranding
Bukkit derives the plugin data-folder name from the plugin name. Stop the server, back up the old `plugins/UltimateDonutSmp2/` folder, and copy its contents into `plugins/UltimateJelteSMP/` before starting this build. Keep the backup until the new build has been tested.

## Build
Requires Java 21 and Maven. Run `mvn clean package` from this project directory. The output jar is named `UltimateJelteSMP-1.1.jar`.

The build was not compiled in this environment because Maven is not installed. The plugin descriptor was parsed successfully and its main-class path was checked against the source tree.
