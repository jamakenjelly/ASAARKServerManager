# ASAARKServerManager

A Windows server manager for **ARK: Survival Ascended** dedicated servers: profiles, settings, mods, backups, automatic
updates with a shutdown countdown, rollback to an older build, RCON, AsaApi support, a web dashboard and more.

## Download

Get the newest `ASAARKServerManager-Setup-Release.exe` from the
[Releases](https://github.com/jamakenjelly/ASAARKServerManager/releases/latest) page and run it. It asks for an install folder and makes
the shortcuts. Start the manager as administrator (the shortcut does this).

The manager runs on .NET 8. It is included in the download and in the upgrade (about 68 MB), so there is nothing else to install.

The manager checks this page for a newer version by itself and offers an upgrade button when there is one.

## Recent changes

- **Server window icons:** each server's own window shows ASE (square) or ASA (round), green for PVE and orange for PVP, so the servers can be told apart on the taskbar.
- **Profile edits stay until you save:** change settings in one profile, look at other profiles, come back and the changes are still there. They are written when you click Save or start the server.
- **Custom maps:** maps added with + Map stay in the map list for every profile, and each map is listed once.
- **More maps:** Bjarnheim (needs mod 1376189), Dragontopia and Svartalfheim (needs mod 962796). Picking a map that needs a mod fills in Active Map Mod when it is empty.
- **AsaApi cache watch** (Global Settings tick): if AsaApi cannot get its cache, AsaApi and the ASA Api Utils and MX-E Ark Shop UI mods are switched off for that server, one Discord message is posted and the server restarts without the API. At the next restart they are switched back on; if the cache then downloads, a success message is posted.

## Screenshots

**The manager** - all server profiles as tabs, Task Status for Auto Backup / Auto Update (PVE and PVP), Server Monitor, a Check for manager updates button, Default and Light themes.

![The manager](docs/screenshots/manager-main.png)

**AsaApi** - install or update the API, clear its cache, choose the loader exe or Version.dll, plugins and plugin config sync.

![ArkApi Plugins](docs/screenshots/arkapi-plugins.png)

**Web dashboard** - status, players, CPU and RAM of every server in a browser; Start / Stop / Restart / Update, Save World, Message and Players.

![Web dashboard](docs/screenshots/web-dashboard.png)

Set up in Global Settings: port, a login for each admin and an optional Discord login.

![Web dashboard settings](docs/screenshots/web-dashboard-settings.png)

**Player profile backup** - each player profile is saved when a player connects and again when they disconnect; restore or delete a backup from the list.

![Player profile backup](docs/screenshots/player-profile-backup.png)

## Notes

- Your settings, server profiles and servers stay in your own data folder and are not touched by an install or an upgrade.
- Rolling back to an older server build needs a Steam account that owns ASA (typed into the manager, never stored in the download).
- Not an official Studio Wildcard product. ARK: Survival Ascended must be obtained separately.

## Credits

This manager is built on the open-source ARK Server Manager project by its original authors and contributors:
https://github.com/Bletch1971/ServerManagers - thank you.
