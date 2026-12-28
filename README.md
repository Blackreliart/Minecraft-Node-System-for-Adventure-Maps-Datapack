<div align="center">

![AdventureCraft Banner](assets/banner.png)

# AdventureCraft

**A vanilla datapack for building adventure map logic in-game with visual nodes and cables.**  
Place triggers and actions, wire them together, and test them directly in your world — no commands required.

![Minecraft Version](https://img.shields.io/badge/Minecraft-1.21.11-62B47A?style=flat-square)
![Edition](https://img.shields.io/badge/Edition-Java-E76F00?style=flat-square)
![Mods](https://img.shields.io/badge/Mods-None%20Required-4A90E2?style=flat-square)
![In-Game Language](https://img.shields.io/badge/In--Game%20UI-German-lightgrey?style=flat-square)
![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=flat-square)

</div>

> **Note:** All in-game menus and messages are currently in **German**. A quick translation glossary is included below.

---

## ✨ Features

* **Triggers:** Area zones, block touch, right-click, redstone, and memory triggers.
* **Logic:** Relay, delay, timer, and inverter nodes, plus inverted signals and one-time relays.
* **Storytelling:** Dialogs with answer choices, configurable text boxes, mannequin NPCs, and camera sequences.
* **Actions:** Messages, commands, teleportation, sounds, mob spawning, and item giving.
* **Block Storage:** Save a selected area and load it again later.
* **In-Game Editor:** Move, test, wire, and delete nodes directly through interactive menus.

![AdventureCraft In-Game Editor Overview](assets/editor-overview.png)
*Overview of placed nodes and visual cables inside a Minecraft world.*

---

## 📦 Installation

1. **Back up your world** before installing.
2. Download the datapack ZIP and place it in `<your-world>/datapacks/`.
3. Remove any older AdventureCraft ZIP files (including `adventure_nodes`).
4. **Leave the world and rejoin** (`/reload` alone may not be sufficient).
5. Run `/function ac:setup` (cheats must be enabled).

You will receive the **Node Cursor** (a carrot on a stick) and the main menu will open automatically.

> **Requirement:** Editing requires **Creative mode**.

---

## 🎮 Controls

Use the **Node Cursor** to interact with the editor:

| Input | Result |
| :--- | :--- |
| **Right-click in the air** | Open the main menu |
| **Right-click a node** | Open the node's menu |
| **Sneak + right-click two blocks** | Set Corner A and Corner B of a selection |
| **Sneak + right-click in the air** | Undo the last selected corner |

---

## 🚀 Quick Start

1. **Select a zone:** Sneak + right-click **Corner A**, then **Corner B**.
2. **Create the zone block:** In the popup window, select **Zonen-Block erstellen** *(create zone block)*.
3. **Place nodes:** Open the main menu and place a **Trigger** node along with an **Action** node (e.g., **Nachricht** / *message*).
4. **Wire them together:** `Zone → Trigger → Action`. Right-click a node, choose **⚡ Kabel ziehen** *(draw cable)*, and click the target node.
5. **Configure & test:** Set the message via **Wert eingeben** *(enter value)*, then walk into the zone to trigger it.

![Wiring Example](assets/wiring-example.png)
*Example setup connecting a zone block to a trigger and a message action.*

---

## 📖 Menu Glossary

Quick reference for the German in-game UI:

| German | English |
| :--- | :--- |
| **Verschieben** | Move |
| **Löschen** | Delete |
| **Test: an / aus** | Test: on / off |
| **Ausgänge trennen** | Disconnect outputs |
| **Signal invertieren** | Invert signal |
| **Verzögerung** | Delay |
| **Befehl** | Command |
| **Blockspeicher** | Block storage |
| **Alles zurücksetzen** | Reset everything |

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](./LICENSE) file for full details.

* **AI Training & Generation:** This code may be used for AI training without restriction. The code itself was generated with **Claude**.
* **Modifications & Reuploads:** Bugs, logic, and other parts are free to modify using AI or other tools, and may be re-uploaded independently.
* **Attribution Required:** Under the MIT License, you must retain the original copyright notice and link to the original creator: [Original Creator Name](https://github.com/Blackreliart).
