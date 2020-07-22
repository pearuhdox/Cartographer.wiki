**Custom Enchantments** is a module provided in Cartographer. It adds a plethora of new enchantments to armor, tools, weapons, and held items. This wiki page will not only detail how each custom enchantment works, but also detail how to apply them to items.

***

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

**Description:** When the holder/wearer kills a mob, they gain 2 seconds of Speed I per every level of Adrenaline they are wearing/holding. (Up to a total of 12 seconds).

### Agility
**Custom Tag:** `{Agility:1}`

**Maximum Supported Level:** 5

**Description:** The holder/wearer can jump an additional 1 block higher per level. (Up to a total of 5 more blocks).

### Aquadynamic
**Custom Tag:** `{Aquadynamic:1}`

**Maximum Supported Level:** 1

**Description:** The holder/wearer has Conduit Power.

### Concealed
**Custom Tag:** `{Concealed:1}`

**Maximum Supported Level:** 1

**Description:** The holder/wearer has Invisibility.

### Cleansing
**Custom Tag:** `{FatigueCleansing:1}`

**Custom Tag:** `{SlownessCleansing:1}`

**Custom Tag:** `{WeaknessCleansing:1}`

**Custom Tag:** `{PoisonCleansing:1}`

**Custom Tag:** `{WitherCleansing:1}`

**Maximum Supported Level:** 1

**Description:** The holder/wearer cannot be inflicted with debuffs. There are 5 variants of Cleansing. Each protects against one debuff (Mining Fatigue, Slowness, Weakness, Poison, or Wither Cleansing).

### Evasion
**Custom Tags:** `{Evasion:1}`

**Maximum Supported Level:** 5

**Description:** When the holder/wearer takes damage, they have a 5% chance per level to dodge, capping at 50%. Dodging negates all damage that would have been dealt. Attacks cannot be dodged in succession.

### Second Wind
**Custom Tags:** `{SecondWind:1}`

**Maximum Supported Level:** 1

**Description:** An enchant that boosts the power of Evasion. If the holder would take lethal damage, they instead are guaranteed to dodge that attack. However, if they do not kill 5 mobs in the next 15 seconds, they suffer 12 damage.

### Frenzy
**Custom Tags:** `{Frenzy:1}`

**Maximum Supported Level:** 3

**Description:** When the holder/wearer kills a mob, they gain 2 seconds of Strength I per every level of Frenzy they are wearing/holding. (Up to a total of 12 seconds).

### Lifesteal
**Custom Tags:** `{Lifesteal:1}`

**Maximum Supported Level:** 3

**Description:** When the holder/wearer kills a mob, they restore 1 health per level of Lifesteal they are wearing/holding. (Up to a total of 6 health).

### Regeneration
**Custom Tags:** `{Regeneration:1}`

**Maximum Supported Level:** 3

**Description:** The holder/wearer passively regenerates health. The rate is faster the more levels the user wears/holds. (Health is regenerated at 1 health per 3 seconds at level 1. Health is regenerated 0.4 seconds faster per additional level, capping at 1 health per second.)

### Satiation
**Custom Tags:** `{Satiation:1}`

**Maximum Supported Level:** 3

**Description:** When the holder/wearer kills a mob, they gain 1 hunger and saturation per every level of Satiation they are wearing. (Up to a total of 6).

## Melee Enchantments
Melee Enchantments are enchantments that apply when attacking mobs with a melee weapon.

### Decay
**Custom Tag:** `{Decay:1}`

**Maximum Supported Level:** 3

**Description:** This weapon inflicts Wither for 5 seconds when hitting an enemy. The Wither potency is equal to the level of Decay.

### Duelist
**Custom Tag:** `{Duelist:1}`

**Maximum Supported Level:** 5

**Description:** This weapon deals an additional 2/5/7/10/12 damage to "Illager" enemies. Illager enemies include Evokers, Illusioners, Pillagers, Ravagers, Vindicators, and Vexes.

### Frostbite
**Custom Tag:** `{Frostbite:1}`

**Maximum Supported Level:** 5

**Description:** This weapon inflicts Slowness for 5 seconds when hitting an enemy. The Slowness potency is equal to the level of Frostbite.

### Hunter
**Custom Tag:** `{Hunter:1}`

**Maximum Supported Level:** 5

**Description:** This weapon deals an additional 2/5/7/10/12 damage to "monstrous" enemies. Monstrous enemies include Blazes, Creepers, Endermen, Guardians, Elder Guardians, Hoglins, and Piglins.

### Stunning
**Custom Tag:** `{Stunning:1}`

**Maximum Supported Level:** 5

**Description:** This weapon has a 10% chance per level to stun a hit enemy for 1 second. A stunned enemy cannot attack or move.

### Transfiguration
**Custom Tag:** `{Transfiguration:1}`

**Maximum Supported Level:** 5

**Description:** This weapon has a 3% chance per level to turn a hostile hit enemy into a chicken.

## Ranged Enchantments
Ranged Enchantments are enchantments that apply to projectiles from ranged weapons (Bows, Crossbows, and Tridents).

### Point Blank
**Custom Tag:** `{PointBlank:1}`

**Maximum Supported Level:** 3

**Description:** Arrows fired from this weapon gain +120% bonus damage per level, which is quickly lost as the arrow travels. The arrow loses the full bonus after traveling for 10 blocks.

### Sharpshot
**Custom Tag:** `{Sharpshot:1}`

**Maximum Supported Level:** 3

**Description:** Arrows fired from this weapon gain +5% bonus damage per level, per game tick they travel (or 100% bonus damage per level per second).

### Auto Charge
**Custom Tag:** `{AutoCharge:1}`

**Maximum Supported Level:** 1

**Description:** An enchant unique to Crossbows. When the holder kills a mob, the crossbow automatically reloads itself (for free). Auto Charge only activates if the crossbow is held in the offhand, or in the hotbar.

### Repeating
**Custom Tag:** `{Repeating:1,Ammo:0}`
_Repeating requires "Ammo:0" to be set. Otherwise, the item will not load arrows properly._

**Maximum Supported Level:** 7

**Description:** An enchant unique to Crossbows. When loaded, an additional arrow is stored per level of Repeating. These Arrows can be fired in quick succession after each other, without needing to reload.

### Current
**Custom Tag:** `{Current:1}`

**Maximum Supported Level:** 1

**Description:** An enchant unique to Tridents, which requires Loyalty. When thrown, an enemy hit by the trident will be dragged back to the thrower.

## Tool Enchantments
Tool Enchantments are enchantments that apply when using tools or breaking specific blocks.

### Eruption
**Custom Tag:** `{Eruption:1}`

**Maximum Supported Level:** 5

**Description:** An enchant unique to Pickaxes. When breaking a spawner, deal 2 damage per level to all enemies within 10 blocks.

### Sapper
**Custom Tag:** `{Sapper:1}`

**Maximum Supported Level:** 4

**Description:** An enchant unique to Pickaxes. When breaking a spawner, heal 1 health per level.

## Other Enchantments
These are other enchantments that do not fit into other categories.

### Infinity
**Custom Tag:** `{Infinity:1}`

**Maximum Supported Level:** 1

**Description:** A special version of Infinity for consumables. This Infinity on any consumable item (food, potions, enderpearls) prevents it from being used up when used.
_Normal Infinity does not have this effect on consumables. This special version must be applied. This custom version of Infinity does not work on bows._

## Curse Enchantments
These are curse enchantments.

### Curse of Malevolence
**Custom Tag:** `{CurseMalevolence:1}`

**Maximum Supported Level:** 1

**Description:** When more than one item with **Curse of Malevolence** is held in the hotbar, offhand, or armor slots, the user is inflicted with Blindness.

### Curse of Shattering
**Custom Tag:** `{CurseShattering:1}`

**Maximum Supported Level:** 1

**Description:** When the user dies, and drops this item, the item's durability is reduced to 1.

### Two Handed
**Custom Tag:** `{CurseTwoHanded:1}`

**Maximum Supported Level:** 1

**Description:** When this item is held in the mainhand, if the user is also holding another item in the offhand, they are inflicted with Slowness I and Weakness II.
