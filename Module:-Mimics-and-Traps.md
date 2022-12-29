**Mimics** is a module provided in Cartographer. It adds a new mob type (The Mimic) into the game, which poses as a chest, and awakens when a player opens it or breaks it.

_Mimics requires Cartographer: Mob Abilities in order to function properly!_

***

# Setup

## Placing a Mimic
A mimic can be placed by standing on top of a trapped chest and running the function.
```/function cartographer_mimics:promote_to_mimic```
This will setup the necessary entities and blocks for the mimic.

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

# Colossus Information

## Placing a Colossus
A mimic can be placed by standing on top of a spawner and running the function.
```/function cartographer_mimics:promote_to_colossus/pride```
This will setup the necessary entities for the colossus.

The subfunction (pride in the above example) can be changed to make the Colossus a different type. (Pride, Wrath, Gluttony, Greed, Sloth, Envy, and Lust are the available options)

## Colossus Behavior
Colossus are spawned in when their corresponding spawner is broken. After a couple seconds and a brief animation, they will appear at the location of the spawner, and target the nearest player.

Like Mimics, Colossus enrage when dropped beneath 50% health. Colossus enemies do not heal when enraged, and their abilities and patterns change. However, each Colossus changes differently when Enraged.

## Scaling
Colossus will scale like Mimics, but to less severe degree. Their attack damage grows (less than mimics) and their armor and knockback resistance grow the same as mimics.

## Colossus Types
Colossus have 7 types which exist, based off the Seven Deadly Sins. Each one is a unique mob with unique behavior.

### Envy
**Health:** 200 (100 Hearts)

**Resistances:** 40% Damage Resistance to Projectiles

**Base Mob:** Skeleton (Bow)

**Notable Stats:** 25% Innate Knockback Resistance

**Ability List:** Horrifying Trait, Nova, Shoots Grenades (instead of Arrows), Warping (after Nova)

**Enrage:** Gains Sidearm after Nova, Passively Strafes, Can Break Blocks. Gains 2 minutes of Speed III and Strength I (Grenades will do more damage).

### Gluttony
**Health:** 200 (100 Hearts)

**Resistances:** 40% Damage Resistance to Projectiles

**Base Mob:** Slime

**Notable Stats:** None

**Ability List:** Charge (when hit), Grows In Size When Hit

**Enrage:** Accelerates Charge (Gains 1 Charge Recast), Can Break Blocks, Gains 30 Seconds of Speed I

### Greed
**Health:** 50 (25 Hearts)

**Resistances:** 40% Damage Resistance to Projectiles

**Base Mob:** Bee (No Poison Inflict, No Stinger Death)

**Notable Stats:** None

**Ability List:** Duplicator (5x) with Aftershock

**Enrage:** Itself and future Duplicates gain Acrobatic Passive Gap Close, Can Break Blocks

### Lust
**Health:** 200 (100 Hearts)

**Resistances:** 40% Damage Resistance to Projectiles

**Base Mob:** Evoker

**Notable Stats:** Increased Speed for Evoker

**Ability List:** Hookshot with Evocative, Summons Custom Minions instead of Vexes. (Minions inflict Slowing Debuff)

**Enrage:** All attacks inflict Cursing trait. Gains Sidearm After Hookshot with Grenade, Can Break Blocks

### Pride
**Health:** 200 (100 Hearts)

**Resistances:** 40% Damage Resistance to Projectiles

**Base Mob:** Iron Golem

**Notable Stats:** None

**Ability List:** Acrobatic (Gap Closer) Zephyrous Smash, Touch

**Enrage:** Sidearm After Smash Attack (Zephyrous Grenade), Acrobatic Gap Close Passive, Gains Speed II for 10 seconds, Can Break Blocks

### Sloth
**Health:** 200 (100 Hearts)

**Resistances:** None

**Base Mob:** Enderman

**Notable Stats:** Reduced Speed

**Ability List:** Augmenter, Alchemist (Heavy Slow Effect)

**Enrage:** Replaces Augmenter for Orbit (With Inner and Outer Ring), Gains Slowness I for 2 minutes. Gains Sidearm After (Arrow, Touch), Can Break Blocks. [Ability Haste and Damage is reduced while enraged]

### Wrath
**Health:** 100 (50 Hearts)

**Resistances:** 40% Damage Resistance to Projectiles

**Base Mob:** Charged Creeper (slightly nerfed - 4 total explosion radius)

**Notable Stats:** None

**Ability List:** Hookshot, Resummons when Explode (Spectral + Deathbomb)

**Enrage:** [Always Resummons Enraged] - Trades Hookshot for Sidearm (Overloading Needle) - Gains 90 seconds of Speed I

# Slower Spawners
Slower Spawners is an option that can be enabled (off by default). When enabled, players receive Mining Fatigue I / II / III when trying to mine a spawner that is directly above Obsidian / Reinforced Deepslate / or Bedrock (respectively). This means spawners on top of those blocks will take longer to break (or in Bedrock's case, be borderline unbreakable).