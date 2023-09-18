**Custom Statuses** is a module provided in Cartographer. It adds new status effects or modifies existing ones, which can be applied to mobs. Custom Enchantments utilizes its features, and without this module, several enchantments in Custom Enchantments will not function.

# Positive Statuses
## Cleansing
Cleansing will remove negative effects from players who obtain it.

To give a player cleansing, give them any duration of Nausea 101 `(Amplifier:100b)` or `/effect give @s nausea 1 100`


## Cloaked
While an enemy is Cloaked, it receives Invisibility. It creates particles and sounds around it to hint at its location. When a cloaked enemy receives damage, it loses 3 seconds of Cloaked. A Cloaked enemy loses its invisibility temporarily if within 3 blocks of a player. Cloaked is applied by some effects in Mob Abilities.


# Negative Statuses (Vanilla Effects)
## Blindness
Modifies the vanilla Blindness stat to work on mobs.

While an enemy is afflicted with Blindness, it loses 90% Follow Range, severely reducing the mob's follow distance and sight distance.

Since this is a modification to an existing vanilla debuff, vanilla Blindness will be affected too.

To make a mob blind, give it vanilla Blindness.

# Vanilla Effect Application
With Custom Statuses, items can be made to apply both vanilla and custom effects when they are used to attack mobs.

To add this behavior to an item for vanilla potion effects, an example of this syntax is provided here:
`give @s diamond_sword{ApplyEffects:[{Id:2,Duration:80,Amplifier:1b}]}`

Place all applied potion effects inside the ApplyEffects nbt data, in identical format to how they would be on a custom potion. You can copy the syntax of potion data from a website like MCStacker, so long as it is placed inside of an ApplyEffects:[] data array.

# Negative Statuses (Custom Effects)
## Bleeding
While an enemy is Bleeding, it takes damage every second, equal to the amount/potency of Bleeding. When Bleeding damage is taken, the remaining amount of Bleeding is cut in half. When Bleeding is added to a mob, it will add onto any existing Bleeding.

## Exposed
Enemies with Exposed take additional damage, based on the level of the effect.
Exposed enemies take 10% additional damage per level.


## Infection
While an enemy is Infected, it takes 1.5 damage every second. When an Infected enemy dies, it will spread Infection to the closest 2 (not currently Infected) enemies within 6 blocks. (The duration of the spread will be shared from the remaining time of Infection on the original mob.) If there are no enemies to spread it to, it deals 6 damage in a small AoE (3 block radius) instead. Enemies Infection spreads to are briefly slowed and weakened (3 Second Duration, Slowness and Weakness 1). They also take a tick (1.5 damage) of Infection damage.

## Possession
When an enemy is possessed, it becomes blinded for 3 seconds. When the blind expires, the target attacks the nearest hostile mob to it for 6 seconds. Possessed mobs also move 20% faster.

To make a mob Possessed, set its "ca.possess_time" score to 1.

## Shocking
While an enemy is Shocked, it takes 1 damage every second. When it takes damage from Shocked, it also deals 0.5 damage to the closest 3 mobs within 3.5 blocks. Every third damage tick, it stuns itself for 0.75 seconds and knocking back the neighboring targets.

Shocked targets can deal damage to each other, and the damage ticks are increased proportionally.

Targets in water are stunned and knocked back every other damage tick instead.

## Stunned
While an enemy is Stunned, it cannot move, attack, or cast an active ability. Any active ability this mob was casting is cancelled and put on a short cooldown.

Additionally, all knockback the stunned target receives is inflicted at the end of the stun effect.

## Morph
While an enemy is Morphed, it is briefly turned into a Chicken with matching Health. If killed as a chicken, it drops cooked meat. It stays turned for 4 seconds, and if not killed, is reverted back to the original mob it was, with the health it still had.

Morph can only trigger one time on an entity, and cannot trigger again.

# Custom Effect Application
With Custom Statuses, items can be made to apply both vanilla and custom effects when they are used to attack mobs.

To add this behavior to an item for custom status effects, an example of each syntax is provided here:

`/give @s diamond_sword{StatusInflict:[{Id:"bleeding",Amount:5}]}` (Amount is the tick of bleeding damage, which decays in half each time it damages)

`/give @s diamond_sword{StatusInflict:[{Id:"shocking",Duration:5}]}` (Duration is the time of the effect, in seconds)

`/give @s diamond_sword{StatusInflict:[{Id:"infection",Duration:5}]}` (Duration is the time of the effect, in seconds)

`/give @s diamond_sword{StatusInflict:[{Id:"cloaking",Duration:5}]}` (Duration is the time of the effect, in seconds)

`/give @s diamond_sword{StatusInflict:[{Id:"stun",Duration:1,Chance:50}]}` (Duration is the time of the effect, in seconds. Chance is the chance of triggering, where 100 is 100%)

`/give @s diamond_sword{StatusInflict:[{Id:"possession",Chance:50}]}` (Chance is the chance of triggering, where 100 is 100%)

`/give @s diamond_sword{StatusInflict:[{Id:"morph",Chance:50}]}` (Chance is the chance of triggering, where 100 is 100%)

`/give @s diamond_sword{StatusInflict:[{Id:"expose",Duration:3,Amplifier:2}]}` (Duration is the time of the effect, in seconds. Amplifier is the level of Expose, where 1 is level 1, aka 10% more damage.)

On splash or lingering potions the structure of the data is similar, but the NBT is called "CustomStatuses". Potions also have two additional background effects, "fire" and "entropy". Fire will apply fire tick to the hit mobs, and Entropy will apply basic damage (unlike Instant Health/Damage):

`/give @s splash_potion{CustomStatuses:[{Id:"bleeding",Amount:5}]}`

`/give @s splash_potion{CustomStatuses:[{Id:"shocking",Duration:5}]}`

`/give @s splash_potion{CustomStatuses:[{Id:"infection",Duration:5}]}`

`/give @s splash_potion{CustomStatuses:[{Id:"cloaking",Duration:5}]}`

`/give @s splash_potion{CustomStatuses:[{Id:"stun",Duration:1,Chance:50}]}`

`/give @s splash_potion{CustomStatuses:[{Id:"possession",Chance:50}]}`

`/give @s splash_potion{CustomStatuses:[{Id:"morph",Chance:50}]}`

`/give @s splash_potion{CustomStatuses:[{Id:"expose",Duration:3,Amplifier:2}]}`

`/give @s splash_potion{CustomStatuses:[{Id:"fire",Duration:5}]}` (Duration is the length of fire tick inflicted, in seconds)

`/give @s splash_potion{CustomStatuses:[{Id:"entropy",Amount:5}]}` (Amount is damage dealt.)