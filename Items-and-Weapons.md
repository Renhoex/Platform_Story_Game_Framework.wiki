Items and Weapons use a lot of similar settings so that a lot of scripts can share a lot of the same logic.

Items and Weapons are stored in the data folder, for projectiles, they're under `entity > weapons`

<img width="349" height="349" alt="image" src="https://github.com/user-attachments/assets/c60c3d7e-fc46-4f19-beb0-e2e74f352698" />

If you want to edit how the pause menu interprets the data, look at the pause_menu scene under the pause folder in globals

You can add more weapons and items by adding a weapon or item node to the list of items/weapons.
***
## Items and Weapons
### Collected
sets if the player has this item in their inventory or not. This can be set mid game or turning it on from the editor will make the player have it at the start of the game.

### Keys
key_id: Both weapons and items use key_id, this can be used to search for specific items and weapons.
To access these values you can use `GlobalWeapons.weapons` and `GlobalItems.items`
So if you have a weapon/item named "machine" you would write `GlobalWeapons.weapons["machine"].collected = true`

for an example of this look up `unlock_weapon()` and `unlock_item()` in `GlobalWeapons.gd` and `GlobalItems.gd`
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

if the weapon has been configured to hold the projectile, the player can can create an instance of that projectile to fire themselves.