The game contains two types of things that the player can obtain, pickups and
items. Pickups are things with immediate effects, this includes elements that
immediately heal the player, or coins which immediately increase the players coin
count on pickup. Items are akin to equipment or loot, Items are things
that the player can pick up and place into their D-Pad inventory, these might
provide passive effects while the player holds onto them or allow for active
effects by pressing the associated X,Y,A,B to the D-Pad slot the item was
placed into.

Pickup & Items will be rewarded to the player upon defeating all enemies
within a room.  Since the player is limited to four slots, they will have to
compromise and adjust their loadout as they play.

When the player completes a level, finding the key at the end, they will be teleported back to the hub world, but all of their collected items will be left behind and discarded. The player will only lose their items upon death, or game reset.

# Item Types

Below are some examples of the types of items that will exist in the game,
some items might fit into multiple of these categories however most will fit
into one.

## Cooldown Items

These are items that are primarily based around their active use and have
limited to no passive effect, their active effect can be activated by pressing
the associated X,Y,A,B button for the D-Pad slot they are in. To prevent the
player from spamming and overusing these items they will come with some form
of cooldown preventing their immediate sequential use.

These are items that can be used to get out of pinches such as EMP which would
freeze all surrounding enemies for a short amount of time, or perhaps be a
powerful attack such as a powerful beam that's not a dedicated weapon that can
only be used on cooldown.

## Consumable Items

These items are also primarily based around their active use, however rather
then relying on a cooldown to prevent the player spamming them, they simply can
only be used once.

Examples of one-time-use items could include repair kits which allow the
player to heal on demand, or provide a on demand buff such as a received damage
decrease for a short amount of time.

## Perk Items

These are items that rely on their passive presence rather than their active
use, these would primarily be used to provide some form of constant buff to the
player, however these buffs would likely be less powerful then active items,
doubly so for one-time-use items. Passive items could range from
permanent speed or damage buffs to little companions that hover around the
player and help fight enemies.

# Sample Item list
These are the items that can be implemented into the final project. It is assumed that not all of these will make it into the final product, and that a subset from this list will be chosen for implementation.

|Priority|Primitive Sketch|Icon|Item Name|Perk Effect|Cooldown Effect|Consumable Effect|
|---|---|---|---|---|---|---|
|High+|||Keycard|N/A|N/A|Teleports the player back to the hub scene, increments the keycard counter and discards all other items.|
|High|||Rate of Fire+ |Increases the player's rate of fire.|N/A|N/A|
|High|||Projectile Size+ |Increases the size of the player's projectiles.|N/A|N/A|
|High|||Health Up|Increases the player's maximum health.|N/A|N/A|
|High|||Armour |Reduces incoming damage by a small, fixed amount. |N/A|N/A|
|High|||Revenge | Increases player damage proportionally with the amount of health missing |N/A|N/A|
|High|||Health Consumable|N/A|N/A|Refill's players health to maximum and is discarded upon being used.|N/A|
|High|||Homing Weapon |Player's basic weapon now pathfinds toward the nearest enemy.|N/A|N/A|
|Medium|||Speed Increase|Increases the movement speed of the main character.|N/A|N/A|N/A|
|Medium||![damage boost icon](https://github.com/JarrydWorland/2021_Capstone_GP2_Team/blob/main/assets/power_up.png)|Damage Boost|Increase the player's damage output permanently|N/A|N/A|N/A|
|Medium|||Map |N/A|N/A|Reveals entire map.|N/A|
|Medium|||Berserk |Increase the player's damage and rate of fire after defeating an enemy (stacks with itself a limited number of times). Decays after a an amount of time in seconds (eg. 3-5 seconds). |N/A|N/A|N/A|
|Medium|||AOE Bullets |Adds a particle effect to the player's basic attack that now causes damage in an area of effect.|N/A|N/A|
|Medium|||Additional Projectile |The player's basic attack fires a second projectile.|N/A|N/A|
|Medium|![damage over time sketch](https://github.com/JarrydWorland/2021_Capstone_GP2_Team/blob/main/assets/damage_over_time.png)||Damage over time (DOT)|Adds a damage over time effect to the player's starting weapon.|N/A|N/A|N/A|
|Medium|||Lifesteal|Increases the player's health when defeating an enemy|N/A|N/A|N/A|
|Low||![speed up](https://github.com/JarrydWorland/2021_Capstone_GP2_Team/blob/main/assets/speed_up.png)|Speed Boost|N/A|Increase the player's speed temporarily|N/A|N/A|
|Low||![health refill](https://github.com/JarrydWorland/2021_Capstone_GP2_Team/blob/main/assets/health_up.png)|Health Refill|N/A|Fill the player's health by a predefined amount. Recharges after two rooms have been completed.|N/A|N/A|
|Low|||Ice Damage |Modify the player's basic attack so slow down enemies on each hit (or freezing the enemy after an amount of hits after a specific amount of time).|N/A|N/A|N/A|
|Low|||Screen Clear |N/A|N/A|Removes all projectiles in the current room and stops enemies attacking for a short amount of time.|N/A|
|Low|||Grenade |N/A|N/A|When used, Merlin's next shot will be a powerful, AOE explosive attack with particle effects.|N/A|
|Low|||Light of Destruction |N/A|When used, causes damage in an AOE around Merlin, recharges after a set amount of time (either number of rooms completed after use, or the amount of time spent in combat).|N/A|N/A|
|Low|||Teleporter |N/A|Teleports the player into a random room in the world.|N/A|N/A|
|Low|||Double Item |N/A|N/A|Destroys itself and places 2 random items on the ground (except for double item)|N/A|
|Low|||Piercing Shot |Makes player projectiles pierce through enemies, damaging those behind them.|N/A|N/A|N/A|
|High|||Projectile Speed |Increases the speed of player projectiles.|N/A|N/A|N/A|
|Low|||Charged Body |Damages enemies that come into contact with the player.|N/A|N/A|N/A|
|Low|||Shielding Projectile |Player projectiles can now destroy enemy projectiles.|N/A|N/A|N/A|
|Low|||Ghost Weapon |Player's basic weapon can now pass through obstacles (but not into other rooms)|N/A|N/A|N/A|

# Player Inventory

The player has an inventory to hold any of the items explained above. This inventory has a finite number of slots (at this point in time, the number is 4, but this can be changed). Players pickup items using a dedicated pickup button (For example the A button on controller or the E key on keyboard could be used.) The item is then placed in the lowest available slot based on it's index (eg. if the first slot if full, place it in the second slot, if the second slot is full place it in the first slot). Most items the player picks up will be passive upgrades. Some items will require input from the player to use (consumable and cooldown). To use an item, a player will first have to switch to that item (the scroll wheel on the mouse or the LB and RB buttons could be used) to select it. The player will then be able to use the item by pressing a dedicated "use item" button (this could be right click on the mouse or an unused trigger, or the x button.) It is important to note, if an item requires aiming with the right stick, it will be difficult to have a face button mapped for item use.

All items can be dropped from the player's inventory after selection using the Q or B key. The player will also be able to view the item's description again by using the Y key (this will display similar content to the text displayed before picking up an item.

## Key requirements
![requirements](https://github.com/JarrydWorland/2021_Capstone_GP2_Team/blob/new-wiki-content/assets/inventory_requirements.png)

## Concept Art
![](https://github.com/JarrydWorland/2021_Capstone_GP2_Team/blob/new-wiki-content/assets/inventory_concept.PNG)
![](https://github.com/JarrydWorland/2021_Capstone_GP2_Team/blob/new-wiki-content/assets/inventory_concept_2.png)

# Deprecated
|Primitive Sketch|Icon|Item Name|Perk Effect|Cooldown Effect|Consumable Effect|
|---|---|---|---|---|---|
|![range up sketch](https://github.com/JarrydWorland/2021_Capstone_GP2_Team/blob/main/assets/range_up.png)||Range Up|Increases the range of the player's basic beam weapon.|N/A|N/A|
|![width up](https://github.com/JarrydWorland/2021_Capstone_GP2_Team/blob/main/assets/projectile_width_or_size_up.png)||Width Up/Projectile Size Up|Increases the width of the player's basic beam weapon.|N/A|N/A|
|![charge sketch](https://github.com/JarrydWorland/2021_Capstone_GP2_Team/blob/main/assets/charge_beam.png)||Charge Beam|Increases the damage of the player's basic beam weapon the longer they fire it without stopping.|N/A|
|![extra beam sketch](https://github.com/JarrydWorland/2021_Capstone_GP2_Team/blob/main/assets/extra_beam.png)||Extra Beam|Adds an additional beam to the player's basic weapon.|N/A|N/A|
|N/A|N/A|Beam Weapon|Convert's the player's basic weapon into a continuous beam.|N/A|N/A|

# Rarity

To make it easier for players to make decisions around whether or not they
should trade out items they are currently using for new ones, we added a
simple rarity system. There are three simple color-based categories. Bronze,
Silver and Gold. We think this will be easier to grasp then a more complex
rarity color scheme (e.g. purple, orange, green, and blue in BorderLands).

## Weapon Upgrades

These are Items that will change Merlins primary attack. The player will use
one of these items by picking it up into an appropriate D-Pad slot, and then
activating the weapon by pressing the associated X,Y,A,B button. Likewise the
weapon can be disabled by pressing the associated button a second time. Only
one weapon upgrade can be active at a time, and certain weapons might be more
effective against certain enemies.

Weapon upgrades could include rapid-fire weapons akin to machine-guns, spread
weapons akin to shotguns, elemental weapons akin to flamethrowers or electrical
charge. These items may or may not have limited ammunition/durability causing them
to be used more sparingly if they are particularly effective.