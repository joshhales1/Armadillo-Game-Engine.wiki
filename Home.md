 # Welcome to the Armadillo Game Engine wiki!

The Armadillo Game Engine is a game engine designed for beginners in game development and working with engines like Unreal and Unity. Armadillo itself was heavily influenced by Unity, using the same language and similar structure. Developers who have used Unity before will feel comfortable with this engine and those learning it will have a far simpler jump to Unity in the future. A basic understanding of C# will greatly help when developing with this engine but could be picked up along the way in theory.

The entire engine is based on a simple hierarchy, it is as follows.

## The Game
"The Game" is an object under which all the other elements sit. Most notably it contains a list of GameObjects which are currently active in the scene. It also contains many other elements such as giving user information to the renderer and input manager.

On a technical note, "The Game" is actually a static class in C#.

## A GameObject
There are a number of GameObjects in a scene. GameObjects are objects which can be moved around, rendered and many other things. A character would be a GameObject, a wall would be a GameObject, an enemy would be a GameObject. GameObjects have a name and most notably a list of Components.

A GameObject is actually a type which is instantiated and also contains methods like `Dispose()`.

## Components
Each GameObject has a list of components, every frame each component has its `Update()` method executed. When a GameObject enters the world each of its components executes the `Start()` method. There are a couple of prebuilt components such as the Transform component, which tracks its position, and the Sprite Renderer component, which renders it in the console.

Writing components is the main method for executing code on objects after the game has started.

C# wise, a Component is non-static must inherit from the `Component` class. To add `Update` code it must be overridden. See the Component wiki page itself for more info.

## Conclusion
To wrap it up:
* The game is made up of lots of GameObjects
* Each GameObject is made up of lots of Components
* Each frame the Component code is executed.

Take a look at the rest of the wiki pages for more practical scripting information!
