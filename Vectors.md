A Vector is a type of variable which consists of 3 parts. The x, y and z component. 

`Vector myVector = new Vector()` creates a new Vector. It would look like this: (0, 0, 0).

`Vector myOtherVector = new Vector(5, 5)` creates a Vector (5, 5, 0).

`Vector myThreeDVector = new Vector(2, 2, 2)` creates a Vector with a Z component as well. It looks like this: (2, 2, 2)

The constructor takes three arguments which all default to 0 if not set.

## Magnitude
Vectors have a magnitude property. It is accessed like this:

```csharp

Vector myVector = new Vector(1, 2, 3);
float myMagnitude = myVector.Magnitude;
Debug.Log(myMagnitude.ToString());
```

The magnitude is the length of the vector. 
In C# a magnitude of a Vector can be calculated like the below:
```csharp
Math.Abs( Math.Sqrt( Math.Pow(x, 2) + Math.Pow(y, 2) + Math.Pow(z, 2) ) )
```

In English, it is the square root of the sum of the squares of each of the x, y and z components.

## Normalizing
A normalized Vector has a magnitude of 1. Each of the components are correctly scaled down until the magnitude equals 1.

Vectors are normalized using the following snippet.
```csharp
aVector.Normalize();
```

## Operators
Arithmetic operators can also be applied to Vectors.

`+` (addition) is equivalent to adding each of the corresponding components together.

`-` (subtraction) does the same but takes away.

`*` (multiplication) must be between a float and a vector. Each part is multiplied by the single number.

`/` (division) must be between a float and a vector. Each part is divided by the single number.

## Static fields
The Vector class contains four different static fields for Up, Down, Left and Right. These are shown below.
```csharp
public static readonly Vector Up = new Vector(0, 1);
public static readonly Vector Right = new Vector(1, 0);
public static readonly Vector Left = new Vector(-1, 0);
public static readonly Vector Down = new Vector(0, -1);
```

## Other methods
### `RotateToWorld(Vector a)`
`RotateToWorld()` takes one vector as a parameter. The engine coordinate system uses top right as the origin, this function rotates vectors from an origin of bottom right (simpler to visualise and develop with) to top left, the actual system used by the engine.