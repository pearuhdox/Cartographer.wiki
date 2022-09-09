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

**Effect:** The enemy roars, and after a brief delay, charges in a straight line in the direction its facing. Players standing in the enemy's path are run over, taking damage. The charge path is visible as the enemy prepares the attack. Charge will break blocks while the enemy moves.

**Damage:** 250% (of total Attack Damage)

### Cloaker
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["ca.cloaker","ca.has_active"]}`

**Cooldown:** 15 Seconds

**Effect:** The enemy charges up power, and after a delay, applies 12 seconds of Cloaked to all hostile mobs within 15 blocks. The Cloaker's speed and damage are reduced while charging.

_This ability will only work properly with Custom Statuses installed!_

### Duplicator
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["ca.duplicator","ca.has_active"]}`

**Cooldown:** 20 Seconds

**Effect:** The enemy shouts, and after a brief delay, creates an exact copy of itself. These copies replicate held items and armor. Copies are spawned with 50% the remaining health of the mob and vanish after existing for 18 seconds. When duplicates are killed (not vanished), they deal 4 damage to all entities (including players) within 2 blocks.

**Additional Parameters:**
`ca.mitosis` tag allows duplicates to duplicate themselves, and prevents them from despawning.

`ca.triple`, `ca.quadruple`, and `ca.quintuple` create 2, 3, or 4 copies, instead of 1.

### Grenadier
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["ca.grenadier","ca.has_active"]}`

**Cooldown:** 12 Seconds

**Effect:** The mob launches 3 grenade projectiles over the next 3 seconds. The projectiles are launched in the general direction of the nearest player and explode in a small radius when they touch the ground. The explosions deal damage to players, but not other mobs or blocks.

**Damage:** 200% (of total Attack Damage) per projectile. (3 Projectiles Total)

### Nova
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["ca.nova","ca.has_active"]}`

**Cooldown:** 10 Seconds

**Effect:** The enemy charges up, and after a delay, releases a burst of energy all around it. Players within the burst take damage. While charging, the enemy's speed and damage are reduced.

**Damage:** 200% (of total Attack Damage)

### Healer
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["ca.healer","ca.has_active"]}`

**Cooldown:** 15 Seconds

**Effect:** The enemy charges up, and after a long delay, heals the nearest 3 enemies within 10 blocks 8 health. While charging, the enemy's speed and damage are reduced.

### Hookshot
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["ca.hookshot","ca.has_active"]}`

**Cooldown:** 8 Seconds

**Effect:** The enemy laughs, and winds up an attack. After a brief delay, the enemy shoots a hook in the direction it is facing. Players caught by the hook projectile take damage and are hooked. Over the next 5 seconds or until the hookshot mob attacks the player with a basic attack, the hooked player is dragged towards the mob.

**Damage:** 50% (of total Attack Damage)

### Laser
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["ca.laser","ca.has_active"]}`

**Cooldown:** 12 Seconds

**Effect:** The enemy becomes immobile, and channels a laser at the nearest player. At the end of the channel, the laser casts an explosion at the end of it, dealing splash damage and knocking entities back. The laser can be blocked by moving out of line of sight of the enemy, exploding instead at the obstruction. The explosion can break blocks.

**Explosion Strength:** 1 + (1 per 8 Attack Damage) [Rounded Down to nearest Integer]

_The above metric is equivalent to any explosion in the game. For reference, 3 is a standard Creeper explosion._

### Magic Missile
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["ca.magic_missile","ca.has_active"]}`

**Cooldown:** 10 Seconds

**Effect:** The enemy becomes immobile, and charges up. After a delay, the enemy creates a Magic Missile projectile, which chases after players. The missile chases after the target. When it collides with a block, player, projectile, or melee attack, it explodes, dealing damage to nearby entities.

**Projectile Damage:** 6 + (3 per 8 Total Attack Damage)

### Needle
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["ca.needle","ca.has_active"]}`

**Cooldown:** 16 Seconds

**Effect:** The mob immediately launches 8 projectiles at the nearest player over the next 4 seconds. These projectiles travel in a straight path and are unaffected by gravity. They are blocked by walls and eventually despawn after traveling far enough. The mob launches these projectiles with decent but not perfect accuracy, and the projectiles travel at a moderately fast speed.

**Damage:** 100% (of total Attack Damage) per projectile. (8 Projectiles Total)

### Orbit
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["ca.orbit","ca.has_active"]}`

**Cooldown:** 16 Seconds

**Effect:** The mob charges and releases 2 orbs that orbit around it. These orbs deal contact damage to players that touch them, and apply any on hit traits when they do as well. The orbs last for 16 seconds around the mob.

**Additional Parameters:**
`ca.inner_ring` and `ca.outer_ring` can be added to the mob to make the orbs orbit in a closer or further radius than normal.

**Damage:** 100% (of total Attack Damage)

### Rift
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["ca.rift","ca.has_active"]}`

**Cooldown:** 12 Seconds

**Effect:** The mob charges and releases three damaging shockwaves that travel away from it (equally placed in a circle around the mob). These shockwaves do damage to players that are hit by them. Shockwaves will travel up/down gentle slopes.

**Damage:** 300% (of total Attack Damage)

### Smash
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["ca.smash","ca.has_active"]}`

**Cooldown:** 10 Seconds

**Effect:** The enemy growls and leaps forwards into the air. When it lands, it smashes the ground around it, dealing damage to players caught in the blast.

**Damage:** 200% (of total Attack Damage)

**Additional Parameters:**
`ca.recast` and `ca.rerecast` can be added to the mob to make it attack with successive smashes (1 or 2 additional).

### Sweep
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["ca.sweep","ca.has_active"]}`

**Cooldown:** 6 Seconds

**Effect:** The enemy pauses and readies an attack. After a very brief delay, it slashes a cone in front and around it, dealing damage, and moving forwards with the attack.

**Damage:** 150% (of total Attack Damage)

**Additional Parameters:**
`ca.recast` and `ca.rerecast` tags can be added to the mob to make it attack with successive sweeps (1 or 2 additional).

`ca.mobile` tag can be added to make the mob move additional distance with the attack.

`ca.unstoppable` tag makes the mob sweep in the same direction on each recast, instead of immediately aiming the next sweep at the player.

### Trapper
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["ca.trapper","ca.has_active"]}`

**Cooldown:** 10 Seconds

**Effect:** The enemy charges up, and after a delay, releases a cone burst of 5 trap projectiles aimed behind the player. These projectiles arm when they hit the ground, creating fields of Slowness and Instant Damage I.

**Slowness Scaling:** Slowness II (+1 Potency for every 4 Attack Damage)

### Webshot
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["ca.webshot","ca.has_active"]}`

**Cooldown:** 8 Seconds

**Effect:** The enemy briefly becomes immobile, and after a brief delay, fires a string of web at the player. Players hit by the web are dealt damage, and cobweb is placed at their feet. The web path is visible before it is fired.

**Damage:** 150% (of total Attack Damage)

### Wither Storm
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["ca.wither_storm","ca.has_active"]}`

**Cooldown:** 20 Seconds

**Effect:** The enemy briefly becomes immobile and blind. After a lengthy charge, it releases a surge of wither skulls, which are rained down around nearby players.

## Traits
Traits are addons to active abilities that add additional effects to an active attack. When a mob attacks with an active. Traits do not do something unless paired with an active ability or the "Touch" passive (see below)

## Stat Traits
Traits that modify stats on mobs (relating to abilities)

### Ability Damage
**Custom Tags:**
`summon zombie ~ ~1 ~ {Tags:["ca.ability_dmg+"]}`
`summon zombie ~ ~1 ~ {Tags:["ca.ability_dmg++"]}`
`summon zombie ~ ~1 ~ {Tags:["ca.ability_dmg-"]}`
`summon zombie ~ ~1 ~ {Tags:["ca.ability_dmg--"]}`

**Effect:** The mob deals increased or reduced ability damage.

*Ability Damage Plus:* 1.5x Ability Damage

*Ability Damage Plus Plus:* 2x Ability Damage

*Ability Damage Minus:* 0.75x Ability Damage

*Ability Damage Minus Minus:* 0.5x Ability Damage

### Ability Haste
**Custom Tags:** 
`summon zombie ~ ~1 ~ {Tags:["ca.ability_haste+"]}`
`summon zombie ~ ~1 ~ {Tags:["ca.ability_haste++"]}`
`summon zombie ~ ~1 ~ {Tags:["ca.ability_haste-"]}`
`summon zombie ~ ~1 ~ {Tags:["ca.ability_haste--"]}`

**Effect:** The mob has faster or slower cooldowns.

*Ability Haste Plus:* 25% Faster Cooldowns

*Ability Haste Plus Plus:* 50% Faster Cooldowns

*Ability Haste Minus:* 25% Slower Cooldowns

*Ability Haste Minus Minus:* 50% Slower Cooldowns


## Attack Traits
Traits that trigger when the player is hit by an ability.

### Alchemist
**Custom Tags:** `summon zombie ~ ~1 ~ {Tags:["ca.alchemist"]}`

**Examples:** `summon zombie ~ ~1 ~ {Tags:["ca.alchemist"],HandItems:[{},{id:"minecraft:splash_potion",Count:1b,tag:{Potion:"minecraft:slowness"}}]}`

`summon zombie ~ ~1 ~ {Tags:["ca.alchemist"],HandItems:[{},{id:"minecraft:splash_potion",Count:1b,tag:{CustomPotionEffects:[{Id:18,Amplifier:0b,Duration:100}],Potion:"minecraft:awkward"}}]}`

**Effect:** The mob ability also applies the potion effects of the potion in the mob's offhand.

### Blazing
**Custom Tags:** `summon zombie ~ ~1 ~ {Tags:["ca.blazing"]}`

**Effect:** Mob abilities light the ground below attacked players on fire.

### Glacial
**Custom Tags:** `summon zombie ~ ~1 ~ {Tags:["ca.glacial"]}`

**Effect:** Mob abilities inflict attacked players with a speed penalty. The penalty is -60% and decays (to 0%) over the next 6 seconds.

### Overloading
**Custom Tags:** `summon zombie ~ ~1 ~ {Tags:["ca.overloading"]}`

**Effect:** Mob abilities create electric fields around attacked players. The fields inflict Wither, Mining Fatigue, and Slowness when stepped in (for a very brief duration).

### Horrifying
**Custom Tags:** `summon zombie ~ ~1 ~ {Tags:["ca.horrifying"]}`

**Effect:** Mob abilities inflict paranoia on their victim. For 15 seconds after being hit, players suffer from Darkness, as well as hearing a twisted version of their own heartbeat. Enemy and environment sounds are suppressed for this duration, and occasional jumpscare sounds may be played on the player.

### Celestial
**Custom Tags:** `summon zombie ~ ~1 ~ {Tags:["ca.celestial"]}`

**Effect:** Mob abilities heal the user for 50% of the damage dealt.

### Venemous
**Custom Tags:** `summon zombie ~ ~1 ~ {Tags:["ca.venemous"]}`

**Effect:** Mob abilities inflict Poison on the attacked player. The Poison is double potency but half duration if the player has Saturation.

### Zephyrous
**Custom Tags:** `summon zombie ~ ~1 ~ {Tags:["ca.zephyrous"]}`

**Effect:** Mob abilities create a cloud that throws entities into the air around attacked players.

## Mob Traits
Traits that trigger when an ability is simply casted.

### Aftershock
**Custom Tags:** `summon zombie ~ ~1 ~ {Tags:["ca.aftershock"]}`

**Effect:** A shockwave pulses around the ability after it finishes. The shockwave does 50% (total Attack Damage) to players within it.

### Carapace
**Custom Tags:** `summon zombie ~ ~1 ~ {Tags:["ca.carapace"]}`

**Effect:** The mob creates a shield around it that persists until it is attacked again. The shield provides the mob with 30 armor and full knockback immunity.

### Predator
**Custom Tags:** `summon zombie ~ ~1 ~ {Tags:["ca.predator"]}`

**Effect:** The enemy leaps towards the nearest player if the nearest player is far away, and away from the nearest player if they are close (after the ability finishes).

### Evocative
**Custom Tags:** `summon zombie ~ ~1 ~ {Tags:["ca.evocative"]}`

**Effect:** The mob directs a path of evoker fangs towards the nearest player (after the ability finishes).

### Volatile
**Custom Tags:** `summon zombie ~ ~1 ~ {Tags:["ca.volatile"]}`

**Effect:** The mob explodes (or their attacks explode) when they finish casting an ability.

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

### Ambidextrous
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["ca.ambidextrous"]}`

**Effect:** When a player backs more than 5 blocks away from a mob with Ambidextrous, it will attack with the weapon in its offhand instead. Approaching the mob will cause it to attack with its mainhand weapon again.

**Additional Parameters:**
`ca.follow_up` will instead make the mob swap its weapon after landing an attack and dealing damage to a player. (The mob must actually do damage with the attack.)

### Breaker
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["ca.breaker"]}`

**Effect:** The enemy periodically breaks blocks adjacent to it. It cannot break indestructible blocks (such as Bedrock).

### Enderport
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["ca.enderport"]}`

**Effect:** The enemy teleports to a random nearby location when a projectile passes near them. When they teleport, they receive 8 seconds of Speed 2 and Strength 2.

### Reflect
**Custom Tags:** `summon zombie ~ ~1 ~ {Tags:["ca.reflect_ranged"]}` `summon zombie ~ ~1 ~ {Tags:["ca.reflect_melee"]}`

**Effect:** The enemy either counters ranged or melee attacks. The damage from that attack type is reduced by 50%, and when an attack of that type is received, the enemy is stunned for 0.5 seconds, and has their movement speed and damage reduced for 2 seconds. The attacker takes 50% of the total un-mitigated damage they inflicted on the enemy.

### Summoner
**Custom Tag:** `summon evoker ~ ~1 ~ {Tags:["ca.summoner"]}`

**Effect:** A passive unique to Evokers. When applied, the Evoker will spawn the mob contained in a spawn egg in its offhand instead of Vexes. You must supply a spawn egg in its offhand for this passive to work properly.

### Touch
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["ca.touch"]}`

**Effect:** The enemy afflicts traits on basic attacks (melee and ranged) as if they were ability activations.

### Prevent Effects
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["ca.prevent_effects"]}`

**Effect:** Any potion effects this mob would apply to the user are prevented. (Cave Spider Poison, Wither Skeleton Wither, Elder Guardian Mining Fatigue)
Additionally, creepers with this tag do not create lingering clouds.

## Projectile Based Passives

### Potion Bag
**Custom Tag:** `summon witch ~ ~1 ~ {Tags:["ca.potion_bag"]}`

**Effect:** A passive unique to Witches. The witch with this ability will throw custom potions instead of normal ones. Based on the hopper in its offhand, any potion thrown by the witch will randomly be replaced with one of the potions in the hopper. An empty slot means the witch throws a normal potion. Additionally, the any potion the witch drinks will be randomly replaced with one of the potions in a hopper on the witch's head slot. An empty slot means the witch drinks a normal potion.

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