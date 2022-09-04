**Custom Statuses** is a module provided in Cartographer. It adds new status effects or modifies existing ones, which can be applied to mobs. Custom Enchantments utilizes its features, and without this module, several enchantments in Custom Enchantments will not function.

# Positive Statuses
## Cleansing
Cleansing will remove negative effects from players who obtain it.

To give a player cleansing, give them any duration of Nausea 101 `(Amplifier:100b)` or `/effect give @s nausea 1 100`


## Cloaked
While an enemy is Cloaked, it receives Invisibility. It creates particles and sounds around it to hint at its location. When a cloaked enemy receives damage, it loses 3 seconds of Cloaked.

To give an entity (not player) Cloaked, give them Nausea 18 for the duration you want them to be cloaked for (in seconds) `/effect give @e nausea 1 18`

# Negative Statuses
## Blindness
Modifies the vanilla Blindness stat to work on mobs.

While an enemy is afflicted with Blindness, it loses 90% Follow Range, severely reducing the mob's follow distance and sight distance.

Since this is a modification to an existing vanilla debuff, vanilla Blindness will be affected too.

To make a mob blind, give it vanilla Blindness.

## Bleeding
While an enemy is Bleeding, it takes damage every second, equal to the potency of Bleeding. Unlike other status effects, all sources of Bleeding increase the potency of the effect rather than refresh the duration.

To give an entity (not player) Bleeding, give them Nausea 13/14/15/16/17 (for Bleeding 1/2/3/4/5) for the duration you want them to be bleeding for (in seconds) `/effect give @e nausea 1 13`. Giving an entity Bleeding when it already has bleeding will add that many of stacks of Bleeding instead (and add 1 second)

## Exposed
While an enemy is Exposed, it takes additional damage each time it would take damage. Each instance of damage deals extra damage equal to the potency of Exposed. (E.g. an enemy with Exposed 2 will take 2 more damage from every source of damage).

To make a mob Exposed, give it the "Bad Omen" debuff at a level and duration you wish. (Only up to Level 10 of Bad Omen is supported, or Exposed 10.)

## Infection
While an enemy is Infected, it takes 2 damage every second. Infected enemies are weakened and slowed depending on how much health they are missing. When an Infected enemy dies, it will spread Infection to the closest 2 (not currently Infected) enemies within 6 blocks. (The duration of the spread will be shared from the remaining time of Infection on the original mob.) If there are no enemies to spread it to, it deals 6 damage in a small AoE (3 block radius) instead.

To give an entity (not player) Infection, give them Nausea 12 for the duration you want them to be infected for (in seconds) `/effect give @e nausea 1 12`.

## Possessed
When an enemy is possessed, it becomes blinded for 3 seconds. When the blind expires, the target attacks the nearest hostile mob to it for 6 seconds. Possessed mobs also move 20% faster.

To make a mob Possessed, set its "ca.possess_time" score to 1.

## Shocked
While an enemy is Shocked, it takes 1 damage every second. When it takes damage from Shocked, it also deals 1 damage to the closest 3 mobs within 3.5 blocks. Every third damage tick, it deals 3 damage (to itself and neighboring targets) instead, stunning itself for 0.75 seconds and knocking back the neighboring targets.

Shocked targets can deal damage to each other, and the damage ticks are increased proportionally.

Targets in water take the increased effect from the damage tick every other damage tick instead.

To give an entity (not player) Shocked, give them Nausea 11 for the duration you want them to be shocked for (in seconds) `/effect give @e nausea 1 11`.

## Stunned
While an enemy is Stunned, it cannot move, attack, or cast an active ability. Any active ability this mob was casting is cancelled and put on a short cooldown.

Additionally, all knockback the stunned target receives is inflicted at the end of the stun effect.

To give an entity (not player) Stunned, give them Nausea 10 for the duration you want them to be stunned for (in seconds) `/effect give @e nausea 1 10`.