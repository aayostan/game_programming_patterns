# game_programming_patterns
These are my notes from game programming patterns by Bob Nystrom

# Commands

## What Did I Learn?
*Syntax
You must declare a function before you call it.

One programming paradigm for organizing game programmer code is to encapsulate commands as objects
This allows for such things as command tracking to replay a clients game scenario by keeping a list
  of the commands used and then rehashing them

## Why Does It Matter?
The command pattern allows for generalization of the Actor, the action, and the input. It creates
a general purpose handler for input which you can redefine how you like.

## Where Would I Use This in a Game Engine?
One example from the text is using this command structure to create an input handling system. This is
likely how modern input handling systems are implemented. Another use case from the text shows how
commands can be stored in memory to allow for the replaying of actions.

## What Questions Do I Still Have?
If this is already implemented in modern input handling systems like Unity, Godot, and Unreal, what's
the need to rebuild it from scratch? Are there functionalities that I am unaware of that this allows?
How does the handling of input work? Is there a way to create a basic C++ script that takes input from the player's controller and passes output to the game I'm creating?

# Flyweight Design Pattern

## What Did I Learn?

* `auto` is not allowed in every context. For example, it cannot generally be used to declare non-static data members of a class.
* I need to include the `<vector>` library to use `std::vector`.
* A **mesh** is a collection of points, or vertices, that defines the shape and geometry of an object.
* A **texture** is a collection of pixels (texels) that can be applied to the surface of a mesh.
* The **Flyweight Design Pattern** defines a class containing information that can be shared between multiple instances of an object.
* The purpose of the Flyweight pattern is to **reduce memory usage by sharing common data** rather than storing duplicate copies for every object.

### Example

If I have thousands of trees in a game, each tree may have unique information such as:

* Position
* Rotation
* Scale

However, many of those trees may share the same:

* Mesh
* Texture
* Material

Instead of storing a separate copy of this data for every tree, the Flyweight pattern allows the trees to reference shared data.

```text
Tree Instance
├── Position
├── Rotation
├── Scale
└── Reference → Shared Tree Data
                  ├── Mesh
                  ├── Texture
                  └── Material
```

## Why Does It Matter?

**VRAM (Video RAM)** on a graphics card is limited, and communication busses are limited.

If every object in a game stores its own copy of identical meshes, textures, and other resources, memory usage can grow quickly.

By sharing common resources between instances, a game engine can:

* Reduce memory usage
* Reduce duplicate data
* Support more objects in a scene
* Make better use of limited VRAM
* Potentially improve performance by reducing resource duplication

The more data that can be shared between objects, the more objects the hardware may be able to accommodate.

## Where Would I Use This in a Game Engine?

The Flyweight pattern would be particularly useful when generating large environments containing many instances of the same type of object.

For example, a game might contain thousands of trees.

Instead of giving every tree its own copy of the mesh and texture, each tree could reference shared tree data:

```cpp
class Tree
{
public:
    Vector3 position;
    Vector3 rotation;
    Vector3 scale;

    const TreeData* sharedData;
};
```

The same concept could be applied to:

* Trees
* Rocks
* Grass
* Terrain objects
* Buildings
* Props
* Particles
* Repeated environmental objects

This allows each object to maintain its unique state while sharing expensive resources with other instances.

## What Questions Do I Still Have?

* Why would I put `const` **before and after** a function declaration?
* What is a **static variable**, and how is it different from a normal variable?
* How does a game engine actually manage and store shared resources such as meshes and textures?
* How does the Flyweight pattern interact with resource managers or asset systems in a real game engine?

