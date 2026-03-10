Items and Weapons use a lot of similar settings since the pause menu uses to read up on so a few of these are shared settings

You can find both of these in the data folder under globals

<img width="370" height="259" alt="image" src="https://github.com/user-attachments/assets/242ec7d8-4617-470c-8a2b-ef7cd6c44a73" />

If you want to edit how the pause menu interprets the data, look at the pause_menu scene under the pause folder in globals

You can add more weapons and items by adding a weapon or item node to the list of items/weapons.
***
## Items and Weapons
### Collected
sets if the player has this item in their inventory or not. This can be set mid game or turning it on from the editor will make the player have it at the start of the game.

### Keys
in item, this variable is called item_keys
in weapons, this variable is called weapon_keys
these are static variables that can be called from the class_name, the item sets the keys lookup value to the nodes name.
So if you have a weapon/item named "machine" you would write `key["machine"].collected = true`

for an example of this look up `unlock_weapon()` and `unlock_item()` in GlobalWeapons and GlobalItems
these functions are called in the "open_chest" dialogic timeline.
the items dialogic settings can be set up through the sequence event `set_item_properties.gd`
***
## Items
All Items don't need to be collectable, if you want to show a big item icon graphic you can place an item here and call it in on a dialogic timeline.

### Inspect Timeline
This variable calls a Dialogic Timeline when the item is selected from the pause menu

***
## Weapons
Weapons work really similar to Items, the big difference is that the weapon can have a projectile node associated with it.

the projectiles are unloaded from the tree when the game starts, if the weapon has been configured to hold the projectile, the player can can create a duplicate of that projectile to fire themselves.