# Ashen Realms – test builds

Ashen Realms is an original fantasy open-world RPG in the making, built with Unreal Engine 5: tab-target combat, classes with skills and talents, quests, gathering and a world full of creatures and camps.
It is an early pre-alpha. Play alone, or join the test server from the game's own world list when a test session is on.
This page holds only the test builds; there is no source code here.

## Download

**[Download AshenRealmsLauncher.exe](https://github.com/Mjulkku23/ashenrealms-releases/releases/latest/download/AshenRealmsLauncher.exe)**

You do **not** need a GitHub account. The launcher downloads and updates the game for you.

## Install (once)

1. Download the launcher with the link above. If your browser warns about the file, choose *Keep*.
2. Start it. Windows may show a blue window, "Windows protected your PC", because the launcher is new and is not signed with a paid certificate. Click **More info**, then **Run anyway**.
3. Pick an install folder (the default is `C:\Games\AshenRealms`; no administrator rights needed) and press **Install**. If the download stops (you close the launcher or the network drops), start it again: it continues where it left off.
4. Press **Play**.

## What you need

- Windows 11 (64-bit); Windows 10 may work but is untested
- A DirectX 12 graphics card (8 GB of video memory or more recommended)
- About 25 GB of free disk space
- An internet connection for the install and for updates

## Updates

When the launcher's button says **Update**, press it. Only the parts of the game that changed are downloaded, not the whole game again, and every file is checked before it replaces the old one. Your hero and settings (in the game folder, `AshenRealms\Saved`) are never touched by an update.
The launcher itself does not update itself yet: if a newer launcher exists, it shows a download link (use the link above).
**Verify files** checks the installed game and repairs anything missing or damaged.

## The test server

The test server runs on the developer's own PC and is up **only during announced test sessions**. When it is down, the game's *Open Worlds* list (main menu) shows it as offline; single player always works. Everybody in a session must run the same version as the host, so update before you join.
When you join a server, its host can see your IP address, as in any player-hosted game.

## Safety and privacy

The launcher talks only to GitHub's release servers over HTTPS, checks every downloaded file with SHA-256, needs no account and has no tracking. It writes only inside the install folder and its own settings folder (`%APPDATA%\AshenRealmsLauncher`), and it never touches the `Saved` folder.
To uninstall, delete the install folder (and the settings folder above).

## Help and feedback

A short guide in Finnish ([TESTAAJAN_OHJE.txt](https://github.com/Mjulkku23/ashenrealms-releases/releases/latest/download/TESTAAJAN_OHJE.txt)) is attached to every release.
Something wrong? Press **Verify files**, then tell whoever invited you what you did just before it went wrong, with a screenshot. Useful files: `AshenRealms\Saved\Logs\AshenRealms.log` and `.launcher\launcher.log` in the install folder.

*Pre-alpha: expect bugs, missing features and balance changes. Please do not redistribute the game files.*

Portions of this software are copyright © The FreeType Project (http://www.freetype.org). All rights reserved.
