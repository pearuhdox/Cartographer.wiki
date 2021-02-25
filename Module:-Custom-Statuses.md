**Custom Statuses** is a module provided in Cartographer. It adds new status effects or modifies existing ones, which can be applied to mobs. Custom Enchantments utilizes its features, and without this module, several enchantments in Custom Enchantments will not function.

# Positive Statuses
## Cloaked
While an enemy is cloaked, it receives Invisibility. It creates particles and sounds around it to hint at its location. When a cloaked enemy receives damage, it loses 3 seconds of Cloaked.

To make a mob bleeding, give it a score of "effect_cloaked" above 1 (the number you set it to equals the duration in _seconds_).

# Negative Statuses
## Blindness
Modifies the vanilla Blindness stat to work on mobs.

While an enemy is afflicted with Blindness, it loses 90% Follow Range, severely reducing the mob's follow distance and sight distance.

Blindness is currently not used by any Custom Enchantments. However, since this is a modification to an existing vanilla debuff, vanilla Blindness will be affected too.

To make a mob blind, give it vanilla Blindness.

## Bleeding
While an enemy is bleeding, it takes damage every second, equal to the potency of Bleeding. Unlike other status effects, all sources of Bleeding increase the potency of the effect rather than refresh the duration.

This status effect is applied by the **Vicious** and **Rend** enchantments.

To make a mob bleeding, give it a score of "effect_bleed" between 1 and 50. The "one's place" numeral affects the duration, whereas the "ten's place" numeral affects the potency. (So "5" is 5 seconds of Bleeding I, and "23" is 3 seconds of Bleeding III. Bleeding cannot last for over 10 seconds.)

## Rage
When an enemy is enraged, it becomes Blind for 1 second. After that second, it is angered at the nearest mob to it, and will attack that mob.

Rage is currently not used by any Custom Enchants.

To make a mob enraged, set its "effect_rage" score to 21.

## Shocked
While an enemy is shocked, it takes 2 damage every second. When it takes damage from Shocked, it also deals 1 damage to all mobs within 3 blocks.

This status effect is applied by the **Overload** and **Conductive** enchantments.

To make a mob shocked, set its "effect_shocked" score to a number above 1 (the number you set it to equals the duration in _seconds_).

## Stunned
While an enemy is stunned, it cannot move, attack, or cast an active ability. Any active ability this mob was casting is cancelled and put on a short cooldown.

This status effect is applied by the **Stunning** and **Splintering** enchantments.

To make a mob stunned, set its "effect_stun" score to a value above 21. (The number you set it to equals the duration in _ticks_).

## Vulnerability
While an enemy is vulnerable, it takes additional damage each time it would take damage. Each instance of damage deals extra damage equal to the potency of Vulnerability. (An enemy with Vulnerability 2 for example will take 2 more damage from every source of damage).

This status effect is applied by the **Committed** and **Pin Down** enchantments.

To make a mob vulnerable, give it the "Bad Omen" debuff at a level and duration you wish. (Only up to Level 5 of Bad Omen is supported.)