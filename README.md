# Smart Block Placement for Horizon

Hold the use key to place clean lines of blocks, without stray blocks towards you.

This is an unofficial port of the Fabric mod **[Smart Block Placement](https://modrinth.com/mod/smartblockplacement)** by **Enderium** to [Horizon](https://playhorizon.dev), the Rust rewrite of Minecraft: Java Edition. The idea, the design and the original code are theirs. They don't make, endorse or support this port, so please report problems with it [here](https://github.com/ItsTheLemon/horizon-smart-block-placement/issues) and not to them.

| The original mod | |
| --- | --- |
| Download (Fabric) | <https://modrinth.com/mod/smartblockplacement> |
| Source code | <https://github.com/Ender-Fake/SmartBlockPlacement> |

![A line placed with one hold](screenshots/wall.jpg)

> **Multiplayer:** Placement helpers can be against a server's rules or set off its anticheat. Check the rules first. It is off until you turn it on.

## What it does

- **Hold and sweep.** Hold the use key and move your view: blocks go down one after another along the line you started.
- **No accidents.** It keeps you from stacking blocks towards yourself by mistake.
- **Set the delay** between blocks, or use it in Creative only.

## How to use it

**Turn it on first**: **Options > Mods > Smart Block Placement > Config**, then *Smart Placement*.

## Screenshots

All taken in game with this port.

| ![Before placing](screenshots/start.jpg) |
| --- |
| Before placing |
| ![The settings screen](screenshots/config.jpg) |
| The settings screen |

## Good to know

- The original starts turned on. This port starts turned off, because some servers don't allow it.
- *Usage Delay* goes back to 4 ticks at each start, as in the original.

## Install

You need **Horizon Nightly 2026-12-24 (`ee172b7`) for Minecraft 26.4.1**. The mod hooks into the game's own code, so each release works on the exact Horizon build it names.

1. Download `smartblockplacement-2.1.0.hmod` from the [latest release](https://github.com/ItsTheLemon/horizon-smart-block-placement/releases/latest).
2. Put it in the `horizon-native-mods` folder of your instance and turn it on in the Horizon launcher.
3. Start the game. The launcher builds the mod and asks you to allow native code. Native mods run with your user rights, so only allow ones you trust. All the source is here to read.

To build it from this folder: `horizon-launcher native-build path/to/horizon-smart-block-placement`

## Credits and licence

- **Smart Block Placement** by Enderium, MIT. 
- **Cloth Config** by shedaniel ([LGPL-3.0](https://github.com/shedaniel/cloth-config)), ported along with it.
- Horizon port by [ItsTheLemon](https://github.com/ItsTheLemon), written with the help of AI (Claude).

This port is released under **MIT**, the original's licence: [LICENSE](LICENSE). Bundled libraries keep their own: [LICENSE-cloth](LICENSE-cloth). The icon is cut from a screenshot of this port and isn't the original's logo.

Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.
