# The Game class

The Game class is a public static class which manages all the core elements of the game. It contains the following methods:

## `Start()`
```csharp
public static void Start(int xwidth = 20, int yHeight = 20, int renderMode = 2)
```

The `Start()` method starts the game. The first two parameters are the height and width of the window, the final parameter is the render mode.

### Render mode
Single render mode renders one character per character on the screen. This results in a sprite which is 3 x 3 characters to appear rectangular due to the fact that each characters height is about twice its width.

Double render mode renders two characters in a row next to each other. This results in sprites appearing truly square without having to type each sprite to have multiple characters. 

Double is the default mode.

To use single render mode the `renderMode` parameter must be `1`. 
Double render mode is `2`.

## `Stop()`
```csharp
public static void Stop()
```
Ends the game cleanly and correctly.