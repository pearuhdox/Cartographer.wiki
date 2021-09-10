**Mob Abilities** is a module provided in Cartographer. It adds custom ability attacks which can be applied to mobs, which makes them more dangerous. This wiki page will explain what each ability does, as well as how to apply abilities to mobs.

# Applying A Custom Ability to a Mob
To apply a custom ability to a mob, it simply needs to be given an entity tag corresponding to the ability's name.

Additionally, if it is an "active" ability, it will need to be given the tag "ca.has_active".

Examples:

`summon zombie ~ ~1 ~ {Tags:["ca.breaker"]}` summons a basic zombie with the "breaker" ability.

`summon zombie ~ ~1 ~ {Tags:["ca.nova","ca.has_active"]}` summons a basic zombie with the "nova" ability. ("ca.has_active" must also be applied, as this is an active ability.)

A mob may only have one "Active" ability at a time.
A mob may also only have one "Death" ability at a time.
A mob can have as many "Passive" abilities as you want. (With obvious incompatibilities)

# Abilities
## Active
Active abilities are abilities that have a cooldown and telegraphed attack. While enemies are telegraphing an active ability, they receive Glowing.

A mob will only use its active attack if the cooldown is finished, and if there is a nearby player in **Survival** mode. ("Nearby" is dependent on the ability, but in all cases, "nearby" exceeds the range of the attack.) When a mob checks if it can use an ability, it also checks if it can see the player. If it cannot see the nearest player (the target) it will not begin the attack.

### Ambush
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["ca.ambush","ca.has_active"]}`

**Cooldown:** 10 Seconds

**Effect:** The enemy laughs, and after a brief delay, teleports directly behind the nearest player. After teleporting, the enemy cannot move or attack for 0.75 seconds, and moves at reduced speed and deals reduced damage for 0.75 additional seconds after.

### Augmenter
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["ca.augmenter","ca.has_active"]}`

**Cooldown:** 20 Seconds

**Effect:** The enemy charges up power, and after a delay, applies Speed II, Strength II, and Resistance II to the three hostile mobs closest to it. The Augmenter's speed and damage are reduced while charging.

### Charge
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["ca.charge","ca.has_active"]}`

**Cooldown:** 8 Seconds

**Effect:** The enemy roars, and after a brief delay, charges in a straight line in the direction its facing. Players standing in the enemy's path are run over, taking 10 damage. The charge path is visible as the enemy prepares the attack. Charge will break blocks while the enemy moves.

### Cloaker
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["ca.cloaker","ca.has_active"]}`

**Cooldown:** 15 Seconds

**Effect:** The enemy charges up power, and after a delay, applies 12 seconds of Cloaked to all hostile mobs within 15 blocks. The Cloaker's speed and damage are reduced while charging.

_This ability will only work properly with Custom Statuses installed!_

### Disarm
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["ca.disarm","ca.has_active"]}`

**Cooldown:** 10 Seconds

**Effect:** The mob laughs and after a brief delay, attacks the area in front of it. When it does, if it hits an enemy, it deals 4 damage and blinds them for 1 second. The mob will copy the weapon the player is currently holding, lose Disarm, and trade for a different mob ability based on the item copied.

### Duplicator
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["ca.duplicator","ca.has_active"]}`

**Cooldown:** 20 Seconds

**Effect:** The enemy shouts, and after a brief delay, creates an exact copy of itself. These copies replicate held items and armor. Copies are spawned with 50% the remaining health of the mob and vanish after existing for 18 seconds. When duplicates are killed (not vanished), they deal 4 damage to all entities (including players) within 2 blocks.

**Additional Parameters:**
`mitosis` tag allows duplicates to duplicate themselves, and prevents them from despawning.

`triple`, `quadruple`, and `quintuple` create 2, 3, or 4 copies, instead of 1.

### Nova
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["ca.nova","ca.has_active"]}`

**Cooldown:** 10 Seconds

**Effect:** The enemy charges up, and after a delay, releases a burst of flames all around it. Players within the burst take 8 damage, and the ground they are standing on is set on fire. While charging, the enemy's speed and damage are reduced.

### Healer
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["ca.healer","ca.has_active"]}`

**Cooldown:** 15 Seconds

**Effect:** The enemy charges up, and after a long delay, heals the nearest 3 enemies within 10 blocks 8 health. While charging, the enemy's speed and damage are reduced.

### Hookshot
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["ca.hookshot","ca.has_active"]}`

**Cooldown:** 8 Seconds

**Effect:** The enemy laughs, and winds up an attack. After a brief delay, the enemy launches a hook projectile. Players caught by the hook projectile take 4 damage, and are dragged directly in front of the mob. After capturing a player, the mob cannot attack for 1 second. The path the hook is going to travel on can be seen during the windup.

### Laser
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["ca.laser","ca.has_active"]}`

**Cooldown:** 12 Seconds

**Effect:** The enemy becomes immobile, and channels a laser at the nearest player. At the end of the channel, the laser casts an explosion at the end of it, dealing 18 splash damage and knocking entities back. The laser can be blocked by moving out of line of sight of the enemy, exploding instead at the obstruction. The explosion can break blocks.

### Magic Missile
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["ca.magic_missile","ca.has_active"]}`

**Cooldown:** 10 Seconds

**Effect:** The enemy becomes immobile, and charges up. After a delay, the enemy creates a Magic Missile projectile, which chases after players. The missile chases after the target. When it collides with a block or player, it explodes, dealing 8 damage to nearby entities. After exploding, it leaves a cloud of temporary miasma, which inflicts 8 seconds of Wither II.

### Smash
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["ca.smash","ca.has_active"]}`

**Cooldown:** 10 Seconds

**Effect:** The enemy growls and leaps forwards into the air. When it lands, it smashes the ground around it, dealing 8 damage to players caught in the blast.

**Additional Parameters:**
`recast` and `rerecast` can be added to the mob to make it attack with successive smashes (1 or 2 additional).

### Sweep
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["ca.sweep","ca.has_active"]}`

**Cooldown:** 6 Seconds

**Effect:** The enemy pauses and readies an attack. After a very brief delay, it slashes a cone in front and around it, dealing 6 damage, and moving forwards with the attack.

**Additional Parameters:**
`recast` and `rerecast` tags can be added to the mob to make it attack with successive sweeps (1 or 2 additional).

`mobile` tag can be added to make the mob move additional distance with the attack.

`unstoppable` tag makes the mob sweep in the same direction on each recast, instead of immediately aiming the next sweep at the player.

### Trapper
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["ca.trapper","ca.has_active"]}`

**Cooldown:** 10 Seconds

**Effect:** The enemy charges up, and after a delay, releases a cone burst of 5 trap projectiles aimed behind the player. These projectiles arm when they hit the ground, creating fields of Slowness III and Instant Damage I.

### Webshot
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["ca.webshot","ca.has_active"]}`

**Cooldown:** 8 Seconds

**Effect:** The enemy briefly becomes immobile, and after a brief delay, fires a string of web at the player. Players hit by the web are dealt 6 damage, and cobweb is placed at their feet. The web path is visible before it is fired.

### Wither Storm
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["ca.wither_storm","ca.has_active"]}`

**Cooldown:** 20 Seconds

**Effect:** The enemy briefly becomes immobile and blind. After a lengthy charge, it releases a surge of wither skulls, which are rained down around nearby players.

## Death
Death abilities are abilities that trigger when the enemy is killed. Enemies with Death abilities do not drop items.

### Corpse Crawler
**Custom Tags:** `summon zombie ~ ~1 ~ {Tags:["ca.corpse_crawler"]}`

`summon zombie ~ ~1 ~ {Tags:["ca.corpse_crawler_husk"]}`

`summon zombie ~ ~1 ~ {Tags:["ca.corpse_crawler_drowned"]}`

`summon zombie ~ ~1 ~ {Tags:["ca.corpse_crawler_piglin"]}`

`summon zombie ~ ~1 ~ {Tags:["ca.corpse_crawler_zoglin"]}`

`summon zombie ~ ~1 ~ {Tags:["ca.corpse_crawler_bee"]}`

`summon zombie ~ ~1 ~ {Tags:["ca.corpse_crawler_spider"]}`

**Effect:** When the enemy dies, they drop 2-4 eggs where they die. After a short time, these eggs hatch into Corpse Crawlers. The eggs can be destroyed by attacks. Corpse Crawlers can be zombies, husks, drowned, piglins, zoglins, cave spiders, or bees. Corpse Crawlers are baby variants (with the exception of bees and cave spiders) with reduced health and speed.

### Exalted
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["ca.exalted"]}`

**Effect:** When the mob dies, it drops a soul near its position and leaves its weapon at it's death pile. The mob's soul will be placed within 12 blocks of the dropped weapon. It will move towards the nearest weapon to "reclaim" it. If the soul manages to reclaim the weapon (stands on the weapon for 4 seconds) the entity will be respawned in its default spawn state.

### Parting Gift
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["ca.parting_gift"]}`

**Effect:** When the enemy dies, they drop a block of ignited TNT where they die. The TNT has a fuse of 5 seconds.

### Pyromania
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["ca.pyromania"]}`

**Effect:** When the enemy dies, they create a lava shulker where they die. After a couple seconds, the lava shulker will create lava and fire around it, despawning. The lava shulker can be destroyed by placing a block on it.

### Spectral
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["ca.spectral"]}`

**Effect:** When the enemy dies, they spawn in a Spectre where they die. Spectres are powerful entities with high stats and custom abilities.

### Brutal Blood
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["ca.brutal_blood"]}`

**Effect:** When the enemy dies, all enemies within 16 blocks gain +10% Melee Attack Damage, and are healed for 4 health. This buff can stack up to +100% Attack Damage.

### Relentless Blood
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["ca.relentless_blood"]}`

**Effect:** When the enemy dies, nearby mobs gain +5% Speed and are healed for 4 health. This buff can stack up to +50% Speed.

### Devious Blood
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["ca.devious_blood"]}`

**Effect:** When the enemy dies, all enemies within 16 blocks gain +30% Cooldown Reduction, and are healed for 4 health. This buff can stack up to +300% Cooldown Reduction. If an enemy has no active ability, it gains a Relentless stack (movement speed) instead.

### Sacrificial Blood
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["ca.sacrificial_blood"]}`

**Effect:** When the enemy dies, nearby mobs gain 1 Absorption Shielding and are healed for 4 health. Each time an entity receives an Absorption Shielding from Sacrificial Blood, the Shielding they receive is +1 additional Absorption Shielding.

## Passive
Passive abilities are abilities that trigger and affect the enemy at all times.

### Breaker
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["ca.breaker"]}`

**Effect:** The enemy periodically breaks blocks adjacent to it. It cannot break indestructible blocks (such as Bedrock).

### Enderport
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["ca.enderport"]}`

**Effect:** The enemy teleports to a random nearby location when a projectile passes near them. When they teleport, they receive 8 seconds of Speed 2 and Strength 2.

### Reflect
**Custom Tags:** `summon zombie ~ ~1 ~ {Tags:["ca.reflect_ranged"]}` `summon zombie ~ ~1 ~ {Tags:["ca.reflect_melee"]}`

**Effect:** The enemy either counters ranged or melee attacks. The damage from that attack type is reduced by 50%, and when an attack of that type is received, the enemy is stunned for 0.5 seconds, and has their movement speed and damage reduced for 2 seconds. The attacker takes 50% of the total un-mitigated damage they inflicted on the enemy.

## Projectile Based Passives

### Potion Bag
**Custom Tag:** `summon witch ~ ~1 ~ {Tags:["ca.potion_bag"]}`

**Effect:** A passive unique to Witches. The witch with this ability will throw custom potions instead of normal ones. Based on the hopper in its offhand, any potion thrown by the witch will randomly be replaced with one of the potions in the hopper. An empty slot means the witch throws a normal potion. Additionally, the any potion the witch drinks will be randomly reeplaced with one of the potions in a hopper on the witch's head slot. An empty slot means the witch drinks a normal potion.

### Quiver
**Custom Tag:** `summon skeleton ~ ~1 ~ {Tags:["ca.quiver"]}`

**Effect:** A passive unique to ranged enemies. The enemy with this ability will fire tipped and normal arrows from its offhand hopper. It will select one each time randomly, empty spaces counting as a normal arrow.

## Projectile Replace Passives (Armaments)

### Armament: Fire Charge
**Custom Tags:** `summon skeleton ~ ~1 ~ {Tags:["ca.shoot_fire_charge"]}`

**Effect:** Replaces the projectiles this mob shoots with fire charges.

### Armament: Fireball
**Custom Tags:** `summon skeleton ~ ~1 ~ {Tags:["ca.shoot_fireball"]}`

**Effect:** Replaces the projectiles this mob shoots with ghast fireballs.

### Armament: Potion
**Custom Tags:** `summon skeleton ~ ~1 ~ {Tags:["ca.shoot_potion"]}`

**Effect:** Replaces the projectiles this mob shoots with potions. The potion thrown is equal to the potion in the mob's offhand.

### Armament: Shulker Bullet
**Custom Tags:** `summon skeleton ~ ~1 ~ {Tags:["ca.shoot_shulker_bullet"]}`

**Effect:** Replaces the projectiles this mob shoots with Shulker Bullets. Shulker Bullets from these mobs do not inflict Levitation. However, they will inflict the _first_ potion effect on the item in the mob's offhand. (if it has one)

### Armament: Dragon Fireball
**Custom Tags:** `summon skeleton ~ ~1 ~ {Tags:["ca.shoot_dragon_fireball"]}`

**Effect:** Replaces the projectiles this mob shoots with fire charges.

### Armament: Wither Skull
**Custom Tags:** `summon skeleton ~ ~1 ~ {Tags:["ca.shoot_wither_skull"]}`

**Effect:** Replaces the projectiles this mob shoots with wither skulls.

## Potion Effect Passives (Skins)

### Fireskin
**Custom Tags:** `summon zombie ~ ~1 ~ {Tags:["ca.fireskin"]}`

**Effect:** Every 20 seconds, this mob receives Fire Resistance I for 20 seconds.

### Scaleskin
**Custom Tags:** `summon zombie ~ ~1 ~ {Tags:["ca.scaleskin"]}` `summon zombie ~ ~1 ~ {Tags:["ca.scaleskin_2"]}` `summon zombie ~ ~1 ~ {Tags:["ca.scaleskin_3"]}`

**Effect:** Every 20 seconds, this mob receives Regenertaion I/II/III for 20 seconds.

### Shimmerskin
**Custom Tags:** `summon zombie ~ ~1 ~ {Tags:["ca.shimmerskin"]}`

**Effect:** Every 20 seconds, this mob receives Cloaked (from Custom Statuses) for 20 seconds.

_This effect requires Custom Statuses to work properly._

### Shroudskin
**Custom Tags:** `summon zombie ~ ~1 ~ {Tags:["ca.shroudskin"]}`

**Effect:** Every 20 seconds, this mob receives Invisibility I for 20 seconds.

# Vanilla Additions
Cartographer - Mob Abilities adds additions to mobs as well that are not abilities, but modifications to Minecraft and mobs.

## Invulnerability Popups
With Mob Abilities installed, mobs with Resistance 5 will create blocking sounds, and create "Invulnerable" popups when they receive damage.