_This document is a work in progress by Drags, and is not yet completed._

## Introduction

The SDK contains tools to allow users to create props and weapons to be able to be used in Blade and Sorcery. This document will contain what components are available through the SDK, including information on the weapon component and how to use it. Please note that this document will not contain information on components that are part of Unity, such as Mesh renderers and materials.

## Item Definition

The Item Definition is the core component of items. It is necessary for items and weapons to be able to spawn and use and defines all components necessary for the item to work. Inserting an Item definition will automatically add a rigidbody component, and the script is called "Item".

![](https://i.imgur.com/3zZMGPj.png)

* The Item ID will have to match the Item JSON ID for the item to work.
* LoadOnStart is only to be ticked if the item is spawned inside a map. If you plan to just use this as a weapon that spawns from a book, keep this unticked.
* HolderPoint is a component that is automatically added when the Item Definition is added. The HolderPoint is the point of the rotation the weapon will be on the hip/back of the player and the way it is held on the item rack. The Blue Arrow of the HolderPoint points DOWN, meaning if the blue arrow points towards the tip of the blade, it means that the weapon will be held pointing the tip of the blade to the floor. The position of this defines where the center snap is. The Red arrow points sideways of the center of the blade.

![](https://i.imgur.com/RWUqJI9.png)

* ParryPoint is also a component added when the ItemDefinition is created. This component is mainly used when NPCs hold the weapon you made.
* Main Handle is the main handle used when grabbing the weapon. This will not update when you make the handle definition, however if you edit something (like change the Item id by one letter then change it back to the original) it will automatically update it for you. This will also be the case of what handle you will grab when un-holstering your weapon from your hip or back.
* FlyRef is the direction the weapon goes when it is thrown or flying. Blue arrow points forward. (this is an empty game object you create yourself)(this component is optional)
* Preview is what the item looks like inside the Item Spawner. For more details on this, it will be mentioned below
* Custom Center of Mass is an edit to define where most of the mass will be when you hold the weapon and for the rigidbody at all times. Usually, this will not need to be edited or ticked, however if you make a weapon which may have a strange default center of mass, this will need changing.
* Custom Inertia Tensor Collider is a Capsule Collider that makes the balance of the weapon more refined and will assist in throwing the item. This is not needed usually, but can be necessary for weapons like Spears, Katanas and Arrows.
* Custom References will be used for Code, and lets coders define parts of the weapon itself.

## The Weapon Mesh
When I defined making it so Unity components will not be mentioned, this is an exception. There are scripts and additions added to the meshes of the items that let it work well in game. 
### Paintable
The Paintable script let's blood and decals be added to the weapon mesh. 

![](https://i.imgur.com/sZ2MvzP.png)

This script does not need configuring, just put it on the mesh at hand. However, if you use a shader like Audodesk Interactive, you will need to add to material properties and replace _BaseMap with _MainTex

![](https://i.imgur.com/LLWieQy.png)

### Emission/Imbue
For imbue, things have to be a little different. The ImbueMap must be created for the mesh (or you can use another texture, like the weapon's metallic map) and put it in the "Emission" part of the material. For the emission colour, it MUST be set to 1,1,1 otherwise the imbue will not work.

![](https://i.imgur.com/GeEKEO0.png)

## Preview Script
The preview script is a component already added to the weapon when the Item Definition is created. 

![](https://i.imgur.com/jAxQPoo.png)

The blue arrow will point towards you when you have it in the book. When you have correctly scaled and rotated the preview, you can tick "Generate Icon" and it will create a PNG next to where the prefab is saved. You can only generate the icon when the prefab is saved. You then export this through addressables and reference it in the json.

