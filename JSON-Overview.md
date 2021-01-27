##  Introduction

JSON files are the foundation for modding, these configuration files are read by the game at runtime and act as definition files for game parameters. It can also reference asset bundles (meshes, textures, audio, etc...) and custom class type (plugins, custom code).

JSON files are located in the game directory folder: ``[Blade & Sorcery folder]\BladeAndSorcery_Data\StreamingAssets``.
By default this folder should only contain a folder called "Default". 
The default folder contains all the definitions of the current game and **should not be modified directly**. When the game start, it reads this folder first before looking for modded files.

##  JSON types
Currently, the game use 21 types of JSON:

* **Brains** - AI parameters (aim precision, strafe distance, attack speed...)
* **ColliderGroups** - Parameters of a specific item part (Blade, Handle, Crystal...)
* **Containers** - Equipment definition for NPC, and other containers (chests, inventories, merchants...)
* **Creatures** - NPC and player parameters (health, mana, look...)
* **CreatureTable** - Pick creature(s) given random distributions. This is used to randomly spawn enemies
* **Damager** - Damage definition for an item (damage type, penetration force, impulse force needed...)
* **Effects** - Definition of all Sounds, Particles, VFX graph, Decals, Painting, Shader and Mesh effects used
* **Expressions** - Character face expression
* **HandPoses** - Array of positions and rotations to define a hand pose (grabbed, pointing, etc...)
* **Interactables** - Parameters for interactable objects (handles, holsters, ropes...) 
* **Items** - Parameters for all existing items (weapons, apparels, potions...)
* **Levels** - Parameters for all existing levels (Arena, Ruins, etc...)
* **LootTables** - Same as CreatureTable but for items. Used to randomly fill containers with equipment.
* **MaterialDamages** - Damage parameters relative to materials
* **MaterialEffects** - Effects parameters relative to materials
* **Materials** - Physical surface parameters (toughness, velocity absorption...)
* **Menus** - Book menu page parameters
* **Ragdolls** - Colliders, joints and rigid bodies parameters for creatures
* **Spells** - Still WIP. Will contain all the parameters for spells
* **Texts** - Still WIP. Will contain all the text translation for each language
* **UMAPresets** - Human look parameters (hair color, size, beard....)
* **Waves** - Wave definition (creature spawned, order, min/max count...) 
* **Game.json** - Game parameters

Keep in mind that each data type can be referenced by others (like container -> lootTable -> items), so try to avoid changing ID as it could break some references.