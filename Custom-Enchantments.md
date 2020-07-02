**Custom Enchantments** is a module provided in Cartographer. It adds a plethora of new enchantments to armor, tools, weapons, and held items. This wiki page will not only detail how each custom enchantment works, but also detail how to apply them to items.
# Limitations
Currently, Custom Enchantments have notable limitations with vanilla Minecraft systems. The biggest limitations are that Custom Enchantments do not act like vanilla enchantments in Anvils. Custom Enchantments can not be further improved or added to items by combining them together in an anvil. Additionally, Custom Enchantments will not appear on items when using the Enchanting Table.

# Advancement Handbook
Custom Enchantments features its own Advancement tab, known as the "Enchantment Handbook". This serves as an in-game guide for players to learn what each enchantment does. Advancements in this tab unlock when a player picks up an item with any (supported) level of a custom enchantment on it.

_Currently, this feature is not fully implemented, nor is it accurate for each enchantment. This is a noted issue for future releases of Custom Enchantments._

# Applying Enchantments to Items
Each enchantment is tracked via a custom NBT tag placed on an item.
To add a custom enchantment to an item, simply give yourself a copy of the item with the correct tag and the proper level.

For example:
`/give @p diamond_sword{Frostbite:1} 1`
will give you one Diamond Sword with the enchantment "Frostbite I" (Frostbite level 1)

This will not apply text information to the item, allowing a mapmaker to customize how they show off enchantments.

However:
`/give @p diamond_sword{display:{Lore:['{"text":"Frostbite I","color":"gray","italic":false}']},Frostbite:1} 1`
will give you one Diamond Sword, with Frostbite I, and the corresponding proper item text.

`/give @p diamond_sword{display:{Lore:['{"text":"Frostbite I","color":"gray","italic":false}','{"text":"Duelist I","color":"gray","italic":false}']},Frostbite:1,Duelist:1} 1` is a Diamond Sword with Frostbite I, Duelist I (with lore text for both custom enchantments).

You can also add these custom enchantments using [MCStacker](https://mcstacker.net/), by writing the custom nbt tag in the "Custom Tags" section when creating an item. Then add the lore text in the lore section. (Minecraft's default text settings for enchants are "Italics False" and "Gray" color.

If a number or tag is placed on an item that is not supported, enchantments will not work properly (or at all).

_A more user-friendly system to add custom enchantments to items is currently in active development for future versions of Cartographer._

# Enchantment Descriptions
This is a list of all custom enchantments currently included in **Cartographer - Custom Enchantments**. Each description will provide its custom tag, maximum supported level, and a description of what the enchantment does.

The maximum supported level is the maximum level that can be placed on an item that will work. Some enchantments' effects can be stacked to further amounts by wearing or holding more levels of that enchantment.

## Passive Enchantments
Passive Enchantments are enchantments that work while held (in either hand) or worn.

### Adrenaline
**Custom Tag:** `{Adrenaline:1}`

**Maximum Supported Level:** 3

**Description:** When the holder/wearer kills a mob, they gain 2 seconds of Speed I per every level of Adrenaline they are wearing. (Up to a total of 12 seconds).

### Agility
**Custom Tag:** `{Agility:1}`

**Maximum Supported Level:** 5

**Description:** The holder/wearer can jump an additional 1 block higher per level. (Up to a total of 5 more blocks).

### Aquadynamic
**Custom Tag:** `{Adrenaline:1}`

**Maximum Supported Level:** 1

**Description:** The holder/wearer has Conduit Power.

### Concealed
**Custom Tag:** `{Concealed:1}`

**Maximum Supported Level:** 1

**Description:** The holder/wearer has Invisibility.

### Cleansing
**Custom Tags:** `{FatigueCleansing:1}`
**Custom Tags:** `{SlownessCleansing:1}`
**Custom Tags:** `{PoisonCleansing:1}`
**Custom Tags:** `{WitherCleansing:1}`

**Maximum Supported Level:** 1

**Description:** The holder/wearer cannot be inflicted with debuffs. There are 4 variants of Cleansing, which each protect against one debuff (Mining Fatigue, Slowness, Poison, or Wither Cleansing).

### Concealed
**Custom Tag:** `{Concealed:1}`

**Maximum Supported Level:** 1

**Description:** The holder/wearer has Invisibility.
