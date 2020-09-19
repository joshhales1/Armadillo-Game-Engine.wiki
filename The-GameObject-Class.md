# GameObjects

The GameObject is the core component in the game. It contains components which makes the game function.

The GameObject class contains 4 methods regarding components.

## Display name
Every GameObject has a display name. To set it use:
```csharp
GameObject myObject = new GameObject();
myObject.DisplayName = "Hello world";
```

When debugging this can be very helpful.

## Adding components
```csharp
public T AddComponent<T>()
```
This method creates a new component of the specified type and adds it to the GameObject. For example:
```csharp
GameObject myObject = new GameObject();
myObject.AddComponent<Transform>();
```

This snippet creates a Transform component and adds it to the GameObject. This function also returns a reference to the newly created object so:
```csharp
GameObject myObject = new GameObject();
Transform transform = myObject.AddComponent<Transform>();
transform.Position = new Vector(10, 10);
```

## Adding existing components
```csharp
public void AddExistingComponent<T>(T c) 
```
This method adds a component that has already been instantiated to an object. For example:

```csharp
Transform newTransform = new Transform(); // Creating a component but not adding it.
newTransform.Position = new Vector(10, 10);

GameObject myObject = new GameObject();
myObject.AddExistingComponent<Transform>(newTransform);
```

## Referencing a component
```csharp
public T GetComponent<T>(bool addIfNotPresent = true) where T : Component
```

This method gets a reference to the first component of the specified type on the object. For example, getting a reference to the Sprite Renderer component:
```csharp
GameObject myObject = new GameObject();
myObject.AddComponent<SpriteRenderer>();
SpriteRenderer spriteRenderer = myObject.GetComponent<SpriteRenderer>();
```

## Removing components
```csharp
public void RemoveComponent<T>(T c)
```

This function removes the provided component. It gives a debug warning if the component isn't attached to the GameObject exist.
```csharp
GameObject myObject = new GameObject();
SpriteRenderer sr = myObject.AddComponent<SpriteRenderer>();
myObject.RemoveComponent<SpriteRenderer>(sr);
```

## Destroying the GameObject
```csharp 
public void Dispose()
```
This function removes the GameObject from the game and destroys it. It is removed at the end of the loop for this frame.

```csharp
GameObject myObject = new GameObject();
myObject.Dispose();
//Attempting to access the object the frame after it has been destroyed will result in errors.
```

