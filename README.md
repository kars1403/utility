# Client Utility v0.1

A lightweight Roblox client utility built with Lua/Luau, featuring flight, teleportation, player following, noclip, coordinate tools, and a customizable pastel-mint interface.

## Features

- **Unified interface:** Dark pastel-mint UI with draggable panels, TweenService animations, and toast notifications.
- **Fly:** Toggle flight and adjust movement speed; use the vertical controls to ascend or descend.
- **Teleport V1 / V2:** Teleport to configurable saved waypoints.
- **Teleport to Mouse:** Move to the position targeted by the mouse.
- **Teleport Back:** Return to the previous saved position.
- **Follow Player:** Follow the nearest player in view, with an adjustable follow distance.
- **Noclip:** Toggle collision bypass; the script restores saved collision states when disabled and handles character respawns.
- **Coordinate tools:** View live X/Y/Z coordinates, copy them to the clipboard, or enter coordinates manually and use GO.
- **Status HUD:** Displays active states such as FLY, NOCLIP, FOLLOW, and SPEED.
- **Master toggle:** Hide or show the utility interface and controls.

## Keybinds

| Action | Key |
|---|---|
| Toggle Fly | `R` |
| Teleport V1 / V2 | `V` |
| Teleport to Mouse | `C` |
| Teleport Back | `B` |
| Toggle Follow Player | `E` |
| Toggle Noclip | `T` |
| Master Toggle | `X` |
| Decrease / Increase Speed | `[` / `]` |
| Decrease / Increase Follow Distance | `-` / `=` |
| Coordinate Panel | `Right Ctrl` |
| Cycle Menu → Status → Hidden | `Right Shift` |

The V1 and V2 waypoint positions can be customized using the **Set V1** and **Set V2** controls in the interface.

## Installation

Run the following loader in a compatible Roblox Luau environment:

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/kars1403/utility/refs/heads/main/v0.1"))()
```

Raw script: [v0.1](https://raw.githubusercontent.com/kars1403/utility/refs/heads/main/v0.1)

## Key System

This release uses a free 24-hour key system with Linkvertise checkpoints and HWID locking.

Get a key: https://ads.pandauth.com/getkey/vipputility

## Compatibility

The script has been tested in the **Xeno executor**. Compatibility with other environments is not guaranteed.

## Support and Bug Reports

Please report bugs or submit suggestions through [GitHub Issues](https://github.com/kars1403/utility/issues).

When reporting an issue, include a clear description of the problem and the steps needed to reproduce it.

## Release Notes

**v0.1** is the initial release. It is developed by a solo developer, so some bugs or unfinished details may remain. Feedback and reproducible bug reports are welcome.

## License

No license has been specified. All rights are reserved by the repository owner unless a license is added.
