# The Sprite Renderer Component

The Sprite Renderer Component is the component designed to draw the sprite to the screen. It requires a Transform component to function. A sprite is only changed if its transform has changed.

It contains one non-static method. 
## Setting the sprite
```csharp
public void SetSprite(char[,] sprite)
```
The set sprite method is used to set the sprite text of a Sprite Renderer component. It accepts an array of chars. This must NOT be a jagged array.

## Turning a string into an array
This static method turns a string into an array of characters.
```csharp
public static char[,] StringToSpriteText(string str, int width, int height)
```
Entering the string, width and height, it generates an array of characters which can be given straight to the `SetSprite()` method.