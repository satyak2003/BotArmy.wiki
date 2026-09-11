# Welcome to the Bot Army Mod Wiki!
<img width="1920" alt="BotArmy-gitbanner" src="https://github.com/user-attachments/assets/82215779-4ee5-4597-8949-973e609086a6" />
(Don't worry why it says god eye army, it is because that is how I initially named the mod..anyways)

Welcome to the official documentation for the **Bot Army Mod**! This mod allows you to summon an elite army of PvP-capable bots to defend your base, patrol your world, or hunt down your enemies.

Unlike standard Minecraft mobs, these bots utilize advanced 1.9+ combat mechanics, dynamic pathfinding, and survival instincts to fight exactly like real players.

---

## 📥 Installation & Requirements

Because this mod utilizes advanced player-simulation logic, it requires a few dependencies to run properly on your server or single-player world.

### Requirements (Minecraft 26.2)

* <img width="23" height="23" alt="21025855" src="https://github.com/user-attachments/assets/76e05660-159e-41e1-91fd-597d8dc675ae" /> **Fabric Loader - https://fabricmc.net/** (for version 26.2)

* <img width="20" height="20" alt="1556249063-fabric-api" src="https://github.com/user-attachments/assets/4154c400-8884-4a82-90f2-e9d197edaf60" /> **Fabric API - https://modrinth.com/mod/fabric-api** (for version 26.2)

* <img width="23" height="23" alt="9ad3a819cc2fc8fdaa74f09818ebf6c64cf2fb81" src="https://github.com/user-attachments/assets/f0b1d150-0acd-4929-ac8b-6049483423ed" />  **Carpet Mod - https://modrinth.com/mod/carpet** *(Required! The Army Mod uses Carpet's backend engine to physically spawn the fake players).* (for version 26.2)

* <img width="23" height="23" alt="637289313020452406" src="https://github.com/user-attachments/assets/9d937a2c-ebf1-48ce-bceb-2d318e8d17ff" /> **Cloth Config API - https://modrinth.com/mod/cloth-config** (for version 26.2)

* <img width="23" height="23" alt="5a20ed1450a0e1e79a1fe04e61bb4e5878bf1d20" src="https://github.com/user-attachments/assets/1eff90d5-f7ea-4879-a2fa-19559ecf34dd" /> **ModMenu - https://modrinth.com/mod/modmenu** (for version 26.2)

### How to Install

1. Download the latest version of the **Bot Army Mod** from Modrinth.
2. Download the required dependencies listed above.
3. Drop all `.jar` files into your Minecraft `mods` folder.
4. Launch the game!

---

## Commands & Usage

All army controls are handled through the `/army` command. You must have OP permissions (Level 2+) to use these commands. For a complete list of commands and how to use check this page <a href="https://github.com/satyak2003/BotArmy/wiki/List-of-all-the-%22-army%22-commands">List of all commands </a>

## Advanced Bot Intelligence

The Bot Army bots are programmed with a State Machine and survival logic.

## PvP Combat Classes

Bots are assigned distinct combat classes upon spawning. Each class utilizes its own state-machine driven AI.

### Standard Classes
* **Classic**: Basic melee combat behavior.
* **Sword**: Specialized in closing distances, strafing, and landing consistent Sword hits.
* **Axe**: Prioritizes heavy hits.

### Advanced Classes
* **Crystal**: Equips Knockback swords and End Crystals. Executes rapid Obsidian placement, Crystal placement, and detonation combos while maintaining distance.
* **Minecart**: Executes rapid TNT Minecart combos. Places rails, sets the cart, retreats, and detonates the cart with a fast-draw Flame Bow.
* **Ground Mace**: Utilizes Wind Charges to launch itself into the air, tracks the target during freefall, and executes falling Mace smashes to trigger Density and Wind Burst.
* **Elytra Mace**: The most advanced aerial combatant. Equips an Elytra, uses Firework Rockets to gain altitude, tracks targets from the sky, safely transitions to a Chestplate mid-air, and executes a terminal velocity Mace smash.


## Survival Instincts

Bots do not fight to the death blindly.

* **Tactical Retreat:** If a bot falls below 4 hearts, it will turn its back to the enemy, sprint away, and eat a Golden Apple to heal.
* **Cornered Rat Logic:** If you chase a healing bot and get too close (< 3 blocks), it will instantly cancel its healing, turn around, and strike you to create distance before running again.

##  Anti-Stuck & Mobility

Bots actively monitor their own movement to ensure they never get trapped.

* **Ender Pearl Escapes:** If a bot is trapped in a 1x1 hole for more than 2 seconds, or gets stuck in water, it will equip an Ender Pearl, aim into the air, and teleport out of the trap.
* **Wind Charge Jumping:** If a target is towering up or standing on a high wall, the bot will look straight down and fire a Wind Charge to launch itself upward.

---

##  Real Skins & Spawning

To ensure maximum immersion, bots do not use generic names. The mod features a built-in, hardcoded database of names (I know hardcoding is bad in general, I will improve this in later versions!!)

When you use `/army spawn`, the mod pulls from this list, guaranteeing that every bot in your army has a unique name and a high-quality, real Minecraft skin. The mod also features an infinite-spawning loop to dynamically handle large numbers without duplicate-name errors.