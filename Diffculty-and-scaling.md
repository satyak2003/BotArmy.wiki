# Difficulty Scaling

BotArmy's difficulty system determines the equipment, enchantments, and combat-class composition of newly spawned bots.

You can change the global difficulty through the ModMenu configuration screen or by using:

```mcfunction
/army config difficulty <level>
```

Available levels:

`NOOB`, `EASY`, `MEDIUM`, `HARD`, `ANUBIS`, `CUSTOM`

The selected difficulty applies to future `/army spawn <count>` commands.

---

## 1. Noob

**Composition**
- 100% Classic bots.

**Equipment**
- Basic Diamond armor and weapons.
- No maximum enchantment setup.

This preset is intended for basic combat practice.

---

## 2. Easy

**Composition**
- 50% Classic bots.
- 50% Sword bots.

**Equipment**
- Diamond equipment.
- Random Protection enchantments.

A step above Noob, with a mixture of basic melee and sword combat.

---

## 3. Medium

**Composition**
- A mixture of Classic, Sword, and Axe bots.
- Requires a minimum of 5 bots. If fewer are requested, the spawn count is increased to 5.

**Equipment**
- Max-enchanted Diamond equipment.
- One Netherite-armored leader.

A balanced army with multiple melee combat styles.

---

## 4. Hard

**Composition**
- Sword and Axe bots form the main army.
- For every 10 bots, the army receives:
  - 1 Ground Mace bot.
  - 1 Minecart bot.

**Equipment**
- Max-enchanted Diamond equipment.
- A proportional number of Netherite-equipped bots.

This preset introduces specialized explosive and Mace combat into the army.

---

## 5. Anubis

**Composition**
- Requires a minimum of 5 bots.
- At 5 bots, the army includes:
  - 1 Ground Mace bot.
  - 1 Minecart bot.
  - 1 Elytra Mace bot.
  - 2 randomly selected Sword/Axe bots.
- Special-class counts scale with larger army sizes.

**Equipment**
- Max-enchanted Netherite armor and weapons.

Anubis is the most demanding preset, combining advanced combat classes with the strongest standard equipment.

---

## 6. Custom

Custom mode lets you define your own army composition and equipment.

Open the BotArmy ModMenu configuration screen to access the settings.

### Custom equipment

You can configure:

- Helmet material
- Chestplate material
- Leggings material
- Boots material
- Sword material

Available armor materials include Diamond, Netherite, Iron, Gold, Leather, and Chainmail. Weapon material choices depend on the equipment setting.

### Enchantment settings

- **Prot 4 Armor:** Enables Protection IV armor.
- **Unbreaking 3 Armor:** Enables Unbreaking III armor.
- **Sharpness 5 Sword:** Enables Sharpness V on the sword.
- **Random Prot:** Uses randomized Protection levels.

### Custom class distribution

Enable **Custom Class Counts** to configure the number of bots belonging to each class:

- Classic
- Sword
- Axe
- Crystal
- Ground Mace
- Elytra Mace
- Minecart

You can also enable **Single Class Mode** to spawn the army using one selected class.

**Special-class restrictions:** Ground Mace, Elytra Mace, and Minecart counts are limited to one each in the GUI. Crystal bots cannot be mixed with other custom classes; selecting Crystal forces the army to use the Crystal class.

---

## Totem Settings

Each bot class has its own configurable total totem supply.

The available settings are:

- Classic Bot Totems
- Sword Bot Totems
- Axe Bot Totems
- Ground Mace Bot Totems
- Elytra Mace Bot Totems
- Crystal Bot Totems
- Minecart Bot Totems

Each value can be configured from **0 to 64**. The default is 4.

These settings control the configured totem supply for newly equipped bots. They do not provide unlimited or automatic totem regeneration.

---

## Changing Difficulty with Commands

Set the global difficulty using:

```mcfunction
/army config difficulty noob
/army config difficulty easy
/army config difficulty medium
/army config difficulty hard
/army config difficulty anubis
/army config difficulty custom
```

Example:

```mcfunction
/army config difficulty anubis
/army spawn 10
```

This sets the global difficulty to Anubis and spawns an army using that preset.

**Note:** If Single Class Mode or Custom Class Counts is enabled, the command will reject attempts to switch to a non-Custom difficulty. Disable those custom class modes first.

