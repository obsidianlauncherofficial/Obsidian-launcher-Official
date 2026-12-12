<p align="center">
  <img src="assets/obsidian-banner.png" alt="Obsidian" width="560">
</p>

<p align="center">
  A Minecraft launcher and Fabric client for Windows, built for performance, a clean HUD and an in-game mod browser.
</p>

<p align="center">
  <a href="https://github.com/obsidianlauncherofficial/obsidian-launcher-official/raw/main/download/Obsidian-Launcher-Setup-0.9.20.exe"><b>Download Obsidian Launcher 0.9.20</b></a>
  ·
  <a href="https://obsidian-launcher-4daa1f.netlify.app/">Website</a>
  ·
  <a href="https://discord.gg/4YyJpsBb3A">Discord</a>
</p>

---

## Download and install

1. Download **[Obsidian-Launcher-Setup-0.9.20.exe](https://github.com/obsidianlauncherofficial/obsidian-launcher-official/raw/main/download/Obsidian-Launcher-Setup-0.9.20.exe)** (100 MB) from the [latest release](https://github.com/obsidianlauncherofficial/obsidian-launcher-official/releases/latest). Installing over an older version keeps your instances, settings and accounts.
2. Run it. It installs for your Windows user only and doesn't need administrator rights.
3. Windows SmartScreen may warn you because the app isn't code-signed yet. Choose **More info → Run anyway**.

SHA-256: `886906d6ec755af094c1aa69332e52f3eb0534c0de2a1a98af9eff0753156bca`

Older versions are on the [releases page](https://github.com/obsidianlauncherofficial/obsidian-launcher-official/releases).

**Requirements:** Windows 10 or 11 (64-bit) and a Microsoft account that owns Minecraft: Java Edition (Xbox Game Pass for PC counts). Java is downloaded automatically from Mojang.

## Signing in

Click **Add Microsoft account**. Microsoft's own sign-in page opens in your browser. You sign in there, and the browser sends you back to the launcher.

- Your password never reaches the launcher.
- Sign-in uses Microsoft's recommended flow for desktop apps (OAuth 2.0 with PKCE), then Xbox Live and Minecraft's own services, which also check that your account owns the game.
- Tokens are stored on your PC, encrypted with Windows' own data protection, and masked in every log.
- You can add several accounts and pick one per instance.

You can browse and set up instances without signing in. Playing needs a signed-in account that owns Minecraft.

## The launcher

- **Instances:** create Fabric or vanilla instances, start from a Modrinth modpack (`.mrpack`), or import another launcher's folder. Minecraft, Fabric, libraries and Java are downloaded and checked for you.
- **Skins & Obsidian cosmetics:** change your skin and Minecraft cape with a 3D preview, and wear Obsidian capes, hats and back items. Obsidian players see your Obsidian cape in game, with the Obsidian logo next to your name.
- **Discover:** mods, shaders, resource packs and modpacks from Modrinth, filtered to your instance's version, with dependencies handled. Back and forward (mouse side buttons or Alt+←/→) return you to exactly where you were.
- **Performance stack:** Obsidian instances come with a set of well-known performance mods (Sodium, Lithium, FerriteCore and others). Obsidian never lowers your graphics settings to get more FPS.
- **World Hosting**, in two modes:
  - **LAN:** host one of your singleplayer worlds for people on your network. A safety copy is made first, and the world itself is never converted or moved. On Minecraft 26.3 worlds, Bedrock players on phones, tablets and Windows can join too, through a local server with Geyser and Floodgate (Xbox sign-in). PlayStation, Xbox and Switch can't see LAN worlds through Geyser yet; the launcher checks each session and says so.
  - **Dedicated server:** a Paper server on your PC, downloaded from PaperMC and checked. You get a console, players, backups, network checks and settings. Bedrock crossplay is available on 26.3.
  - **Shared Hosting:** trusted friends can host the same server from their own PCs, one at a time, while you're offline. The world goes directly from PC to PC over an encrypted connection and is checked file by file; it isn't uploaded anywhere.
- **Servers:** favourite servers with live player counts and ping, and one-click join.
- **Live console and crash help:** the game's log, live and afterwards. When Minecraft crashes or won't start, the launcher explains the likely cause and offers fixes. You confirm every fix first, and nothing is deleted.
- **Mod updates:** check installed mods against Modrinth and update the ones you choose.
- **Gallery and statistics:** screenshots from every instance and your real playtime.
- **Discord Rich Presence,** with a switch for every detail it shares.

## Obsidian Client

A Fabric mod for **Minecraft 26.1, 26.1.1, 26.1.2, 26.2 and 26.3** that the launcher adds to your instances. You can switch it off per instance. Open it in game with **Right Shift**.

- **51 modules** in categories (HUD, Visuals, PvP, Quality of Life and more), each with its own settings: FPS counter, average FPS, ping, coordinates, direction, clock, keystrokes, armour, potion effects, CPS, combo counter, custom crosshair, zoom and more.
- **HUD editor:** drag and scale every HUD element.
- **Obsidian main menu and game menu,** with a switch back to the vanilla menu.
- **Mods & Content in game:** browse Modrinth without leaving Minecraft. Resource packs and data packs apply without a restart. Regular Fabric mods are downloaded and checked right away and turned on with a quick restart that brings you back to the same world or server.
- Some modules (coordinates, biome) hide themselves on servers that ask clients to show less debug information.

Your Minecraft settings are never changed by the client.

## Obsidian Core

An optimisation mod for Minecraft 26.1 – 26.3 with Fabric. It works inside Obsidian and in any other Fabric launcher.

## Status

Obsidian is in **beta**. Things can still break between versions; please report problems in [Issues](https://github.com/obsidianlauncherofficial/Obsidian-launcher-Official/issues) or on [Discord](https://discord.gg/4YyJpsBb3A). When you share a log, use the console's **Export → for sharing** option, which removes tokens, player names and server addresses.

## Disclaimer

NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.
Minecraft is a trademark of Mojang AB. Obsidian doesn't include or redistribute any Minecraft game files: they are downloaded from Mojang's servers on your PC.
