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

**Effect:** The enemy laughs, and after a brief delay, teleports directly behind the nearest player. After teleporting, the enemy cannot move or attack for 0.75 seconds, and moves at reduced speed and deals reduced damage for 0.75 additional seconds after.

### Augmenter
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["augmenter","has_active"]}`

**Cooldown:** 20 Seconds

**Effect:** The enemy charges up power, and after a delay, applies Speed II, Strength II, and Resistance II to the three hostile mobs closest to it. The Augmenter's speed and damage are reduced while charging.

### Charge
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["charge","has_active"]}`

**Cooldown:** 8 Seconds

**Effect:** The enemy roars, and after a brief delay, charges in a straight line in the direction its facing. Players standing in the enemy's path are run over, taking 10 damage. The charge path is visible as the enemy prepares the attack. Charge will break blocks while the enemy moves.

### Cloaker
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["cloaker","has_active"]}`

**Cooldown:** 15 Seconds

**Effect:** The enemy charges up power, and after a delay, applies 12 seconds of Cloaked to all hostile mobs within 15 blocks. The Cloaker's speed and damage are reduced while charging.

_This ability will only work properly with Custom Statuses installed!_

### Disarm
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["disarm","has_active"]}`

**Cooldown:** 10 Seconds

**Effect:** The mob laughs and after a brief delay, attacks the area in front of it. When it does, if it hits an enemy, it deals 4 damage and blinds them for 1 second. The mob will copy the weapon the player is currently holding, lose Disarm, and trade for a different mob ability based on the item copied.

### Duplicator
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["duplicator","has_active"]}`

**Cooldown:** 20 Seconds

**Effect:** The enemy shouts, and after a brief delay, creates an exact copy of itself. These copies replicate held items and armor. Copies are spawned with 50% the remaining health of the mob and vanish after existing for 18 seconds. When duplicates are killed (not vanished), they deal 4 damage to all entities (including players) within 2 blocks.

**Additional Parameters:**
`mitosis` tag allows duplicates to duplicate themselves, and prevents them from despawning.

`triple`, `quadruple`, and `quintuple` create 2, 3, or 4 copies, instead of 1.

### Fireball
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["fireball","has_active"]}`

**Cooldown:** 10 Seconds

**Effect:** The enemy charges up, and after a delay, shoots a fireball aimed at the nearest player. When the projectile collides with a block, it explodes. The projectile deals equivalent damage and destruction to a Ghast fireball.

### Flame Nova
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["flame_nova","has_active"]}`

**Cooldown:** 10 Seconds

**Effect:** The enemy charges up, and after a delay, releases a burst of flames all around it. Players within the burst take 8 damage, and the ground they are standing on is set on fire. While charging, the enemy's speed and damage are reduced.

### Frost Nova
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["frost_nova","has_active"]}`

**Cooldown:** 10 Seconds

**Effect:** The enemy charges up, and after a delay, releases a burst of snow all around it. Players within the burst take 8 damage, and are inflicted with 3 seconds of Slowness III. While charging, the enemy's speed and damage are reduced.

### Healer
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["healer","has_active"]}`

**Cooldown:** 15 Seconds

**Effect:** The enemy charges up, and after a long delay, heals all enemies within 10 blocks 8 health. While charging, the enemy's speed and damage are reduced.

### Hookshot
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["hookshot","has_active"]}`

**Cooldown:** 8 Seconds

**Effect:** The enemy laughs, and winds up an attack. After a brief delay, the enemy launches a hook projectile. Players caught by the hook projectile take 4 damage, and are dragged directly in front of the mob. After capturing a player, the mob cannot attack for 1 second. The path the hook is going to travel on can be seen during the windup.

### Laser
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["laser","has_active"]}`

**Cooldown:** 12 Seconds

**Effect:** The enemy becomes immobile, and channels a laser at the nearest player. At the end of the channel, the laser casts an explosion at the end of it, dealing 18 splash damage and knocking entities back. The laser can be blocked by moving out of line of sight of the enemy, exploding instead at the obstruction. The explosion can break blocks.

### Magic Missile
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["magic_missile","has_active"]}`

**Cooldown:** 10 Seconds

**Effect:** The enemy becomes immobile, and charges up. After a delay, the enemy creates a Magic Missile projectile, which chases after players. The missile chases after the target. When it collides with a block or player, it explodes, dealing 8 damage to nearby entities. After exploding, it leaves a cloud of temporary miasma, which inflicts 8 seconds of Wither II.

### Smash
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["smash","has_active"]}`

**Cooldown:** 10 Seconds

**Effect:** The enemy growls and leaps forwards into the air. When it lands, it smashes the ground around it, dealing 8 damage to players caught in the blast.

**Additional Parameters:**
`recast` and `rerecast` can be added to the mob to make it attack with successive smashes (1 or 2 additional).

### Soulfire Nova
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["soulfire_nova","has_active"]}`

**Cooldown:** 10 Seconds

**Effect:** The enemy charges up, and after a delay, releases a burst of soul flames all around it. Players within the burst take 8 damage, and if a player is hit, the casting mob heals 8 health. While charging, the enemy's speed and damage are reduced.

### Sweep
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["sweep","has_active"]}`

**Cooldown:** 6 Seconds

**Effect:** The enemy pauses and readies an attack. After a very brief delay, it slashes a cone in front and around it, dealing 6 damage, and moving forwards with the attack.

**Additional Parameters:**
`recast` and `rerecast` tags can be added to the mob to make it attack with successive sweeps (1 or 2 additional).

`mobile` tag can be added to make the mob move additional distance with the attack.

`unstoppable` tag makes the mob sweep in the same direction on each recast, instead of immediately aiming the next sweep at the player.

### Trapper
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["trapper","has_active"]}`

**Cooldown:** 10 Seconds

**Effect:** The enemy charges up, and after a delay, releases a cone burst of 5 trap projectiles aimed behind the player. These projectiles arm when they hit the ground, creating fields of Slowness III and Instant Damage I.

### Venom Nova
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["venom_nova","has_active"]}`

**Cooldown:** 10 Seconds

**Effect:** The enemy charges up, and after a delay, releases a toxic cloud around it. Players within the burst take 8 damage and are inflicted with Poison I for 15 seconds. While charging, the enemy's speed and damage are reduced.

### Wind Nova
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["wind_nova","has_active"]}`

**Cooldown:** 10 Seconds

**Effect:** The enemy charges up, and after a delay, releases a burst of wind around it. Players within the burst take 8 damage and are launched into the air. While charging, the enemy's speed and damage are reduced.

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

`summon zombie ~ ~1 ~ {Tags:["corpse_crawler_spider"]}`

**Effect:** When the enemy dies, they drop 2-4 eggs where they die. After a short time, these eggs hatch into Corpse Crawlers. The eggs can be destroyed by attacks. Corpse Crawlers can be zombies, husks, drowned, piglins, zoglins, cave spiders, or bees. Corpse Crawlers are baby variants (with the exception of bees and cave spiders) with reduced health and speed.

### Exalted
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["exalted"]}`

**Effect:** When the mob dies, it drops a soul near its position and leaves its weapon at it's death pile. The mob's soul will be placed within 12 blocks of the dropped weapon. It will move towards the nearest weapon to "reclaim" it. If the soul manages to reclaim the weapon (stands on the weapon for 4 seconds) the entity will be respawned in its default spawn state.

### Parting Gift
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["parting_gift"]}`

**Effect:** When the enemy dies, they drop a block of ignited TNT where they die. The TNT has a fuse of 5 seconds.

### Pyromania
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["pyromania"]}`

**Effect:** When the enemy dies, they create a lava shulker where they die. After a couple seconds, the lava shulker will create lava and fire around it, despawning. The lava shulker can be destroyed by placing a block on it.

### Spectral
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["spectral"]}`

**Effect:** When the enemy dies, they spawn in a Spectre where they die. Spectres are powerful undead and humanoid entities with high stats and custom abilities.

### Brutal Blood
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["brutal_blood"]}`

**Effect:** When the enemy dies, all enemies within 16 blocks gain +10% Melee Attack Damage, and are healed for 4 health. This buff can stack up to +100% Attack Damage.

### Relentless Blood
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["relentless_blood"]}`

**Effect:** When the enemy dies, nearby mobs gain +5% Speed and are healed for 4 health. This buff can stack up to +50% Speed.

### Devious Blood
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["devious_blood"]}`

**Effect:** When the enemy dies, all enemies within 16 blocks gain +30% Cooldown Reduction, and are healed for 4 health. This buff can stack up to +300% Cooldown Reduction. If an enemy has no active ability, it gains a Relentless stack (movement speed) instead.

### Sacrificial Blood
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["sacrificial_blood"]}`

**Effect:** When the enemy dies, nearby mobs gain 1 Absorption Shielding and are healed for 4 health. Each time an entity receives an Absorption Shielding from Sacrificial Blood, the Shielding they receive is +1 additional Absorption Shielding.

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

**Effect:** The enemy either counters ranged or melee attacks. The damage from that attack type is reduced by 50%, and when an attack of that type is received, the enemy is stunned for 0.5 seconds, and has their movement speed and damage reduced for 2 seconds. The attacker takes 50% of the total un-mitigated damage they inflicted on the enemy.

### Quiver
**Custom Tag:** `summon skeleton ~ ~1 ~ {Tags:["quiver"]}`

**Effect:** A passive unique to skeleton enemies. The skeleton with this ability will swap its offhand with various tipped and normal arrows every 5 seconds.

# Vanilla Additions
Cartographer: Mob Abilities adds additions to mobs as well that are not abilities, but modifications to Minecraft and mobs.

## Invulnerability Popups
With Mob Abilities installed, mobs with Resistance 5 will create blocking sounds, and create "Invulnerable" popups when they receive damage.