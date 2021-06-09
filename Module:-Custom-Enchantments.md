**Custom Enchantments** is a module provided in Cartographer. It adds a plethora of new enchantments to armor, tools, weapons, and held items. This wiki page will not only detail how each custom enchantment works, but also detail how to apply them to items.

***

# Limitations
Currently, Custom Enchantments have notable limitations with vanilla Minecraft systems. The biggest limitations are that Custom Enchantments do not act like vanilla enchantments in Anvils. Custom Enchantments can not be further improved or added to items by combining them together in an anvil. Additionally, Custom Enchantments will not appear on items when using the Enchanting Table.


# Advancement Handbook
Custom Enchantments features its own Advancement handbook page, known as "Arcane Notes". This serves as an in-game guide for players to learn what each enchantment does. Advancements in this tab unlock when a player picks up an item with any (supported) level of a custom enchantment on it.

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

_A more user-friendly system to add custom enchantments to items is currently in active development for future versions of Cartographer. It is planned for version 1.2._

# Vanilla Modifications
Cartographer makes some modifications to existing enchantments and adds alternative versions of existing vanilla enchantments.

## Vanilla Enchantment Modifications
*Flame*, *Power*, and *Punch* will now work on Crossbows it is applied to.

## Vanilla Replacement Enchantments (2.0 Enchantments)
### Loyalty
**Custom Tag:** `{Loyalty:1}`

**Maximum Supported Level:** 10

**Description:** This trident returns to the user when thrown. The trident returns faster if it hits an entity, and based on the level of Loyalty. When thrown, a placeholder item is placed in the item where the trident was, which is replaced when the trident returns.

### Thorns
**Custom Tag:** `{Thorns:1}`

**Maximum Supported Level:** 20

**Description:** When the holder/wearer takes damage, they will deal damage back to the attacker equal to the level of Thorns on all equipped items. Additionally, melee effect enchantments (such as Fire Aspect) that are on the Thorns items are also applied.

# Enchantment Descriptions
This is a list of all custom enchantments currently included in **Cartographer - Custom Enchantments**. Each description will provide its custom tag, maximum supported level, and a description of what the enchantment does.

The maximum supported level is the maximum level that can be placed on an item that will work. Some enchantments' effects can be stacked to further amounts by wearing or holding more levels of that enchantment.

## Passive Enchantments
Passive Enchantments are enchantments that work while held (in either hand) or worn.

### Adrenaline
**Custom Tag:** `{Adrenaline:1}`

**Maximum Supported Level:** 3

**Description:** When the holder/wearer kills a mob, they gain Speed 1. (Duration received is equal to 5/10/14/17/19/20 seconds, based on total levels of Adrenaline.)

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

**Description:** When held or worn, the user gains "Stealth" when out of combat or after killing a mob. While stealthed, you have Invisibility, and your next melee attack will do 50% additional damage. Taking or dealing damages removes the user from Stealth.

### Cleansing
**Custom Tag:** `{FatigueCleansing:1}`

**Custom Tag:** `{SlownessCleansing:1}`

**Custom Tag:** `{WeaknessCleansing:1}`

**Custom Tag:** `{PoisonCleansing:1}`

**Custom Tag:** `{WitherCleansing:1}`

**Maximum Supported Level:** 1

**Description:** The holder/wearer cannot be inflicted with debuffs. There are 5 variants of Cleansing. Each protects against one debuff (Mining Fatigue, Slowness, Weakness, Poison, or Wither Cleansing).

### Energetic
**Custom Tags:** `{Energetic:1}`

**Maximum Supported Level:** 3

**Description:** When the holder/wearer kills a mob, they gain Haste 1. (Duration received is equal to 5/10/14/17/19/20 seconds, based on total levels of Energetic.)

### Evasion
**Custom Tags:** `{Evasion:1}`

**Maximum Supported Level:** 5

**Description:** When the holder/wearer takes damage, they have a 5% chance per level to dodge, capping at 50%. Dodging negates all damage that would have been dealt. Additionally, when you dodge, enemies within 8 blocks are blinded and knocked back. Attacks cannot be dodged in succession.

### Frenzy
**Custom Tags:** `{Frenzy:1}`

**Maximum Supported Level:** 3

**Description:** When the holder/wearer kills a mob, they gain Strength 1. (Duration received is equal to 5/10/14/17/19/20 seconds, based on total levels of Frenzy.)

### Lifesteal
**Custom Tags:** `{Lifesteal:1}`

**Maximum Supported Level:** 3

**Description:** When the holder/wearer kills a mob, they restore 1 health per level of Lifesteal they are wearing/holding. (Up to a total of 6 health).

### Rally
**Custom Tags:** `{Rally:1}`

**Maximum Supported Level:** 10

**Description:** When attacked, a percentage of the damage the holder/wearer took can be restored by attacks they make in the next 2.5 seconds. During those 2.5 seconds, you deal 25% more melee damage and attack 25% faster. Initially, 15% of the damage you took can be restored, with each additional level up to 4 increasing the percentage by 10%, and each additional level after that increasing the percentage by 5%. (Max of 75%)

### Regeneration
**Custom Tags:** `{Regeneration:1}`

**Maximum Supported Level:** 3

**Description:** The holder/wearer passively regenerates health. The rate is faster the more levels the user wears/holds. (Health is regenerated at 1 health per 3 seconds at level 1. Health is regenerated 0.4 seconds faster per additional level, capping at 1 health per second.)

### Satiation
**Custom Tags:** `{Satiation:1}`

**Maximum Supported Level:** 3

**Description:** When the holder/wearer kills a mob, they gain 1 hunger and saturation per every level of Satiation they are wearing. (Up to a total of 6).

### Second Wind
**Custom Tags:** `{SecondWind:1}`

**Maximum Supported Level:** 1

**Description:** With Evasion, If you would take a fatal hit from a mob, Evasion automatically triggers. You are then granted a "Volatile Shield" of 8 health for 8 seconds. If you lose that shielding, it detonates, hurting you. If you kill a mob, the shielding is defused, and you heal equal to the shielding's total. Repeated triggers of Second Wind in succession make the shielding less effective, and more dangerous.

### Soulbound
**Custom Tags:** `{Soulbound:1}`

**Maximum Supported Level:** 1

**Description:** When dropped on death (and not destroyed), this item is immediately returned to your inventory when you respawn.

### Spurs
**Custom Tags:** `{Spurs:1}`

**Maximum Supported Level:** 1

**Description:** When worn or held, walking into a cobweb or berry bush instantly destroys it.

## Melee Enchantments
Melee Enchantments are enchantments that apply when attacking mobs with a melee weapon.

### Committed
**Custom Tag:** `{Committed:1}`

**Maximum Supported Level:** 3

**Description:** This weapon inflicts Vulnerability for 3 seconds when hitting an enemy. The Vulnerability potency is equal to the level of Committed.

_Custom Statuses is required for this enchant to work properly!_

### Decay
**Custom Tag:** `{Decay:1}`

**Maximum Supported Level:** 3

**Description:** This weapon inflicts Wither for 5 seconds when hitting an enemy. The Wither potency is equal to the level of Decay.

### Duelist
**Custom Tag:** `{Duelist:1}`

**Maximum Supported Level:** 5

**Description:** This weapon deals an additional 2.5 damage per level to "Illager" enemies. Illager enemies include Evokers, Illusioners, Pillagers, Ravagers, Vindicators, Vexes, and Witches.

### Echo
**Custom Tag:** `{Echo:1}`

**Maximum Supported Level:** 3

**Description:** The user stores (Level + 1) Echo charges. When the user attacks, they consume an Echo charge to instantly refill the attack meter. Echo charges are refunded on mob kills, and out of combat while holding the weapon.

### Evocation
**Custom Tag:** `{Evocation:1}`

**Maximum Supported Level:** 3

**Description:** Killing a mob creates a row of fangs towards nearby enemies. Each level increases the number of created rows by 1.

### Executioner
**Custom Tag:** `{Executioner:1}`

**Maximum Supported Level:** 3

**Description:** When a mob is attacked by this weapon, if the attack would leave them below 10% of their health, they are immediately killed instead. Additional levels increase this threshold by 7.5% per level.

### Frostbite
**Custom Tag:** `{Frostbite:1}`

**Maximum Supported Level:** 5

**Description:** This weapon inflicts Slowness for 4 seconds when hitting an enemy. The Slowness potency is equal to the level of Frostbite.

### Hunter
**Custom Tag:** `{Hunter:1}`

**Maximum Supported Level:** 5

**Description:** This weapon deals an additional 2.5 damage to "monstrous" enemies. Monstrous enemies include Blazes, Creepers, Endermen, Guardians, Elder Guardians, Hoglins, and (Non-Undead) Piglins and Piglin Brutes.

### Overload
**Custom Tag:** `{Overload:1}`

**Maximum Supported Level:** 3

**Description:** This weapon inflicts Shocked for 1 + 2*(level) seconds when hitting an enemy.

_Custom Statuses is required for this enchant to work properly!_

### Stunning
**Custom Tag:** `{Stunning:1}`

**Maximum Supported Level:** 5

**Description:** This weapon has a 10% chance per level to stun a hit enemy for 1 second. A stunned enemy cannot attack or move.

_Custom Statuses is required for this enchant to work properly!_

### Surging Strike
**Custom Tag:** `{SurgingStrike:1}`

**Maximum Supported Level:** 3

**Description:** Sprint attacks with this weapon are surge attacks. Surge attacks do 2*(level) damage to enemies up to 4 blocks behind the attacked target.

### Transfiguration
**Custom Tag:** `{Transfiguration:1}`

**Maximum Supported Level:** 5

**Description:** This weapon has a 3% chance per level to turn a hostile hit enemy into a chicken.

### Vanquisher
**Custom Tag:** `{Vanquisher:1}`

**Maximum Supported Level:** 5

**Description:** "Elite" enemies attacked by this weapon take 2.5 additional damage per level. (Elite enemies are any mob with the "elite" tag.)

### Vicious
**Custom Tag:** `{Vicious:1}`

**Maximum Supported Level:** 3

**Description:** This weapon inflicts Bleeding for 1 + 2*(level) seconds when hitting an enemy. When you strike an enemy that is already Bleeding, instead, add 1 second to the remaining duration, and increase the potency by 1.

_Custom Statuses is required for this enchant to work properly!_

## Ranged Enchantments
Ranged Enchantments are enchantments that apply to projectiles from ranged weapons (Bows, Crossbows, and Tridents).

### Conductive
**Custom Tag:** `{Conductive:1}`

**Maximum Supported Level:** 1

**Description:** Arrows from this weapon inflict Shocked (from Custom Statuses) for 5 seconds.

_Custom Statuses is required for this enchant to work properly!_

### Frost
**Custom Tag:** `{Frost:1}`

**Maximum Supported Level:** 1

**Description:** Arrows from this weapon inflict Slowness II for 5 seconds.

### Flash
**Custom Tag:** `{Flash:1}`

**Maximum Supported Level:** 1

**Description:** Arrows from this weapon have a chance to inflict Stunned (from Custom Statuses). The chance to inflict Stunned is up to 70%, and the Stun duration is up to 1 second, dependent on how charged the projectile was.

_Custom Statuses is required for this enchant to work properly!_

### Pin Down
**Custom Tag:** `{PinDown:1}`

**Maximum Supported Level:** 1

**Description:** Arrows from this weapon inflict Vulnerability II for 5 seconds.

_Custom Statuses is required for this enchant to work properly!_

### Point Blank
**Custom Tag:** `{PointBlank:1}`

**Maximum Supported Level:** 3

**Description:** Arrows fired from this weapon gain +70% bonus damage per level, which is quickly lost as the arrow travels. The arrow loses the full bonus after traveling for half a second.

### Putrefy
**Custom Tag:** `{Putrefy:1}`

**Maximum Supported Level:** 1

**Description:** Arrows from this weapon inflict Infection (from Custom Statuses) for 5 seconds.

_Custom Statuses is required for this enchant to work properly!_

### Sharpshot
**Custom Tag:** `{Sharpshot:1}`

**Maximum Supported Level:** 3

**Description:** Arrows fired from this weapon gain +50% bonus damage per level, per second they travel.

### Auto Charge
**Custom Tag:** `{AutoCharge:1,Charged:0b}`
_Auto Charge requires "Charged:0b" to be set. Otherwise, the item will not auto reload until the player manually loads and fires a shot._

**Maximum Supported Level:** 1

**Description:** An enchant unique to Crossbows. When the holder kills a mob, the crossbow automatically reloads itself (for free). Auto Charge only activates if the crossbow is held in the offhand, or in the hotbar.

### Deadeye
**Custom Tag:** `{Deadeye:1}`

**Maximum Supported Level:** 1

**Description:** An enchant unique to Crossbows. This crossbow fires instant traveling bolts that auto lock onto enemies instead of arrows. Deadeye bolts do 10 damage.

### Repeating
**Custom Tag:** `{Repeating:1,Ammo:0}`
_Repeating requires "Ammo:0" to be set. Otherwise, the item will not load arrows properly._

**Maximum Supported Level:** 7

**Description:** An enchant unique to Crossbows. When loaded, an additional arrow is stored per level of Repeating. These Arrows can be fired in quick succession after each other, without needing to reload.

### Rend
**Custom Tag:** `{Rend:1}`

**Maximum Supported Level:** 1

**Description:** Arrows from this weapon inflict Bleeding (from Custom Statuses) for 5 seconds. If the enemy was already Bleeding, instead, it increases the remaining duration by 1 second, and the potency by 1.

_Custom Statuses is required for this enchant to work properly!_

### Tempo Theft
**Custom Tag:** `{TempoTheft:1}`

**Maximum Supported Level:** 3

**Description:** Arrows from this weapon steal speed from the target. At Level 1, 8 seconds of Speed I are stolen. At Level 2, 8 seconds of Speed I and Haste I are stolen. At Level 3, 8 seconds of Speed I and Haste II are stolen.


### Trueshot
**Custom Tag:** `{Trueshot:1}`

**Maximum Supported Level:** 1

**Description:** Arrows from this weapon are unaffected by gravity.

### Volatile
**Custom Tag:** `{Volatile:1}`

**Maximum Supported Level:** 3

**Description:** Arrows from this weapon detonate fireworks on their target. The Firework does 5 damage, +2 per every additional level above 1.

### Current
**Custom Tag:** `{Current:1}`

**Maximum Supported Level:** 1

**Description:** An enchant unique to Tridents. When thrown, an enemy hit by the trident will be dragged to the position of the trident (whether it has Loyalty or not). When it returns, your next attack recharges much faster.

### Hydraulic
**Custom Tag:** `{Hydraulic:1}`

**Maximum Supported Level:** 1

**Description:** An enchant unique to Tridents. When thrown, instead of creating a trident projectile, create a large wave of water, which deals 7 damage to enemies in a cone in front of you, and knocks them all back.

### Ricochet
**Custom Tag:** `{Ricochet:1}`

**Maximum Supported Level:** 3

**Description:** An enchant unique to Tridents. When thrown, after hitting an enemy, a jet of water will bounce off the target to a nearby enemy, dealing 7 damage. The jet of water will bounce to up to as many enemies as the level of Ricochet. Enemies must be within melee range of each other to be bounced to.

### Tempest
**Custom Tag:** `{Tempest:1}`

**Maximum Supported Level:** 5

**Description:** An enchant unique to Tridents. Increases projectile throw damage by 3 per level.

## Tool Enchantments
Tool Enchantments are enchantments that apply when using tools or breaking specific blocks.

### Eruption
**Custom Tag:** `{Eruption:1}`

**Maximum Supported Level:** 5

**Description:** An enchant unique to Pickaxes. When breaking a spawner, deal 3 damage per level to all enemies within 8 blocks. On hit melee enchantments (like Fire Aspect, Frostbite, etc) are also applied to hit mobs.

### Sapper
**Custom Tag:** `{Sapper:1}`

**Maximum Supported Level:** 4

**Description:** An enchant unique to Pickaxes. When breaking a spawner, heal 1 health per level.

### Splintering
**Custom Tag:** `{Splintering:1}`

**Maximum Supported Level:** 1

**Description:** An enchant designed for Axes. When breaking doors, trapdoors, or barrels, stun all enemies within 6 blocks of you for 3 seconds.

_Custom Statuses is required for this enchant to work properly!_

## Other Enchantments
These are other enchantments that do not fit into other categories.

### Infinity
**Custom Tag:** `{Infinity:1}`

**Maximum Supported Level:** 1

**Description:** A special version of Infinity for consumables. This Infinity on any consumable item (food, potions, enderpearls) prevents it from being used up when used.
_Normal Infinity does not have this effect on consumables. This special version must be applied. This custom version of Infinity does not work on bows._

## Curse Enchantments
These are curse enchantments.

### Curse of Encumbering
**Custom Tag:** `{CurseEncumbering:1}`

**Maximum Supported Level:** 1

**Description:** Unique to bows and crossbows. Arrows fired from the weapon have half the velocity (their damage is unaffected).

### Curse of Malevolence
**Custom Tag:** `{CurseMalevolence:1}`

**Maximum Supported Level:** 1

**Description:** When more than one item with **Curse of Malevolence** is held in the hotbar, offhand, or armor slots, the user is inflicted with Blindness.

### Curse of Regret
**Custom Tag:** `{CurseRegret:1}`

**Maximum Supported Level:** 5

**Description:** Consuming the durability of this item deals 2 damage to the user per level. This damage is negated by all sources of damage resistance.

### Curse of Shattering
**Custom Tag:** `{CurseShattering:1}`

**Maximum Supported Level:** 1

**Description:** When the user dies, and drops this item, the item's durability is reduced to 1.

### Two Handed
**Custom Tag:** `{CurseTwoHanded:1}`

**Maximum Supported Level:** 1

**Description:** When in the main hand, this item packages and stores up any item placed in your offhand (rendering it ineffective). The item is packaged and stored in an "Item Knapsack" and placed back in your offhand. The Item Knapsack can be right clicked on the ground to drop the item inside back on the ground. When the item is no longer held, the knapsack is automatically un-packaged.
