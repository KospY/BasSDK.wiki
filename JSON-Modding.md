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