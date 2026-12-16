# Cosmos — Repository Archive

Historical archive preserving `Cosmos` alongside the community forks maintained during the Gopro336 era.

> **Note:** The default `main` branch contains a clean single-commit snapshot of **`v2`** (`4wl/cosmos`), representing the latest fork state preserved from the Gopro336 era. While the official **`fork-base`** (`momentumdevelopment/cosmos`) continued receiving updates later on and holds newer upstream commits, the intermediate forks (`v1` and `v2`) are archived here to preserve the exact progression and snapshots that served as active updates during that period. All branches preserve their full, unaltered commit histories.

---

## Repository Timeline

* **Base — [`fork-base`](../../tree/fork-base)** · *Official Upstream Base (`momentumdevelopment` — Newer Upstream State)*
  │ Official upstream repository from which the forks originated (contains newer commits upstream beyond the Gopro336-era forks).
  │
* **Version 1 — [`v1`](../../tree/v1)** · *Revision 01 (`HausemasterIssue`)*
  │ Earliest preserved community fork from that period.
  │
* **Version 2 — [`v2`](../../tree/v2)** · *Revision 02 (`4wl` — Current `main`)*
  Latest preserved community fork from the Gopro336 era, mirrored as the clean snapshot on `main`.

![minecraft](https://img.shields.io/badge/Minecraft-1.12.2-blue.svg)
![GitHub All Releases](https://img.shields.io/badge/Downloads-20k-purple)
![minecraft](https://img.shields.io/badge/Key--bind-Right--shift-brightgreen)
![minecraft](https://img.shields.io/badge/Client--Prefix-*-blueviolet)
![logo](https://github.com/momentumdevelopment/cosmos/blob/main/src/main/resources/assets/cosmos/textures/imgs/logotransparent.png)

Cosmos is a free, open-source, Minecraft 1.12.2 Forge PvP Client aimed at the anarchy community.

## ClickGUI:
![clickgui](https://cdn.discordapp.com/attachments/869399835151835159/910633520223899718/unknown.png)

## Usage:
- Download the .jar file from [releases](https://github.com/momentumdevelopment/cosmos/releases/)
- Put the .jar in your mods folder by pressing `Windows + R` and typing in `%appdata%` open the `.minecraft/mods` folder.
- Press `RSHIFT` to open the ClickGUI
- The prefix is `*`

## Setting up:
- Run `gradlew setupDecompWorkspace` in terminal.
- Refresh Gradle.

## Debugging:
- Run `gradlew genIntelliJRuns` in terminal and then launch as Minecraft Client.

## Building:
- Run `gradlew build` in terminal and you will find your built jar in build/libs.
- Note: Building directly from the main branch might produce a build that is not functional or bugged, this is due to the fact that the developers use this branch when adding, modifying, or testing features, for the best experience either build from tags of previous releases or download the jar file from the releases tab.

## Licensing:
This project is under the [GPL-3.0 license](https://www.gnu.org/licenses/gpl-3.0.en.html) meaning that you **must** disclose the source code of the project you are adding our code into. The project you are working on must also be under the GPL-3.0 license. We all like open source, but give credit where credit is due.
