**Mob Abilities** is a module provided in Cartographer. It adds custom ability attacks which can be applied to mobs, which makes them more dangerous. This wiki page will explain what each ability does, as well as how to apply abilities to mobs.
# Getting Started
Before getting started with mob abilities, it is important to set the scoreboard objective "helper_diff" to either 1, 2, 3, 4, or 5. Short for "Helper Difficulty" this is a scoreboard that controls how frequently mobs can use abilities, and how many mobs can use abilities at the same time. The higher the value is set, the more frequently mobs can attack with their custom abilities. A score of 1 is balanced around Easy difficulty, 2 for Normal difficulty, and 3 for Hard difficulty. While scores 4 and 5 exist, they are not recommended, nor balanced around.

The number of attacks that can occur in quick succession is equal to the helper_diff score. So with a helper difficulty score of 2, only 2 attacks can be used in quick succession.

In multiplayer, this value scales per nearby player. If 2 players are grouped together, nearby mobs can cast up to 4 abilities in quick succession.

# Applying A Custom Ability to a Mob
To apply a custom ability to a mob, it simply needs to be given an entity tag corresponding to the ability's name.

Additionally, if it is an "active" ability, it will need to be given the tag "has_active".

Examples:

`summon zombie ~ ~1 ~ {Tags:["breaker"]}` summons a basic zombie with the "breaker" ability.

`summon zombie ~ ~1 ~ {Tags:["flame_nova","has_active"]}` summons a basic zombie with the "flame nova" ability. ("has_active" must also be applied, as this is an active ability.)

A mob may only have one "Active" ability at a time.
A mob may also only have one "Death" ability at a time.
A mob can have as many "Passive" abilities as you want.

# Abilities
## Active
Active abilities are abilities that have a cooldown and telegraphed attack. While enemies are telegraphing an active ability, they receive Glowing.

A mob will only use its active attack if the cooldown is finished, and if there is a nearby player in **Survival** mode. ("Nearby" is dependent on the ability, but in all cases, "nearby" exceeds the range of the attack.) When a mob checks if it can use an ability, it also checks if it can see the player. If it cannot see the nearest player (the target) it will not begin the attack.

### Ambush
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["ambush","has_active"]}`

**Cooldown:** 10 Seconds

**Effect:** The enemy laughs, and after a brief delay, teleports directly behind the nearest player. After teleporting, the enemy cannot move or attack for 1 second.

### Augmenter
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["augmenter","has_active"]}`

**Cooldown:** 20 Seconds

**Effect:** The enemy charges up power, and after a delay, applies Speed II, Strength II, and Resistance II to the three hostile mobs closest to it. The Augmenter is inflicted with Immobility (ground based mobs cannot move) while charging.

### Charge
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["charge","has_active"]}`

**Cooldown:** 8 Seconds

**Effect:** The enemy roars, and after a brief delay, charges in a straight line in the direction its facing. Players standing in the enemy's path are run over, taking 10 damage. The charge path is visible as the enemy prepares the attack.

### Cloaker
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["cloaker","has_active"]}`

**Cooldown:** 15 Seconds

**Effect:** The enemy charges up power, and after a delay, applies 12 seconds of Cloaked to all hostile mobs within 15 blocks.

_This ability will only work properly with Custom Statuses installed!_

### Disarm
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["disarm","has_active"]}`

**Cooldown:** 10 Seconds

**Effect:** The enemy laughs, and after a brief delay, attacks the area directly in front of it. Players caught in this attack take 7 damage, and drop the item they are holding in their main hand on the ground. The dropped item glows until picked up.

### Duplicator
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["duplicator","has_active"]}`

**Cooldown:** 20 Seconds

**Effect:** The enemy shouts, and after a brief delay, creates two copies of itself. These copies replicate held items and armor. Copies are spawned with 5 health and vanish after existing for 10 seconds. Currently, only Zombies, Husks, Drowned, Skeletons, Strays, Wither Skeletons, Pillagers, Vindicators, Piglins, Creepers, Spiders, and Cave Spiders can have Duplicator.

### Fireball
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["fireball","has_active"]}`

**Cooldown:** 10 Seconds

**Effect:** The enemy charges up, and after a delay, shoots a fireball aimed at the nearest player. When the projectile collides with a block, it explodes. The projectile deals equivalent damage and destruction to a Ghast fireball.

### Flame Nova
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["flame_nova","has_active"]}`

**Cooldown:** 10 Seconds

**Effect:** The enemy charges up, and after a delay, releases a burst of flames all around it. Players within the burst take 8 damage, and the ground they are standing on is set on fire.

### Frost Nova
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["frost_nova","has_active"]}`

**Cooldown:** 10 Seconds

**Effect:** The enemy charges up, and after a delay, releases a burst of snow all around it. Players within the burst take 8 damage, and are inflicted with 3 seconds of Slowness III.

### Healer
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["healer","has_active"]}`

**Cooldown:** 15 Seconds

**Effect:** The enemy charges up, and after a long delay, heals all enemies within 10 blocks 8 health. The Healer is inflicted with Immobility (ground based mobs cannot move) while charging.

### Hookshot
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["hookshot","has_active"]}`

**Cooldown:** 8 Seconds

**Effect:** The enemy laughs, and winds up an attack. After a brief delay, the enemy launches a hook projectile. Players caught by the hook projectile take 2 damage, and are dragged directly in front of the mob. After capturing a player, the mob cannot attack for 1 second. The path the hook is going to travel on can be seen during the windup.

### Laser
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["laser","has_active"]}`

**Cooldown:** 12 Seconds

**Effect:** The enemy becomes immobile, and channels a laser at the nearest player. At the end of the channel, the laser casts an explosion at the end of it, dealing 18 splash damage and knocking entities back. The laser can be blocked by moving out of line of sight of the enemy, exploding instead at the obstruction. The explosion can break blocks.

### Magic Missile
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["magic_missile","has_active"]}`

**Cooldown:** 10 Seconds

**Effect:** The enemy becomes immobile, and charges up. After a delay, the enemy creates a Magic Missile projectile, which chases after players. The missile moves faster the further it is from its target, and homes after the target with perfect accuracy. When it collides with a block or player, it explodes, dealing 8 damage.

### Smash
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["smash","has_active"]}`

**Cooldown:** 10 Seconds

**Effect:** The enemy growls and leaps into the air. When it lands, it smashes the ground in front of it, dealing 10 damage to players caught in the blast, and inflicting them with Slowness III for 5 seconds.

### Soulfire Nova
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["soulfire_nova","has_active"]}`

**Cooldown:** 10 Seconds

**Effect:** The enemy charges up, and after a delay, releases a burst of soul flames all around it. Players within the burst take 8 damage, and if a player is hit, the casting mob heals 8 health.

### Sweep
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["sweep","has_active"]}`

**Cooldown:** 10 Seconds

**Effect:** The enemy pauses and readies an attack. After a brief delay, it slashes a wide arc in front and around it, dealing 8 damage, and inflicting Weakness III for 5 seconds.

### Trapper
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["trapper","has_active"]}`

**Cooldown:** 10 Seconds

**Effect:** The enemy charges up, and after a delay, releases a cone burst of 5 trap projectiles aimed behind the player. These projectiles arm when they hit the ground, creating fields of Slowness III and Instant Damage I.

### Venom Nova
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["venom_nova","has_active"]}`

**Cooldown:** 10 Seconds

**Effect:** The enemy charges up, and after a delay, releases a toxic cloud around it. Players within the burst take 8 damage and are inflicted with Poison I for 15 seconds.

### Wind Nova
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["wind_nova","has_active"]}`

**Cooldown:** 10 Seconds

**Effect:** The enemy charges up, and after a delay, releases a burst of wind around it. Players within the burst take 8 damage and are launched into the air.

### Webshot
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["webshot","has_active"]}`

**Cooldown:** 8 Seconds

**Effect:** The enemy briefly becomes immobile, and after a brief delay, fires a string of web at the player. Players hit by the web are dealt 6 damage, and cobweb is placed at their feet. The web path is visible before it is fired.

### Wither Storm
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["wither_storm","has_active"]}`

**Cooldown:** 20 Seconds

**Effect:** The enemy briefly becomes immobile and blind. After a lengthy charge, it releases a surge of wither skulls, which are rained down around nearby players.

## Death
Death abilities are abilities that trigger when the enemy is killed. Enemies with Death abilities do not drop items.

### Corpse Crawler
**Custom Tags:** `summon zombie ~ ~1 ~ {Tags:["corpse_crawler"]}`

`summon zombie ~ ~1 ~ {Tags:["corpse_crawler_husk"]}`

`summon zombie ~ ~1 ~ {Tags:["corpse_crawler_drowned"]}`

`summon zombie ~ ~1 ~ {Tags:["corpse_crawler_piglin"]}`

`summon zombie ~ ~1 ~ {Tags:["corpse_crawler_zoglin"]}`

`summon zombie ~ ~1 ~ {Tags:["corpse_crawler_bee"]}`

**Effect:** When the enemy dies, they spawn 3 **Corpse Crawlers** where they die. Corpse Crawlers can be zombies, husks, drowned, piglins, zoglins, or bees. Corpse Crawlers are baby variants (with the exception of bees) with reduced health and speed.

### Exalted
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["exalted"]}`

**Effect:** When the enemy dies, they spawn in an Exalted where they die. Exalted are undead enemies with high attack damage, slow movement speed, and the "Charge" active ability.

### Parting Gift
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["parting_gift"]}`

**Effect:** When the enemy dies, they drop a block of ignited TNT where they die. The TNT has a fuse of 4 seconds.

### Pyromania
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["pyromania"]}`

**Effect:** When the enemy dies, they drop a lava source block where they die.

### Spectral
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["spectral"]}`

**Effect:** When the enemy dies, they spawn in a Spectre where they die. Spectres are high damage enemies, faster movement speed, and the "Ambush" ability.

### Brutal Blood
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["brutal_blood"]}`

**Effect:** When the enemy dies, all enemies within 16 blocks gain +1 Melee Attack Damage, and are healed 4 health. This buff can stack, but caps at +5 Attack Damage.

### Relentless Blood
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["relentless_blood"]}`

**Effect:** When the enemy dies, all enemies within 16 blocks gain +10% Movement Sppeed, and are healed 4 health. This buff can stack, but caps at +50% Movement Speed.

### Devious Blood
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["devious_blood"]}`

**Effect:** When the enemy dies, all enemies within 16 blocks have their cooldown reset, and are healed 4 health. If an enemy would have their cooldown reset, but they do not have an active ability, they instead receive 10 seconds of Speed I.

### Sacrificial Blood
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["sacrificial_blood"]}`

**Effect:** When the enemy dies, all enemies within 16 blocks gain a 4 health Absorption shield, and are healed 4 health. Absorption Shields cannot be stacked.

## Passive
Passive abilities are abilities that trigger and affect the enemy at all times.

### Breaker
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["breaker"]}`

**Effect:** The enemy periodically breaks blocks adjacent to it. It cannot break indestructible blocks (such as Bedrock).

### Enderport
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["enderport"]}`

**Effect:** The enemy teleports to a random nearby location when a projectile passes near them. When they teleport, they receive 8 seconds of Speed 2 and Strength 2.

### Permacloak
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["permacloak"]}`

**Effect:** The enemy will apply Cloaked to themselves for 5 seconds every 5 seconds.

_This will not work properly without Custom Statuses installed!_

### Reflect
**Custom Tags:** `summon zombie ~ ~1 ~ {Tags:["reflect_ranged"]}` `summon zombie ~ ~1 ~ {Tags:["reflect_melee"]}`

**Effect:** The enemy enters a defensive stance based on how close players are. While in this defensive stance, enemies take 80% less damage, move much slower, and repel attacks back at the attacker, dealing 5 damage to the attacker. While in this stance, the enemy holds a unique shield to signify the stance.

**Reflect Ranged** makes the enemy enter this defensive stance if there are no players within 6 blocks of the enemy.

**Reflect Melee** makes the enemy enter this defensive stance if there is any player within 6 blocks of the enemy.

### Quiver
**Custom Tag:** `summon skeleton ~ ~1 ~ {Tags:["quiver"]}`

**Effect:** A passive unique to skeleton enemies. The skeleton with this ability will swap its offhand with various tipped and normal arrows every 5 seconds.

# Vanilla Additions
Cartographer: Mob Abilities adds additions to mobs as well that are not abilities, but modifications to Minecraft and mobs.

## Invulnerability Popups
With Mob Abilities installed, mobs with Resistance 5 will create blocking sounds, and create "Invulnerable" popups when they receive damage.