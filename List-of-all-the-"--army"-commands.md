# BotArmy Commands Reference

All BotArmy controls are available through the `/army` command tree.

This page documents the commands available in BotArmy v2.2.0 for Minecraft 26.3.

---

## 1. Spawning

### Spawn an army

```mcfunction
/army spawn <count>
```

Spawns the requested number of bots using the currently configured global difficulty.

- Minimum: 1 bot
- Maximum: 100 bots per command

Examples:

```mcfunction
/army spawn 5
/army spawn 20
/army spawn 100
```

**Important:** Difficulty is configured globally. There is no per-command difficulty argument in the current version.

---

## 2. Army State Control

### Set all bots to idle

```mcfunction
/army state idle
```

Forces bots into the idle state. They stop their current movement and combat behaviour.

### Set all bots to patrol

```mcfunction
/army state patrol
```

Makes bots wander around their local area without actively engaging targets.

### Stop the current army engagement

```mcfunction
/army stop
```

Clears current target assignments and forced-look instructions and returns bots to the idle state.

**Note:** This command does not despawn or kill bots.

---

## 3. Combat and Targeting

### Attack one player

```mcfunction
/army attack <player>
```

Assigns all available army bots to attack the specified player.

Example:

```mcfunction
/army attack Steve
```

### Attack multiple players

```mcfunction
/army attack <target1> <target2>
```

You can assign your army to attack up to **five different players** simultaneously.

Examples:

```mcfunction
/army attack Steve Alex
/army attack Steve Alex Notch
/army attack Steve Alex Notch Player4 Player5
```

The army is divided into balanced groups. Each group is assigned to one target.

**Restrictions:**
- Each target must be a different player.
- You must have enough bots to assign at least one bot to each target.
- All targets must be in the same dimension as the army bots.
- If validation fails, assignments are not partially applied.

---

## 4. Army Formations

### Assemble using the configured default pattern

```mcfunction
/army assemble
```

Makes the army arrange itself into the default formation selected in ModMenu.

### Specify a formation

```mcfunction
/army assemble <pattern>
```

Available patterns:

| Pattern | Description |
|---|---|
| `LINE` | Bots arrange themselves in a line. |
| `SQUARE` | Bots form a hollow square. |
| `FILLED_SQUARE` | Bots form a filled square. |
| `TRIANGLE` | Bots arrange into a triangular formation. |
| `FILLED_TRIANGLE` | Bots form a filled triangular formation. |

Examples:

```mcfunction
/army assemble LINE
/army assemble SQUARE
/army assemble FILLED_SQUARE
/army assemble TRIANGLE
/army assemble FILLED_TRIANGLE
```

---

## 5. Targeted Vision Control

The `/army look` command lets you direct bots to look at a specific coordinate.

### Make all bots look at a position

```mcfunction
/army look all <x> <y> <z>
```

Example:

```mcfunction
/army look all ~ ~ ~
```

### Make Diamond-armored bots look at a position

```mcfunction
/army look diamond <x> <y> <z>
```

### Make Netherite-armored bots look at a position

```mcfunction
/army look netherite <x> <y> <z>
```

### Make a specific number of bots look at a position

```mcfunction
/army look count <amount> <x> <y> <z>
```

Example:

```mcfunction
/army look count 5 ~ ~ ~
```

### Make a specific class look at a position

```mcfunction
/army look class <className> <x> <y> <z>
```

Valid class names:

- `CLASSIC`
- `SWORD`
- `AXE`
- `GROUND_MACE`
- `ELYTRA_MACE`
- `CRYSTAL`
- `MINECART`

Example:

```mcfunction
/army look class ELYTRA_MACE ~ ~ ~
```

### Clear forced vision targets

```mcfunction
/army look clear
```

Removes all forced-look instructions.

---

## 6. Teleporting Bots

### Teleport the entire army

```mcfunction
/army tp all <x> <y> <z>
```

Example:

```mcfunction
/army tp all 100 64 100
```

### Teleport a specific number of bots

```mcfunction
/army tp count <amount> <x> <y> <z>
```

Example:

```mcfunction
/army tp count 5 100 64 100
```

### Teleport one bot by username

```mcfunction
/army tp bot <name> <x> <y> <z>
```

Example:

```mcfunction
/army tp bot Steve 100 64 100
```

The specified player must be an active BotArmy bot.

---

## 7. Removing Bots

### Kill the entire army

```mcfunction
/army kill all
```

Kills all currently active army bots.

### Kill a specific number of bots

```mcfunction
/army kill count <amount>
```

Example:

```mcfunction
/army kill count 5
```

### Kill Diamond-armored bots

```mcfunction
/army kill diamond
```

### Kill Netherite-armored bots

```mcfunction
/army kill netherite
```

These commands remove bots by killing them; they are different from `/army stop`, which only stops their current behaviour.

---

## 8. Custom Usernames

BotArmy supports user-managed bot usernames stored in:

`config/godeyearmy/usernames.txt`

You can manage the list directly in-game.

### Add a username

```mcfunction
/army names add <username>
```

Example:

```mcfunction
/army names add Steve
```

### Remove a username

```mcfunction
/army names remove <username>
```

Example:

```mcfunction
/army names remove Steve
```

### List custom usernames

```mcfunction
/army names list
```

You can also specify a page:

```mcfunction
/army names list <page>
```

Example:

```mcfunction
/army names list 2
```

### Reload the username file

```mcfunction
/army names reload
```

Reloads `usernames.txt` without requiring a server restart.

**Username requirements:**
- 3–16 characters.
- Only English letters, numbers, and underscores.
- Duplicate usernames are ignored.
- Names are checked case-insensitively when allocating bots.

Custom usernames are prioritized. If no custom names are available, BotArmy can use its built-in backup names.

---

## 9. Configuration Commands

### Change global difficulty

```mcfunction
/army config difficulty <level>
```

Available levels:

`noob`, `easy`, `medium`, `hard`, `anubis`, `custom`

Example:

```mcfunction
/army config difficulty hard
```

### Open the custom inventory editor

```mcfunction
/army config inventory <botClass>
```

Valid classes:

`CLASSIC`, `SWORD`, `AXE`, `GROUND_MACE`, `ELYTRA_MACE`, `CRYSTAL`, `MINECART`

Examples:

```mcfunction
/army config inventory SWORD
/army config inventory CRYSTAL
/army config inventory ELYTRA_MACE
```

This opens the inventory editor for the selected bot class. You can customize its equipment and inventory layout for future bots of that class.

**Note:** Only real players can open the inventory editor.

### Configure custom equipment

The following commands modify Custom Difficulty settings:

```mcfunction
/army config custom helmetMaterial <material>
/army config custom chestplateMaterial <material>
/army config custom leggingsMaterial <material>
/army config custom bootsMaterial <material>
/army config custom swordMaterial <material>
```

### Configure enchantments

```mcfunction
/army config custom prot4 <true|false>
/army config custom randomProt <true|false>
/army config custom sharp5 <true|false>
```

Example:

```mcfunction
/army config custom prot4 true
/army config custom sharp5 true
```

For more detailed customization, use the BotArmy ModMenu configuration screen.

---

## 10. Help

```mcfunction
/army help
```

Displays the in-game help information and a link to this wiki.

---

## Quick Command Reference

| Command | Purpose |
|---|---|
| `/army spawn <count>` | Spawn bots |
| `/army state idle` | Set bots to idle |
| `/army state patrol` | Set bots to patrol |
| `/army attack <player>` | Attack one player |
| `/army attack <p1> <p2> ...` | Attack up to five players |
| `/army stop` | Stop current army behaviour |
| `/army assemble [pattern]` | Arrange a formation |
| `/army look ...` | Control bot vision |
| `/army tp ...` | Teleport bots |
| `/army kill ...` | Kill bots |
| `/army names ...` | Manage custom usernames |
| `/army config difficulty <level>` | Change global difficulty |
| `/army config inventory <class>` | Edit a class inventory |
| `/army help` | Display help |

