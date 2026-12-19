<p align="center"><a href="https://lowdy.app"><img src="images/banner.png" alt="Lowdy: one launcher for every Minecraft you play" width="100%"></a></p>

# Lowdy Launcher

A free Windows launcher for Minecraft: Java Edition. Each version you play keeps its own worlds, mods and settings.

> **Lowdy was coded by Claude, Anthropic's AI. I take no credit for it.**

### [Download Setup for Windows](https://github.com/IAmDrCat/Lowdy-launcher/releases/latest/download/lowdy-launcher-setup.exe)

For 64-bit Windows 10 and 11. Prefer no Setup? [Get the zip](https://github.com/IAmDrCat/Lowdy-launcher/releases/latest/download/lowdy-launcher-windows.zip). [All versions](https://github.com/IAmDrCat/Lowdy-launcher/releases) | [What's new](CHANGELOG.md) | [Website](https://lowdy.app) | [Help](https://lowdy.app/help.html)

## Install

1. Open `lowdy-launcher-setup.exe`.
2. If Windows says it protected your PC, choose **More info**, then **Run anyway**. Windows does this with programs it hasn't seen much. Only continue if your download came from here or from [lowdy.app](https://lowdy.app). If it says **Smart App Control blocked an app**, see [this guide](https://lowdy-launcher.lowdy.app/help.html#smart-app-control).
3. Choose **Install**. Lowdy goes in the Start menu, and Setup can add a desktop shortcut too. No administrator is needed.

With the zip instead: drag `lowdy-launcher.exe` out of it, open it, and choose **Install** when Lowdy asks.

After that, Lowdy keeps itself up to date.

## What it does

**Games**
- Every version in Mojang's list, with the right Java for each
- Fabric, Quilt, NeoForge and Forge
- Mods, resource packs, shaders and modpacks from Modrinth and CurseForge, showing only what fits your version, plus default packs and shaders that every new instance gets
- World backups, screenshots, and a plain explanation when the game crashes

**Servers**
- Vanilla, Paper, Fabric, Quilt, NeoForge and Forge, or a whole server modpack
- Console, player lists, plugins, and backups while people play
- Only lets in players you invited, until you change that

**Accounts**
- Several Microsoft accounts, and a different one for any instance
- Play on several accounts at once, each in its own game window
- Skins, capes and player names, with a figure to try skins on

**Moving in**
- Copies instances from Prism Launcher, MultiMC, ATLauncher, CurseForge and the Minecraft Launcher
- Opens and exports modpack files

| A server for your friends | Try a skin on first |
|---|---|
| ![A running server with its console and two players](images/app-server.webp) | ![The skin window with a figure in a green shirt](images/app-skin.webp) |

## Questions

**Do I need to own Minecraft?** For the full game, yes. The demo works without signing in, on Minecraft 1.6 and later.

**Does Lowdy see my password?** No. You sign in on Microsoft's own page. [What Lowdy stores and connects to](https://lowdy.app/privacy.html)

**Why does CurseForge ask for a key?** CurseForge only answers programs that have a key. It's free, and Lowdy [shows you how to get it](https://lowdy.app/help.html#curseforge). Modrinth works without one.

**How do I check my download?** The [list of changes](CHANGELOG.md) has the SHA-256 of the newest Setup and zip. In PowerShell, run `Get-FileHash lowdy-launcher-setup.exe` and compare.

**Something is broken?** [Tell us here](https://github.com/IAmDrCat/Lowdy-launcher/issues/new/choose).

## About the files here

Downloads for every version are in [Releases](https://github.com/IAmDrCat/Lowdy-launcher/releases). `latest.json` and the one zip it names stay here because installed copies of Lowdy look for updates in this folder. The source code isn't in this repository.

Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft. Not an Anthropic product either.
