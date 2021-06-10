**Repair Stations** is a module provided in Cartographer. It adds an interactable device which can be used to repair items like an anvil. The station will fully repair items in exchange for XP Levels, Lapis Lazuli, and base materials of the item. (With increasing costs the more times it is repaired.)

***

# Creating a Repair Station
A repair station can be created using a structure block. With the module installed, first give yourself a structure block with the following command.

`/give @s structure_block`

Change the structure block's function to "Load" (by default it is "Data" and can be changed by clicking on the "Data" button). After changing it, enter the following into the structure block's "Structure Name" box.

`cartographer_repair_stations:repair_station`

Ensure both "Show Bounding Box" and "Include Entities" are on (click on buttons to set them both to "ON). Then click "LOAD" on the right side of the interface to show the bounding box. The outlined box will be the space the repair station occupies. The location can be changed by modifying the numbers in the "Relative Position" boxes. (X, Y, and Z respectively). Click "LOAD" again to create the repair station within the bounding box. If it has generated properly, there will be an anvil icon on the lime glass block in the center of the station.

**At this time, you cannot rotate Repair Stations. You must leave the rotation as "0" when Loading the Structure.**

# Removing a Repair Station
A repair station can be destroyed and deactivated by destroying the anvil icon in creative mode with an attack. This can only be done in Creative Mode. You will likely have to also remove the visible item frame on top of the lime glass. With both of these destroyed, the repair station will no longer exist.

# Using a Repair Station
To use a Repair Station, place an item in the item frame on top of the Repair Station. If the item can be repaired (has durability, and has durability damage) the item will be displayed above the repair station, as well as the cost above it. 

If the nearest player to the station has the required materials to repair the item, they will be able to repair the item by attacking the prompt on the left side (the green prompt) which will repair and return the item.

Otherwise, the item can be returned to the player by attacking the prompt on the right side (the red prompt) which will return the item (and not repair it).

If the nearest player to the station lacks the materials to repair the item, it will highlight the item as "Too Expensive" while displaying the total needed cost. If the item cannot be repaired due to an excessive cost, it will display "Too Expensive" and no cost for whichever quantity is too expensive.

Items with no specified repair or lapis cost will have a default cost of 12 Levels, 4 Lapis Lazuli, and 4 of the Material it is made of (see below for exceptions). When an item is repaired, its Level and Lapis costs will double. Material Cost will not increase.

_Material Cost will always be 4, with the exception of Netherite, where the repair cost is 3 Netherite Ingots._

Items with a Level Cost above 50 or a Lapis Cost above 25 cannot be repaired, and will always be marked as too expensive.

These max values can be changed by changing the XPcost and LapisCost scores of $repair_max. (You will need to change these in the load function of the datapack, `cartographer_repair_stations:load/setup`.)

The following Materials are used to repair items in the repair station:

**Wooden Planks:** Wooden Tools and Weapons

**Cobblestone:** Stone Tools and Weapons

**Iron Ingots:** Iron Tools, Weapons, Shears, Armor, Shields, Flint and Steel

**Gold Ingots:** Gold Tools, Weapons, Armor

**Diamonds:** Diamond Tools, Weapons, Armor

**Netherite Ingots:** Netherite Tools, Weapons

**Leather:** Leather Armor

**Chains:** Chainmail Armor

**Scute:** Turtle Shell

**String:** Bows, Crossbows, Fishing Rods

**Nether Quartz:** Tridents

**Carrots:** Carrot on a Stick

**Warped Fungus:** Warped Fungus on a Stick

# Limitless Tesseract
Repair Stations have an additional functionality called the "Limitless Tesseract". Once a player approaches a Repair Station, all future items they would break (by exhausting durability) are stored in the Limitless Tesseract, and can be re-obtained (at empty durability) for a small Material Cost. The Limitless Tesseract can be right clicked on to open, and shows the closest player's inventory of lost items.