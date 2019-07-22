##  Introduction

JSON files are the foundation for modding, these files are read by the game at runtime and act as definition files for game parameters. It can also reference asset bundles (meshes, textures, audio, etc...) and custom class type (plugins, custom code).

JSON files are located in the game directory folder: ``[Blade & Sorcery folder]\BladeAndSorcery_Data\StreamingAssets``.
By default this folder should only contain a folder called "Default". 
The default folder contains all the definitions of the current game and **should not be modified directly**. When the game start, it reads this folder first before looking for modded files.

##  JSON types
Currently, the game use 21 types of JSON:

* **Brains** - AI parameters (aim precision, strafe distance, attack speed...)
* **Collisions** - Collision effects (particles, sounds, decals...) relative to the type of surface hit
* **Containers** - Equipment definition for NPC, and other containers (chests, inventories, merchants...)
* **Creatures** - NPC and player parameters (health, mana, look...)
* **CreatureTable** - Pick creature(s) given random distributions. This is used to randomly spawn enemies
* **Damager** - Damage definition for an item (damage type, penetration force, impulse force needed...)
* **Effects** - Effect to apply on a creature or object (electricity effect for example)
* **Expressions** - Character face expression
* **HandPoses** - Positions and rotations of fingers (pointing on menu book, grabbing...)
* **FXs** - Effects used for collisions, magic or other things (particles, sounds, decals...)
* **HandPoses** - Array of positions and rotations to define a hand pose (grabbed, pointing, etc...)
* **Interactables** - Parameters for interactable objects (handles, holsters, ropes...) 
* **Items** - Parameters for all existing items (weapons, apparels, potions...)
* **Levels** - Parameters for all existing levels (Arena, Ruins, etc...)
* **LootTables** - Same as CreatureTable but for items. Used to randomly fill containers with equipment.
* **PhysicMaterials** - Physical surface parameters (toughness, velocity absorption...)
* **Ragdolls** - Colliders, joints and rigid bodies parameters for creatures
* **Spells** - Still WIP. Will contain all the parameters for spells
* **Texts** - Still WIP. Will contain all the text translation for each language
* **UMAPresets** - Human look parameters (hair color, size, beard....)
* **Waves** - Wave definition (creature spawned, order, min/max count...) 
* **Global.json** - Global parameters of the game

Keep in mind that each data type can be referenced by others (like container -> lootTable -> items), so try to avoid changing ID as it could break some references.

## Modding

To add a mod, you first need to create another folder in the StreamingAssets folder and put a manifest.json file in it (You can find a template for the manifest.json [here](https://github.com/KospY/BasSDK/blob/master/manifest.json)).
The game will only read folders containing a manifest.json, and the Nexus Vortex mod manager will also use this manifest to correctly detect your mod.

Once the manifest is done, just copy/paste the JSON file you want to mod from the default folder to your custom directory. Each JSON found in the mod folder will override the default one using it's ID.

It's highly recommended to keep in the customized JSON only the fields you want to change, this way, if another mods do changes to another field in the same JSON it will not conflict. 

Each customized JSON should contain at least the fields `$type`, `id `and `version`

You will find below an example of a clean mod to increase the health and locomotion speed of the player character.

File "Creature_PlayerDefault.json"
```
{
  "$type": "BS.CreatureData, Assembly-CSharp",
  "id": "PlayerDefault",
  "version": 5,
  "health": 1000,
  "locomotionSpeed": 5.0
}
```