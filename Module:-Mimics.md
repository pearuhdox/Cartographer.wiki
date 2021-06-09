**Mimics** is a module provided in Cartographer. It adds a new mob type (The Mimic) into the game, which poses as a chest, and awakens when a player opens it or breaks it.

_Mimics requires Cartographer: Mob Abilities in order to function properly!_

***

# Setup

## Placing a Mimic
A mimic can be created using a structure block. With the module installed, first give yourself a structure block with the following command.

`/give @s structure_block`

Change the structure block's function to "Load" (by default it is "Data" and can be changed by clicking on the "Data" button). After changing it, enter one of the following into the structure block's "Structure Name" box.

`cartographer_mimics:mimic_facing_north`, `cartographer_mimics:mimic_facing_east`, `cartographer_mimics:mimic_facing_south`, `cartographer_mimics:mimic_facing_west`

Ensure both "Show Bounding Box" and "Include Entities" are on (click on buttons to set them both to "ON"). Then click "LOAD" on the right side of the interface to show the bounding box. The outlined box will be the space the mimic occupies. The location can be changed by modifying the numbers in the "Relative Position" boxes. (X, Y, and Z respectively). Click "LOAD" again to create the mimic within the bounding box. Mimics generate "deactivated" with a red stained glass above the trapped chest.

## Removing a Mimic
A mimic can be removed by simply breaking the red stained glass and the chest. When in Peaceful Mode, the mimic will instantly despawn. After the mimic despawns, run /reload to reset the Mimic drop system.

## Placing items in a Mimic
A mimic can be given items to drop by placing them inside the trapped chest. Any items inside the trapped chest when the mimic spawns will be dropped on its death.

## Arming a Mimic
A mimic can be armed by removing the red stained glass above it. This will allow the mimic to spawn when the trapped chest is broken, shot at, or opened by a player not in creative mode. Armed Mimics can still be opened by players in creative mode, allowing a user to update the drops of the Mimic.

# Mimic Information

## Description
Mimics are undead enemies that disguise themselves as chests. When provoked by breaking them, shooting them, or opening them, they will attack the nearest player. Defeated Mimics will drop whatever prizes they were hiding on death.

## Stats
**Health:** 120 (60 Hearts)

**Armor:** 0 (default)

**Resistances:** 48% Damage Resistance to Projectiles

**Attack Strength (Melee):** 10 (default)

**Speed:** 0.25 (default) [same as Wither Skeleton]

**Height:** 2.5 Blocks

**Abilities:** Hookshot

## Drops
Mimics will drop whatever was in the chest disguise they initially have upon death. Additionally, they have a 10% chance of dropping a Mimic Head. The initial contents of the chest are dropped in a "Mimic Carcass" (a non-trapped chest).

## Behavior
Mimics will remain passive in their chest disguise until disturbed. If a player disturbs the Mimic by opening the chest disguise, it will emerge, and angrily snap at the player. This attack deals 6 magic damage and inflicts a severe hunger and slowing effect for a very short duration. If the Mimic is disturbed by the disguise being broken, or by being shot at with an arrow, it will instead awaken stunned for 2 seconds, with 1/6 of it's health already drained.

Mimics can be opened without disturbing them by having the Invisibility effect, or by wearing a Mimic Head.

While a Mimic is hostile, nearby players will be able to see its health with a boss bar.

When a Mimic drops beneath 50% health, it will become "enraged". Enraged Mimics lose the Hookshot ability and gain the Charge ability and Breaker passive instead. Additionally, the Mimic will gain permanent 20% Attack Damage, permanent 20% Knockback Resistance, and 5 seconds of Speed I. While enraged, mimics will passively heal 4 health every 5 seconds.

## Scaling
Mimics will scale their armor, attack damage, and knockback resistance based on the player's armor value. Mimics can gain up to 100% damage, 80% damage resistance (from armor, 0 toughness), and 50% knockback resistance depending on the power level of the nearest player to the Mimic when it is disturbed.