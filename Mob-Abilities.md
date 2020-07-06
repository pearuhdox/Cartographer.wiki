**Mob Abilities** is a module provided in Cartographer. It adds custom ability attacks which can be applied to mobs, which makes them more dangerous. This wiki page will explain what each ability does, as well as how to apply abilities to mobs.
# Getting Started
Before getting started with mob abilities, it is important to set the scoreboard objective "helper_diff" to either 1, 2, or 3. Short for "Helper Difficulty" this is a scoreboard that controls how frequently mobs can use abilities, and how many mobs can use abilities at the same time. The higher the value is set, the more frequently mobs can attack with their custom abilities. A score of 1 is balanced around Easy difficulty, 2 for Normal difficulty, and 3 for Hard difficulty.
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

A mob will only use its active attack if the cooldown is finished, and if there is a nearby player in **Survival** mode. ("Nearby" is dependent on the ability, but in all cases, "nearby" exceeds the range of the attack.)

### Ambush
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["ambush","has_active"]}`

**Cooldown:** 10 Seconds

**Effect:** The enemy laughs, and after a brief delay, teleports directly behind the nearest player. After teleporting, the enemy cannot move or attack for 1 second.

### Augmenter
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["augmenter","has_active"]}`

**Cooldown:** 20 Seconds

**Effect:** The enemy charges up power, and after a delay, applies Speed I, Strength I, and Resistance I to the three hostile mobs closest to it.

### Charge
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["charge","has_active"]}`

**Cooldown:** 8 Seconds

**Effect:** The enemy roars, and after a brief delay, charges in a straight line in the direction its facing. Players standing in the enemy's path are run over, taking 10 damage. The charge path is visible as the enemy prepares the attack.

### Disarm
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["disarm","has_active"]}`

**Cooldown:** 10 Seconds

**Effect:** The enemy laughs, and after a brief delay, attacks the area directly in front of it. Players caught in this attack take 8 damage, and drop the item they are holding in their main hand on the ground. The dropped item glows until picked up.

### Duplicator
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["duplicator","has_active"]}`

**Cooldown:** 20 Seconds

**Effect:** The enemy shouts, and after a brief delay, creates two copies of itself. These copies replicate held items and armor. Copies are spawned with 5 health and vanish after existing for 10 seconds. Currently, only Zombies, Husks, Drowned, Skeletons, Strays, Wither Skeletons, Pillagers, and Vindicators can have Duplicator.

### Flame Nova
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["flame_nova","has_active"]}`

**Cooldown:** 10 Seconds

**Effect:** The enemy charges up, and after a delay, releases a burst of flames all around it. Players within the burst take 10 damage, and the ground they are standing on is set on fire.

### Frost Nova
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["frost_nova","has_active"]}`

**Cooldown:** 10 Seconds

**Effect:** The enemy charges up, and after a delay, releases a burst of snow all around it. Players within the burst take 10 damage, and are inflicted with 3 seconds of Slowness III.

### Healer
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["healer","has_active"]}`

**Cooldown:** 15 Seconds

**Effect:** The enemy charges up, and after a long delay, heals all enemies within 10 blocks 8 health.

### Hookshot
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["hookshot","has_active"]}`

**Cooldown:** 8 Seconds

**Effect:** The enemy laughs, and winds up an attack. After a brief delay, the enemy launches a hook projectile. Players caught by the hook projectile take 6 damage, and are dragged directly in front of the mob. After capturing a player, the mob cannot attack for 1 second. The path the hook is going to travel on can be seen during the windup.

### Laser
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["laser","has_active"]}`

**Cooldown:** 12 Seconds

**Effect:** The enemy becomes immobile, and channels a laser at the nearest player. At the end of the channel, the laser deals 12 damage if it connects with a player. The laser can be blocked by moving out of line of sight of the enemy.

### Magic Missile
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["magic_missile","has_active"]}`

**Cooldown:** 10 Seconds

**Effect:** The enemy becomes immobile, and charges up. After a delay, the enemy creates a Magic Missile projectile, which chases after players. The missile moves faster the further it is from its target, and homes after the target with perfect accuracy. When it collides with a block or player, it explodes, dealing 8 damage.

### Smash
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["smash","has_active"]}`

**Cooldown:** 10 Seconds

**Effect:** The enemy growls and leaps into the air. When it lands, it smashes the ground in front of it, dealing 8 damage to players caught in the blast, and inflicting them with Slowness III for 5 seconds.

### Sweep
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["sweep","has_active"]}`

**Cooldown:** 10 Seconds

**Effect:** The enemy pauses and readies an attack. After a brief delay, it slashes a wide arc in front and around it, dealing 8 damage, and inflicing Weakness III for 5 seconds.

### Venom Nova
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["venom_nova","has_active"]}`

**Cooldown:** 10 Seconds

**Effect:** The enemy charges up, and after a delay, releases a toxic cloud around it. Players within the burst take 8 damage and are inflicted with Poison I for 15 seconds.

### Webshot
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["webshot","has_active"]}`

**Cooldown:** 8 Seconds

**Effect:** The enemy briefly becomes immobile, and after a brief delay, fires a string of web at the player. Players hit by the web are dealt 6 damage, and cobweb is placed at their feet. The web path is visible before it is fired.

## Death
Death abilities are abilities that trigger when the enemy is killed. Enemies with Death abilities do not drop items.

### Corpse Crawler
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["corpse_crawler"]}`

**Effect:** When the enemy dies, they spawn 3 **Corpse Crawlers** where they die. Corpse Crawlers are Baby Zombies with reduced health and speed.

### Exalted
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["exalted"]}`

**Effect:** When the enemy dies, they spawn in an Exalted where they die. Exalted are undead enemies with high attack damage, slow movement speed, and the "Charge" active ability.

### Parting Gift
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["parting_gift"]}`

**Effect:** When the enemy dies, they drop a block of ignited TNT where they die. The TNT has a fuse of 4 seconds.

### Pyromania
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["pyromania"]}`

**Effect:** When the enemy dies, they drop a lava source block where they die.

## Passive
Passive abilities are abilities that trigger and affect the enemy at all times.

### Breaker
**Custom Tag:** `summon zombie ~ ~1 ~ {Tags:["breaker"]}`

**Effect:** The enemy periodically breaks blocks adjacent to it. It cannot break indestructible blocks (such as Bedrock).

### Reflect
**Custom Tags:** `summon zombie ~ ~1 ~ {Tags:["reflect_ranged"]}` `summon zombie ~ ~1 ~ {Tags:["reflect_melee"]}`

**Effect:** The enemy enters a defensive stance based on how close players are. While in this defensive stance, enemies take 80% less damage, move much slower, and repel attacks back at the attacker, dealing 5 damage to the attacker. While in this stance, the enemy holds a unique shield to signify the stance.

**Reflect Ranged** makes the enemy enter this defensive stance if there are no players within 6 blocks of the enemy.

**Reflect Melee** makes the enemy enter this defensive stance if there is any player within 6 blocks of the enemy.

### Quiver
**Custom Tag:** `summon skeleton ~ ~1 ~ {Tags:["quiver"]}`

**Effect:** A passive unique to skeleton enemies. The skeleton with this ability will swap its offhand with various tipped and normal arrows every 5 seconds.