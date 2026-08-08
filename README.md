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
