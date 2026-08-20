# game_programming_patterns
These are my notes from game programming patterns by Bob Nystrom

# Command Design Pattern

## What Did I Learn?

### Syntax

* A function must be declared before it can be called.

### Command Pattern

One programming paradigm for organizing game programming code is to **encapsulate commands as objects**.

The Command Pattern allows an action to be represented as an object rather than being directly tied to an input or actor. This makes it possible to track, store, and manipulate commands independently.

One useful application is **command tracking**. For example, a game could maintain a list of commands executed by a player and later replay those commands to reproduce the player's actions.

## Why Does It Matter?

The Command Pattern allows the **actor, action, and input** to be generalized and separated from one another.

Instead of directly connecting an input to a specific action, a command can act as an intermediary:

```text
Player Input
     ↓
  Command
     ↓
   Action
     ↓
   Actor
```

This creates a general-purpose input handling system where the behavior of commands can be changed or extended without necessarily changing the input system itself.

This separation can make game code more:

* Flexible
* Reusable
* Maintainable
* Easier to extend

## Where Would I Use This in a Game Engine?

One example from the text is using the Command Pattern to create an **input handling system**.

This approach can allow different inputs to trigger different command objects, which then execute actions on game objects.

Another use case is **storing commands in memory**. A game could record the commands executed during gameplay and later replay them.

This could be useful for:

* Replays
* Undo systems
* Recording gameplay
* Automated testing
* Debugging
* Network synchronization
* AI behavior playback

## What Questions Do I Still Have?

* If the Command Pattern is already implemented in modern game engines such as Unity, Godot, and Unreal Engine, what is the benefit of rebuilding an input system from scratch?
* Are there additional functionalities or use cases that I am not yet aware of?
* How does input handling actually work at a lower level?
* How does a game engine receive input from a player's keyboard, mouse, or controller?
* Is there a way to create a basic C++ program that reads input from a controller and passes that input into a game?
* How do modern game engines translate raw hardware input into game actions?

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

# Observer Design Pattern

## What Did I Learn?

An **observer** is a decoupled object that keeps track of specific actions by receiving notifications from other areas of the code, such as the physics system.

There are several ways to implement the Observer Pattern in code, with different approaches addressing concerns such as dynamic memory allocation and multithreading.

The Observer Pattern allows objects to subscribe to events and receive notifications when those events occur without needing to be tightly coupled to the system generating the event.

## Why Does It Matter?

An observer serves as a **bottom-up, one-way communicator**, allowing an object to react to events that happen elsewhere in the code.

This helps reduce dependencies between systems and makes it easier to modify or extend individual systems without affecting the rest of the codebase.

## Where Would I Use This in a Game Engine?

Modern **achievement, audio, and UI systems** are examples of systems that can benefit from the Observer Pattern.

For example, when an important event occurs in a game, such as completing an objective, the achievement, audio, and UI systems could each receive a notification and respond independently.

This provides a way to decouple these systems from the events and reactions happening throughout the rest of the codebase, helping keep the infrastructure cleaner.

## What Questions Do I Still Have?

* What is the **Gang of Four**?
* What is **data binding**?
* How does the Observer Pattern differ from an **event system**?
* How are observers typically managed in a large game engine?
* What are the performance implications of having many observers listening for events?

# Singleton Design Pattern

## What Did I Learn?

**Game Programming Patterns** recommends avoiding the use of singletons and instead focusing on other ways of instantiating global objects. One option the book suggests is to use already global classes like *Game* or create a *Service Locator*.

## Why Does It Matter?

*Singletons* come recommended by some and not so much by those working directly in the industry. When creating globally accessible resources it is best to consider strongly what benefit that has to the architecture of the code and seek workarounds which promote 
[Aspect Oriented Programming](https://en.wikipedia.org/wiki/Aspect-oriented_programming)

## Where Would I Use This in a Game Engine?

In a game engine it is important to promote healthy programming practices and design choices that benefit everyone involved in a game development team. Singletons can cause issues in the games architecture and other engineers ability to test my code. Best to find workarounds for this.

## What Questions Do I Still Have?

* What is *Aspect Oriented Programming*?
* What is a *Service Locator*?
* How can I workaround *Singletons*?







# State Design Pattern

## Lessons Learned
* There are several ways to implement state in a finite state machine
* One such way involves defining state as an enumerator and switching on that enumerator
* Another way is to use object inheritance to encapsulate the state of an object internally
* Finally, you can use a state stack to keep memory of the previous state and switch between them

## Justification
The state design pattern is useful for solving complex code that is very error prone. It has its limitations in what it can do, but for simple state switching finite state machines are the way to go.

## Game Engine
Finite state machines are useful when defining user input and behavior for a character controller.

## Questions:
1. When do I use a finite state machine?
2. What are behavior trees and planning systems?
3. What is a virtual method? What does the declaration virtual mean?
4. How do you define an enumerator?

