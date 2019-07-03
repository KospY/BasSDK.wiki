Since update 6.1, the game feature and in-game console that can be activated by pressing `F8`.

![](https://i.imgur.com/0QXvQ9h.png)

This console is pretty usefully to check if your mod is loading correctly, and it's also possible to use the console to type commands by clicking on the commands line. To get the list of available commands, just type `help`.

Plugins can also add their own commands, to do that, just add the `ConsoleMethod` attribute to any static method in your plugin.
Here is an example for a new command that spawn a cube at a position:

```
using UnityEngine;
using IngameDebugConsole;

public class TestScript : MonoBehaviour
{
	[ConsoleMethod( "cube", "Creates a cube at specified position" )]
	public static void CreateCubeAt( Vector3 position )
	{
		GameObject.CreatePrimitive( PrimitiveType.Cube ).transform.position = position;
	}
}
```

For more information about the debug console, you can check it's Github page: https://github.com/yasirkula/UnityIngameDebugConsole

---

Notes: If the mouse click is not working, check if the controller pointer is not looking at an UI and if the game is paused (in this case just close the console and press Space to unpause it).

