# Engine architecture

Build engine with ECS pattern. Offer tools to build game _easily_ and give reasonably big control for the developer to decide rest of the design. Purpose is not to offer many out of the box solutions.

[Component pattern](http://gameprogrammingpatterns.com/component.html)
[Entity component system](https://programmers.stackexchange.com/questions/211708/is-the-entity-component-system-architecture-object-oriented-by-definition)

* Core initialization
  * SDL Initialization (or OpenGL?)
  * Windows
  * Configuration
* Input
  * Keyboard, mouse, controller
  * [Command pattern](http://gameprogrammingpatterns.com/command.html)
* Text
* Sound
* State / Scene management
* Assets
* Textures and animation
* Entities
* Levels
* Camera
* Particle system

* Player
* AI
  * Pathfinding
  * Behavior
* UI
  * Menu
  * Bar-element

# Fundamentals

* Keep the codebase simple
  * Code readability and maintainability always before abstractions and optimizations
  * Abstractions come later if they make sense
* Consistency across all files
  * Formatting
  * Naming
* Code portability
  * Should compile on Windows, Linux and OSX

Obligatory list of buzzwords: Modularity, separation of concern, KISS, DRY.