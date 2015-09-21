# Engine architecture

Engine will be build around [Entity component system](https://programmers.stackexchange.com/questions/211708/is-the-entity-component-system-architecture-object-oriented-by-definition) ([Component pattern](http://gameprogrammingpatterns.com/component.html)). The main goal is to offer neccessary tools to start building games with smaller threshold but still leave control for the developer. Purpose is not to offer many out of the box solutions, tutorials will help you to get started.

**Must have**
* Core namespace
  * SFML initialization
  * Windows
  * Framerate calculation :-)
  * Configuration
* Input
  * Keyboard, mouse, controller
  * [Command pattern](http://gameprogrammingpatterns.com/command.html)
* Textures and animation
  * TBD
* Levels
  * TMX-parser
  * Flexible; add more drivers later
* Camera / viewport

***

**Should have**
* Player
* UI
  * Menu
  * Bar-element
* Base entities
  * Fully abstract class, all other entities extend this class
  * Common methods and members  
    * Position (X, Y)
    * Velocity, acceleration
    * Collision (with other entities)
    * Collision (with tiles)
* Text and fonts
* SFX
  * Sound and music

***

**Nice to have**
* Particle system
* State / Scene management
* AI
  * Pathfinding patterns
  * Behavior helpers
    * Events or something, TBD
* Assets cache / resource manager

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