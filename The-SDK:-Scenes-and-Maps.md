# Scene example

The SDK include an example of a scene ready to be exported to asset bundle (ProtoLevel). It's recommended to take a look at this scene before going next.

![](https://i.imgur.com/FXnnVW9.png)

You will find below the level components that can be used by the game:

# Level Definition
Level definition is the only mandatory component in the scene. It define the starting position of the player, if the player body must be spawned and allow referencing some transforms that can be used later from level modules.

![](https://i.imgur.com/oAKIZcp.png)

# Render cube map
This component allow the creation of the preview orb on the world map.

![](https://i.imgur.com/0wNiSbq.png)

To use it you need to place it in the desired position and press "Create level preview"

![](https://i.imgur.com/3bj57kM.png)

A material and cubemap will be created near the scene and the files will be set with an asset bundle label.
This label can be merged later if your mod also use an asset bundle for other items (Unity don't allow scenes and assets to be merged in the same asset bundle).

![](https://i.imgur.com/81R2y9q.png)

# Wave selector
UI Wave Selector is used to display the wave selector menu.
The array `waveSelectors` in the wave JSON is used to reference the ID set on this component. 

![](https://i.imgur.com/b3s3r78.png)

Spawn Location reference the spawn location component, used to reference the group of spawn points used.

![](https://i.imgur.com/eUg5heA.png)

Notes: 
* It's possible to create multiple wave selector with different spawn points and waves.
* AltarSandBook or AltarGreyBook prefabs can be used to set a wave selector (include an altar and book mesh).

# Item selector
UI Item Selector is used to display the item selector menu.
Spawn point is the reference of the transform used to spawn the item.

![](https://i.imgur.com/yIGbox2.png)

Notes: 
* Item will spawn relative to their holder point.
* ItemSelector prefab can be used to set an item selector (include a book mesh).

# World map
UI World Map is used to display available levels.
* The parameter `mapId` in the level JSON is used to reference the ID set on this component. 
* Locations are the parent transform of a list of transforms representing the available locations on the map. 
* The parameter `mapLocation` in the level JSON reference the `locations` child index directly (so transforms order).
* Canvas Detail reference the transform used to show level detail.

![](https://i.imgur.com/g10QiIP.jpg)

Notes: 
* DefaultMap prefab is the same as the one in the home (so you can use the prefab to check the position index).
* It's possible to create new maps and put them in a dedicated level that can be accessed from the default map in the home, or directly from a custom home (total conversion mods).
* Home map can be changed in Game.json (`levelHome` parameter)

# Mirror
The Mirror component and prefab is used to display a mirror on the referenced mesh.
Parameters should be self explanatory.

![](https://i.imgur.com/SIF7xJO.png)

# Pages viewer
The `PageViewer` prefab show text and image of the page group ID provided.
New pages can be setup by appending text JSON (see `pageGroups` property)

![](https://i.imgur.com/TeW7ouC.png)

# Weapon rack
The `WeaponRack` prefab is the same rack used in-game. It contain already configured holder definitions.
Checking 'Player Rack' will spawn the saved player weapons on it.

![](https://i.imgur.com/PzaY4UF.png)

# Ropes
Rope Definition component are used to create ropes. It derive from Handle Definition and automatically generate a rope in game from the start and end position provided. Parameters should be self explanatory.

![](https://i.imgur.com/fHKdGcB.png)

Notes: 
* The prefabs `RopeHorizontal` and `RopeVertical` can be used to create rope quicker.
* Vertical and horizontal prefabs use different handle value (see JSON), so try to use the one suited for your needs.

# Ladder builder
The `Ladder Builder` component allow you to quickly generate ladders from rung prefabs.

![](https://i.imgur.com/j8SXf6B.png)

# Item Spawner
The `Item Spawner` component allow you to spawn an item not available from the SDK (barrels, crates, weapons, etc...)

![](https://i.imgur.com/8BEq0PM.png)

Notes: 
* If your mod contains some item prefabs, you can directly drop them in the scene.

# Creature Spawner
The `Creature Spawner` component allow you to spawn a creature with some parameters.

![](https://i.imgur.com/zOuMCeD.png)

# Audio linker

Attach this component to any audiosource to automatically link it to the game mixer in game (to make sound options working as well as slowing time effect).

![](https://i.imgur.com/iXUPfyD.png)

# Zone
Zone component are used to trigger specific actions when the player or an NPC enter it's attached collider.

![](https://i.imgur.com/8GhDrfp.png)