# Using the Debug class

The debug class contains 3 methods. Each writes a message to the `log.txt` file which is created in the same location as the main executable. It also prints the most recent message to the top of the game window.

```csharp
Debug.Log("Hello world!");
Debug.Warn("Hm, hello world?");
Debug.Error("HELLO WORLD!!!");
```