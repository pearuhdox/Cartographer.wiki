Congrats! You're here before I finished writing the wiki page! Have a cookie while you wait.

**Charon** is a module provided in Cartographer. It provides a large number of tweaks and options that modify the death systems in Vanilla Minecraft. These options generally make death more lenient than it otherwise would be in your Minecraft experience, but also more engaging and interactive.

# Death Note
Charon features an in game Advancement tutorial page called the "Lexica: Death Note" (or just Death Note for short). This advancement page is brought up when the player first dies, and only shows all currently used modifiers that are in effect on the world. (Only active or selected effects are visible in this menu, the rest are hidden.)

Death Note only shows itself when the player has died at least one time, to prevent spoiling map mechanics.

A helper function exists to reset a player's death note called via "function cartographer_charon:revoke_death_note"

An option in settings of the pack allows the Death Note to be disabled and permanently hidden.

# Death Modes
Charon features 4 different (plus an optional addon for multiplayer) death "modes" that modify how items are dropped / the base penalty for death in game.

All of these system interact with "dropped items". Explained in later sections, not all items drop when a player dies with Charon enabled. By default settings, only a percentage of your items are dropped, randomly. The rest are kept on respawning. The amount of items and which item slots can drop items can be dropped are configurable (explained further below).

## Death Drop
Death Drop changes a player's death to drop a bundle at their last safe location (the last location they touched the ground at). The bundle is placed in an item frame and safe from despawning. The Bundle will contain all dropped items of a player's inventory. The Bundle can be punched out of the frame to drop on the ground, and picking it up will automatically unpack and return the items in the Bundle to the collector's inventory.

## Collector
Collector changes a player's death to spawn a hostile entity (a Collector) at their death location. The Collector will hold a bundle of items that the player dropped. When defeated, the Collector will drop this bundle floating in the air, allowing players to collect it. Like with Death Drop, the Bundle automatically unpacks itself, returning the player's items.

## Trader
Trader changes a player's death to create a bundle and send it to a special villager. The Bundle will be rebuyable for an amount of Emeralds (changeable in the datapack file). The cost of the bundle is directly equal to the number of unique item slots the bundle contains. (So taking 4 different slots of items costs 4 Emeralds) Once bought, the bundle in question can no longer be purchased again. All players' bundles are shipped to the same villager.

The villager can be summoned with this command: "function cartographer_charon:summon_charon". This villager has a unique UUID which MUST be used. Only one of these villagers can exist in the world at a time.

## Cage
Cage changes a player's death to drop a bundle like all other modes. However, the bundle is hidden inside of a random spawner within 32 blocks of the death point. This spawner will glow and spawn mobs at a faster rate. When destroyed, the Cage will drop the bundle at the spawner, and like with all other modes, the bundle can be picked up, unpacking itself and returning the dropped items.

## Multiplayer Option: Shades
Multiplayer Shades are an optional mechanic that can be turned on separate from setting the death mode. When enabled, when there are at least 2 players in the world, a Shade will be spawned holding the item bundle when a player dies. The shade will persist for 30 seconds, after which it will despawn unless it was "revived". When the Shade despawns, the set death mode will occur at the position of the Shade (e.g. if set to Death Drop, a Death Drop will be created at the feet of the Shade).

Shades can be revived by a player sneaking and looking at them within 4.5 blocks of the Shade. After completing the channel effect, the owner of the Shade will be teleported back to the Shade, and the Shade will vanish, dropping its bundle at the feet of the owner player (restoring their items).

Shades can also be right clicked with an empty hand to take the bundle from them, but this will forcibly despawn the Shade, preventing the owner from being teleported back to it (but protecting the bundle of items from any incoming death mode)

Note: Shades can be enabled in a world and if there is only one player, the mechanic will not activate. 2 players must be in the world for Shades to activate, even if the setting is turned on.