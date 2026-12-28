# AdventureCraft

A vanilla datapack for building adventure map logic **in-game** with visual nodes and cables. Place triggers and actions, wire them together and test them without writing commands.

**Minecraft:** Java Edition 1.21.11 · **Mods required:** none

> The in-game menus and messages are in **German**.

## Features

- **Triggers:** area zones, block touch, right-click, redstone and memory triggers
- **Logic:** relay, delay, timer and inverter nodes, inverted signals, one-time relays
- **Story:** dialogs with answer choices, configurable text box, mannequin NPCs, camera sequences
- **Actions:** messages, commands, teleport, sounds, mob spawning, item giving
- **Block storage:** save a selected area and load it again later
- **Editor:** move, test and delete nodes through in-game menus

## Installation

1. Back up your world.
2. Download the datapack ZIP and put it into `<your world>/datapacks/`.
3. Remove older AdventureCraft ZIPs (including `adventure_nodes`).
4. Leave the world and join it again. `/reload` alone may not be enough.
5. Run `/function ac:setup` (cheats must be enabled).

You receive the **Node Cursor** (a carrot on a stick) and the main menu opens. Editing requires **Creative mode**.

## Controls

| Input with the Node Cursor | Result |
| --- | --- |
| Right-click into the air | Open the main menu |
| Right-click a node | Open the node's menu |
| Sneak + right-click two blocks | Set corner A and corner B of a selection |
| Sneak + right-click into the air | Undo the last corner |

## Quick start

1. Sneak + right-click corner A, then corner B.
2. In the window that appears, choose **Zonen-Block erstellen** (create zone block).
3. Open the main menu and place a **Trigger** node and an action node, for example **Nachricht** (message).
4. Wire them: **Zone → Trigger → Action**. Click a node, choose **⚡ Kabel ziehen** (draw cable), then click the target.
5. Enter the message with **Wert eingeben** (enter value) and walk into the zone.

## Menu glossary

| German | English |
| --- | --- |
| Verschieben | Move |
| Löschen | Delete |
| Test: an / aus | Test: on / off |
| Ausgänge trennen | Disconnect outputs |
| Signal invertieren | Invert signal |
| Verzögerung | Delay |
| Befehl | Command |
| Blockspeicher | Block storage |
| Alles zurücksetzen | Reset everything |

## License

No license has been chosen yet.
