# Making Custom Components
A Component is a non-static class which inherits from `Component`

A simple, functioning Component is shown below. Note, however, that writing a debug message each frame will make the game run rather slowly, it is just there for show.

```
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

