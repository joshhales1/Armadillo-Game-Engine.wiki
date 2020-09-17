# Making Custom Components
A Component is a non-static class which inherits from `Component`

A simple, functioning Component is shown below. Note, however, that writing a debug message each frame will make the game run rather slowly, it is just there for show.

```csharp
using System;
using ArmadilloEngine;

public class MyNewComponent : Component
{
    protected override void Start()
    {
        Debug.Log("I'm starting up!");
    }

    protected override void Update()
    {
        Debug.Log("I just updated!");
    }
}
```
The `Start()` method is executed either when the game starts for any GameObjects added before the start or when they are added if the game has started. Use this for setting starting variables, getting references to other objects and similar tasks.

The `Update()` method is called as often as possible. Use this for reading user input and controlling an object after the game has started.

Below is an actual component used in the engine. When on an object it provides basic control with WASD.
```csharp
public class ObjectController : Component
{
	Transform transform;
	protected override void Start()
	{
		transform = Owner.GetComponent<Transform>();
	}
	protected override void Update()
        {
		Vector NextMove = new Vector();
		if (Input.PressedKey == char.Parse("w")) NextMove = Vector.Up;
		if (Input.PressedKey == char.Parse("a")) NextMove = Vector.Left;
		if (Input.PressedKey == char.Parse("s")) NextMove = Vector.Down;
		if (Input.PressedKey == char.Parse("d")) NextMove = Vector.Right;
		transform.Position += Vector.RotateToWorld(NextMove);
	}
}
```

Working through the script, we see a variable called `transform`. This will be used to store the reference to the Transform component of the object this component is attached to. 

In the `Start()` method we reference this Transform component. This is only done once and will save us from getting it to a variable every frame.

In the `Update()` method we first create a new Vector. Then we check which key is pressed down with a series of IF statements. After setting the new Vector to the direction we want to travel in, we `RotateToWorld`. The coordinate system is based on the fact that the origin is in the top left. Vectors are normally written with the origin in the bottom right so this function rotates the Vector round. You could not use the function and write the vectors yourself but it may prove difficult. 

After this, the increment the Position of the Transform by the Vector, this moves the GameObject through the world.