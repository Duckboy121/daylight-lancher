# Daylight

A Minecraft launcher and client by Straw: instance management, Microsoft sign-in, Modrinth
browsing, and a built-in client with its own title screen, modules and in-game mod manager.

**[Download the latest release](https://github.com/Duckboy121/daylight-lancher/releases/latest)** ·
[Discord](https://discord.gg/rFpKKBnXvw) · [Report a problem](https://github.com/Duckboy121/daylight-lancher/issues)

## What's new in 4.1.5

### New title screen (Minecraft 1.21.11)
- A painted background of two Minecraft scenes (a harbour town and floating sky islands)
  that slowly pan, zoom and cross-fade. Light on top follows the real time of day: dawn,
  daytime, sunset or night.
- The menu runs down the left under the Daylight wordmark: Singleplayer, Multiplayer,
  Modules, Quick Swap, Settings and Quit. Your 3D player model stands on the right.
- A "continue" card jumps straight back into your last world or server, with its icon,
  player count and ping.
- **Account switcher:** click your name in the top right to switch between your launcher
  accounts without restarting the game.
- Don't like it? The **Custom menu** switch brings back the normal Minecraft title screen.

### Smooth look
- Smooth DM Sans text rendered at your real screen resolution, so it stays crisp at any GUI scale.
- Anti-aliased rounded panels and switches, vector icons, and a real Minecraft item
  picture for every module.

### Reworked click GUI
- Category sidebar, module cards with switches and key chips, Edit HUD, accent colours
  and search. Open it with **Right Shift**.

### Quick Swap: your mods, in game
Press **H** in game (or pick Quick Swap on the title screen).
- Switch mods on and off while you play. On Fabric instances most mods switch instantly.
- **Add mods from Modrinth in game.** Daylight loads most new mods straight into the
  running game: code, mixins, key binds, textures and language files.
- **Right-click any mod in the store for its full Modrinth page in game:** description
  with pictures, gallery, versions, changelog, links and compatibility.
- **Some mods need a restart to load.** Mods that add blocks, items or world generation,
  or that replace core Minecraft code (for example Sodium or Lithium), can't load live.
  Daylight tells you clearly ("Restart Minecraft to load it") and saves the change.
  **Daylight never closes or restarts your game itself:** restart it when you're ready
  and the mod is there.

Live switching and live adding are Daylight's own code. No code from other mods is included.

Full notes: see `WHATS-NEW-4.1.5.txt` in the release.

## Download and install

### Windows
1. Download `Daylight-Setup-4.1.5.exe` from
   [Releases](https://github.com/Duckboy121/daylight-lancher/releases/latest).
2. Run it. It installs over an existing Daylight and keeps your instances. Back up
   important worlds first, just in case.
3. The installer isn't code-signed yet, so Windows SmartScreen may warn you once: choose
   **More info → Run anyway**.

Windows installs of Daylight check this repository for updates and offer to install them.

### Linux (x64)
Download `Daylight-4.1.5-linux-x64.tar.gz`, extract it, then in a terminal inside the folder:

```bash
chmod +x daylight
./daylight
```

This portable build is for Intel/AMD 64-bit Linux, not ARM. Linux updates are manual.

### Check your download
Each release includes `SHA256SUMS.txt`. On Windows (PowerShell):

```powershell
Get-FileHash .\Daylight-Setup-4.1.5.exe -Algorithm SHA256
```

On Linux: `sha256sum -c SHA256SUMS.txt`

## Supported versions

- **Minecraft 1.21.11:** the full built-in Daylight client (new title screen, click GUI,
  Quick Swap, live mod switching and adding, account switcher).
- **Other versions (1.18 to 26.x):** the Daylight mod with modules and HUD editing
  (Right Shift). These still use the older menus.

## Privacy and safety

- Sign-in uses Microsoft's own login. Daylight never sees your password.
- Account tokens stay in the launcher. The game asks the launcher for them over a local,
  per-session channel that only works on your own PC.
- Never post account tokens, session secrets or log files with private details in issues.

## Reporting problems

Open an [issue](https://github.com/Duckboy121/daylight-lancher/issues) with your OS,
Minecraft version, loader and the relevant part of the logs (in the instance's `logs`
folder). Remove anything private first.
