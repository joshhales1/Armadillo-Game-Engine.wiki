# The Transform Component

The Transform Component is one the most important components a GameObject has. It sets its position in the world and is key for many other components like the Sprite Renderer. It is good practise to give all GameObjects a Transform as many other components will rely on its existence. GameObjects such as Managers or similar would not necessarily need a Transform and would mean they do not exist in the world but only in the game.

## Position
The Transform Component has a Position property which is a Vector. It is fully public and accessible. The Transform Component is accessed like any other component. An example moving a GameObject is shown below:

```csharp
Vector newPosition = new Vector(5, 5);
Transform transform = myGameObject.GetComponent<Transform>();
transform.Position = newPosition;
```



 