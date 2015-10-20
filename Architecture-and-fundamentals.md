# Engine architecture

Engine will be build around [Entity component system](https://programmers.stackexchange.com/questions/211708/is-the-entity-component-system-architecture-object-oriented-by-definition) ([Component pattern](http://gameprogrammingpatterns.com/component.html)). The main goal is to offer neccessary tools to start building games with smaller threshold but still leave control for the developer. Purpose is not to offer many out of the box solutions, tutorials will help you to get started.

**Must have**

* SFML
  * Should probably fork this
* Configuration
  * JSON? libconfig?
* Input
  * [Command pattern](http://gameprogrammingpatterns.com/command.html)
  * Component / command pattern
* Textures and animation
* Levels
  * TMX-parser
  * Flexible; add more drivers later
* Camera / viewport
* Assets cache / resource manager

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
    * Velocity
    * Acceleration
    * Collision (with other entities)
    * Collision (with tiles)

***

**Nice to have**
* Particle system
* Scene management
* AI
  * Pathfinding patterns
  * Behavior helpers
    * Events or something, TBD

***

From SFML
* Windows
* Text and fonts
* SFX
  * Sound and music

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