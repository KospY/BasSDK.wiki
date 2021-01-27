# Warning: This documentation is not yet updated for U8!
 This document is currently a work in progress by Drags, and will be updated frequently if any new changes come in to place.

## Introduction

With this SDK, you will find all the tools you need to create mods for the game Blade & Sorcery. This SDK will allow the user to create Weapon/Item Mods, Levels/Maps and effects and be able to implement them in to the game. 
 
This repository contains 3 folders:

* **BasAssetsCreator** - A Unity project used to create assets bundles (compressed archive containing textures, meshes, sounds, etc...).
* **Plugins** - A visual studio project example of a plugin (generate a custom dll)
* **ModFolderExample** - An example of finished mod.

This repository also hosts a template file [manifest.json](https://github.com/KospY/BasSDK/blob/master/_ModsExamples/ModFolder/WitchBroom/manifest.json) to be used as a template for mod creation. A manifest.json file is required for Blade and Sorcery to detect the mod you have created, otherwise the folder/mod will simply be ignored. In this file, you must edit the name of the mod, the mod version, the description and the author. As the game updates, the GameVersion should also be changed if the mod is created for it. For example, the GameVersion must be "8.3" if the mod is updated for 8.3, as mod loader programs like Vortex use this information to tell the users if the mod if out of date. You can also copy the manifest.json from other mods, just make sure that you edit the contents inside.

## Documentation summary

### JSON
* [Overview](https://github.com/KospY/BasSDK/wiki/JSON-Overview)
* [Modding](https://github.com/KospY/BasSDK/wiki/JSON-Modding)
* [Array update](https://github.com/KospY/BasSDK/wiki/JSON-Array-update)

### Custom assets
* [Creating asset bundles](https://github.com/KospY/BasSDK/wiki/Creating-asset-bundles)
* [Referencing asset bundles](https://github.com/KospY/BasSDK/wiki/Referencing-asset-bundles)
* [Scene components](https://github.com/KospY/BasSDK/wiki/Scene-components)

### Plugins
* [Configuring Visual Studio](https://github.com/KospY/BasSDK/wiki/Configuring-Visual-Studio)
* [Item Modules](https://github.com/KospY/BasSDK/wiki/Item-modules)
* [Level Modules](https://github.com/KospY/BasSDK/wiki/Level-modules)

### Debuging
* [Debug Console](https://github.com/KospY/BasSDK/wiki/Debug-console)

## Examples

### Shock Blade
* [Mod folder](https://github.com/KospY/BasSDK/tree/master/ModFolderExample/ShockBlade)
* [Source code](https://github.com/KospY/BasSDK/tree/master/Plugins/ShockBlade)

### Witch Broom
* [Mod folder](https://github.com/KospY/BasSDK/tree/master/ModFolderExample/WitchBroom)
* [Source code](https://github.com/KospY/BasSDK/tree/master/Plugins/WitchBroom)

## Tutorial videos
* [Baron's guide on how to install mods post U6](https://www.youtube.com/watch?v=2JtNUPs0bqs&feature=youtu.be)
* [Drag's guide on how to make modded weapons with the new SDK](https://www.youtube.com/watch?v=vaY6FMR2i_0&feature=youtu.be) [This is for Version 8.3, and will be updated once 8.4 is released and the video is ready]
* [Drag's guide on implementing custom weapons in to your own waves](https://www.youtube.com/watch?v=DIaitCYlk0o&feature=youtu.be)