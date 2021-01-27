## AFTER 8.4, INFORMATION CONTAINING ASSETBUNDLES WILL BE OBSOLETE. A NEW DOCUMENT CONTAINING INFORMATION ON "Addressables" WILL BE CREATED IN DUE COURSE AND INFORMATION REGARDING ADDRESSABLES WILL BE INSERTED HERE

## Introduction

An asset bundle is an Unity package file containing assets. These files can be loaded by the game and allow importing Unity objects like prefabs, meshes, textures, materials, particles, etc...

Asset bundles are created with the SDK Unity project 'BasAssetsCreator'.

## BasAssetsCreator

The BasAssetsCreator is an Unity project that can be used to generate asset bundles.
Before going further you ideally need to download the same version of Unity used by the game (currently 2019.1.14 for Update 7), and open the BasAssetsCreator folder in Unity.
 
Once it's done, you should see something like this:
![](https://i.imgur.com/B4hvdcB.png)

I will not cover all the steps to create a new item, because that would be pretty long and difficult to maintain in the long term, so I will rather describe the content and how it works in general. 

If you are looking about a complete tutorial about making a custom weapon, please check the different tutorial video I linked on the [home page](https://github.com/KospY/BasSDK/wiki).

## Project folders

![](https://i.imgur.com/nxJVlwR.png)

### Assetbundles 
This is the destination folder where the asset bundles will be created. The file generated here is what you need to copy into the final mod folder.

### Assets 
A free folder containing all the assets you need for your mod.

### Audio 
Contains an object called 'Audiocontainer'. Audiocontainer is a customized object referencing multiple audio files. It's used by the game for sound effects. JSON files are also referencing this object instead of sound files.

### PhysicMaterials
Contains all the physic material used by the game. Physic material is a Unity object used on colliders to define some surface properties. The game mainly uses these materials to create different effects on collision (defined in the collision JSON files).

###  Prefab 
Contains the item prefabs. The SDK comes with some examples of already made items.
To create a new item, it should be easier to just clone a prefab, rename it and do your modification on it (add you own meshes, define your damagers, etc)

###  Scenes 
Contain the scenes/levels that can be imported into the game. 

### Scripts 
These are the scripts used to configure items, add level objects and create asset bundles.
These scripts are also present in the game so they are correctly referenced after importing.
You normally don't need to touch them except if you want to improve the SDK itself (adding hints, new gizmos, new tools, etc...)

## Generating asset bundles
Once your prefab is ready to be exported, click on it and set it to an asset bundle.

![](https://i.imgur.com/XaXn3iP.png)

You can choose any name you want, however it's highly recommended to have something unique to avoid conflict with other mods. You can also pack different prefabs into the same asset bundle to optimize.

Once asset bundle name is set, click on "Blade & Sorcery" and "Build asset bundle".

![](https://i.imgur.com/aglOqN8.png)

After a few seconds you should see a line in the log saying that bundles have been exported and you will find them into the folder 'Assetbundles'.
All dependencies of the prefab (meshes, materials, textures...) will be imported into the asset bundle.

Optionally, you can also check the content of the asset bundle with the assetbundles tool (see below).

![](https://i.imgur.com/bkVEThJ.png)

