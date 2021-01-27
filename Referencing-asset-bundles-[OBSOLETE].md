# In terms of 8.4, do not follow this guide. Asset Bundles are now obsolete, and this page will be deleted when 8.4 is officially released. If you want to make a mod for versions before 8.4, then you can still use this page

Once the asset bundle is created and moved to the mod folder (StreamingAssets), we need to reference it in the corresponding JSON.

We will take the example of the WitchBroom, included in the SDK.
For this mod, we need two JSON:


* An item JSON file 
[Item_Weapon_WitchBroom.json](https://github.com/KospY/BasSDK/blob/master/ModFolderExample/WitchBroom/Item_Weapon_WitchBroom.json), referencing the prefab from the asset bundle.
* An FX JSON file [FX_WitchBroom.json](https://github.com/KospY/BasSDK/blob/master/ModFolderExample/WitchBroom/FX_WitchBroom.json), referencing the Audiocontainer containing the magic loop sound of the broom.

## Item JSON

In this JSON, the line referencing the item prefab is `prefabName`.

In a default JSON, this parameter only refers to the name of the asset to load, and there is no path because everything is contained in the same resource folder. But for a mod, we need to reference the assetBundle name so the game knows where to look at.

The correct syntax for that is the following: `"prefabName": "@AssetBundleName:PrefabName",`

So if we take the example of the WitchBroom JSON (Item_Weapon_WitchBroom.json), the result will be:

```
{
.....
  "category": 2,
  "storageCategory": "Funny",
  "prefabName": "@witchbroom:WitchBroom",
  "mass": 1.0,
  "drag": 1.0,
.....
}
```
In this JSON, we also need to reference the new FX (see FXId below), to get a nice magic whoosh sound when the Broom is flying.

```
...
 "whooshs": [
    {
      "transformName": "Whoosh",
      "fxId": "WitchBroom",
      "trigger": 0,
      "minVelocity": 0.0,
      "maxVelocity": 20.0
    },
	{
      "transformName": "Whoosh2",
      "fxId": "WhooshSwordLight",
      "trigger": 0,
      "minVelocity": 5.0,
      "maxVelocity": 50.0
    }
...
```

## FX JSON

In this JSON, we need to reference the AudioContainer (`audioContainerPath`). The syntax will be the same as before.

FX_WitchBroom.json:

```
{
...
  "fireOnStart": false,
  "audioContainerPath": "@witchbroom:WitchBroomAudio",
  "minPitch": 0.7,
  "maxPitch": 1.3,
  "minVolume": 0.0,
  "maxVolume": 1.0,
  "loopFadeDelay": 0.0,
  "audioContainerPath2": "",
  "particlePrefabPath": "",
  "projectorPrefabPath": "",
  "projectorFading": true,
...
}
```
It is important to note that all fields referencing an asset (often named `xxxPath`) in all JSON will use the same syntax. So for a FX JSON, we could also reference a particle prefab (`particlePrefabPath`) or a projector for a custom decal (`projectorPrefabPath`).