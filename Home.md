# Welcome to the BotArmy Mod Wiki!

<img width="1920" alt="BotArmy-gitbanner" src="https://github.com/user-attachments/assets/82215779-4ee5-4597-8949-973e609086a6" />

Welcome to the official documentation for **BotArmy**!

BotArmy allows you to summon and command an army of PvP-capable player bots to defend your base, patrol your world, or hunt down enemy players.

Unlike ordinary Minecraft mobs, BotArmy uses Carpet's fake-player system to create simulated players. Its bots are equipped with different PvP combat strategies, configurable equipment, and AI behaviours designed around modern Minecraft combat.

---

## 📥 Installation & Requirements

<details>
<summary><strong>Current version: Minecraft 26.3 (Fabric)</strong></summary>

BotArmy **v2.2.0** targets Minecraft 26.3.

### Requirements

- **Minecraft:** 26.3
- **Java:** 25
- **Fabric Loader:** 0.19.5
- **Fabric API:** 0.169.0+26.3
- **Carpet Mod:** 26.3+v261008
- **Cloth Config API:** 26.3.161
- **ModMenu:** 21.0.3

Downloads:

- [[Fabric Loader](https://fabricmc.net/)](https://fabricmc.net/)
- [[Fabric API](https://modrinth.com/mod/fabric-api)](https://modrinth.com/mod/fabric-api)
- [[Carpet Mod](https://modrinth.com/mod/carpet)](https://modrinth.com/mod/carpet)
- [[Cloth Config API](https://modrinth.com/mod/cloth-config)](https://modrinth.com/mod/cloth-config)
- [[ModMenu](https://modrinth.com/mod/modmenu)](https://modrinth.com/mod/modmenu)

**Important:** Carpet Mod is required. BotArmy uses Carpet's fake-player backend to spawn and manage its bots.

### Installation steps

1. Install Fabric Loader for Minecraft 26.3.
2. Install Java 25.
3. Download the Minecraft 26.3-compatible versions of all required dependencies.
4. Download the BotArmy v2.2.0 JAR.
5. Place BotArmy and its dependencies in your Minecraft `mods` folder.
6. Launch the game or server.

</details>

<details>
<summary><strong>Previous version: Minecraft 26.2 (BotArmy v2.1.0)</strong></summary>

BotArmy v2.1.0 targets Minecraft 26.2. Use the compatible dependency versions for that release rather than the 26.3 versions listed above.

Do not mix JARs or dependencies from different Minecraft versions.

</details>

---

## ⚔️ Bot Classes

BotArmy currently includes seven combat classes. Each class has its own equipment and combat strategy.

### Standard classes

- **Classic:** Basic melee combat behaviour.
- **Sword:** Focuses on sword combat, closing distance, strafing, and landing attacks.
- **Axe:** Specializes in axe combat and shield-disabling pressure.

### Advanced classes

- **Crystal:** Uses End Crystals and Obsidian to execute crystal PvP combos.
- **Minecart:** Uses TNT Minecarts and rail placement for explosive attacks.
- **Ground Mace:** Uses Wind Charges to gain height and perform falling Mace attacks.
- **Elytra Mace:** Uses an Elytra and Firework Rockets to approach targets from the air before executing Mace attacks.

---

## 🎮 Difficulty System

BotArmy provides six difficulty presets:

| Difficulty | Description |
|---|---|
| **Noob** | Classic bots with basic, unenchanted gear. |
| **Easy** | A mixture of Classic and Sword bots with lighter enchantment levels. |
| **Medium** | Classic, Sword, and Axe bots with stronger gear and a Netherite leader. |
| **Hard** | Sword and Axe bots supported by Ground Mace and Minecart specialists. |
| **Anubis** | A highly equipped army with Ground Mace, Minecart, and Elytra Mace specialists. |
| **Custom** | Configure equipment, enchantments, and bot-class composition yourself. |

See the [[Difficulty Scaling](https://github.com/satyak2003/BotArmy/wiki/Home/Difficulty-Scaling)](Difficulty-Scaling) page for the complete breakdown.

---

## 🧠 Army Control & Combat

You can control your army using the `/army` command system.

Features include:

- **Combat targeting:** Command your army to attack one or multiple players.
- **Multi-target combat:** Split your army into balanced groups to engage up to five different players.
- **Army formations:** Arrange bots into Line, Square, Filled Square, Triangle, or Filled Triangle formations.
- **Targeted vision:** Direct all bots, selected classes, or selected groups to look at specific coordinates.
- **Patrol mode:** Let bots move around their local area without actively engaging targets.
- **Teleport and kill controls:** Manage individual bots or groups of bots.

See the [[Commands Reference](https://github.com/satyak2003/BotArmy/wiki/Home/List-of-all-the-%22-army%22-commands)](List-of-all-the-%22-army%22-commands) for command syntax and examples.

---

## 🛡️ Survival & Mobility

Bots have survival-oriented behaviours rather than blindly attacking until they die.

Current AI behaviours include:

- **Tactical retreat:** Bots can retreat to heal when their health becomes critically low.
- **Close-range retaliation:** A bot may interrupt its retreat when an enemy gets too close.
- **Ender Pearl escapes:** Bots can attempt to escape certain stuck situations.
- **Wind Charge mobility:** Bots can use Wind Charges to reach elevated targets.
- **Formation movement:** Bots use destination checks to reduce the chance of moving into unsafe positions.

---

## 🎒 Customization

BotArmy provides several ways to customize your army.

### Custom difficulty and classes

Use the ModMenu configuration screen to:

- Select the global difficulty.
- Customize armor and weapon materials.
- Configure enchantments.
- Enable Single Class Mode.
- Set individual class counts.
- Choose the default formation.
- Configure the totem supply for each bot class.

### Custom bot inventories

You can edit the default inventory layout for each class using:

`/army config inventory <botClass>`

The inventory editor provides access to the bot's equipment and inventory slots. Changes are saved as the class's custom loadout and used for subsequently spawned bots.

### Custom usernames

BotArmy supports user-defined bot usernames.

The username file is located at:

`config/godeyearmy/usernames.txt`

Add one Minecraft username per line. Custom names are prioritized, and built-in backup names are available when no custom names are configured. The mod checks for duplicate names when allocating names to spawned bots.

Use `/army names` commands to add, remove, list, or reload usernames without manually editing the file.

---

## 🧩 Configuration

Open the Minecraft Mods menu and select BotArmy to access its configuration screen.

The configuration includes:

- Global difficulty
- Custom equipment and enchantments
- PvP class selection and distribution
- Per-class totem counts
- Default army formation

Configuration is saved to the mod's configuration directory.

---

## 📚 Documentation

- [[Commands Reference](https://github.com/satyak2003/BotArmy/wiki/Home/List-of-all-the-%22-army%22-commands)](List-of-all-the-%22-army%22-commands)
- [[Difficulty Scaling](https://github.com/satyak2003/BotArmy/wiki/Home/Difficulty-Scaling)](Difficulty-Scaling)

For source code, issues, and updates, visit the [[BotArmy GitHub repository](https://github.com/satyak2003/BotArmy)](https://github.com/satyak2003/BotArmy).