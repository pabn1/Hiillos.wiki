# November 27th
Yesterday we discussed the implementation of an event system to the game engine and also possible need for analytics system. This would provide us with test data which would be useful when other people play the game. It would allow us to see how people play the game, what sort of mechanics they mostly use, what they don't use, and what are the easiest and hardest spots of the game. This helps us to design the flow of the game. It needs to be challenging enough at all times but not so difficult that it becomes frustrating.

The event system of the game engine seems like a tricky thing to do. It would mainly have mechanics in the game respond to events that are fired when something is the game happens. It is yet unsure if the inputs are going to be handled as events.

Finally, we went over the scene system once again. We need to be able to make a simple game with the engine at this point and we want to have the game engine to be able to respond to all the challenges that making a simple game persents. In the first game we would have scenes for game, menu, and scores. Maybe at some point we will have options for changing controls and audio settings. At this moment making of the game takes still a lot of time and we need to fiddle a lot of things around but I'm confident that in Ludum Dare we will have an engine that's able to handle most challenges head on.

# November 20th
Yesterday we were discussing about the scene manager. The idea with that one is that all scenes, such as game, manual, splash, and inventory are going to be stored in a container and whenever a scene is exited it is removed from the container.

The problem with the scene manager appears to be that if we want to use some assets in one of the scenes then rendering them will be a bit of a feat. First we need to ask the scene manager to take all of the assets that need to be rendered from the scene, then we need to ask the window class to take those things from scene manager, then we need the window class to ask the asset manager where the assets are, and then we can finally render them. 
We were also discussing the usage of Overlap2D and were trying to find out how to do lighting in it.

In overlap2D you first need to have an image that you want to light. Then you select a light and put it in the scene. Then you go to the level properties, enable lighting, select ambient light color, and press OK. The ambient light shouldn't be white because then you can't tell the difference between objects that are lit and that are not. After this you select the image, add a polygon component to it, and then click the make default button. Then you select the light and uncheck the “is Xray” checkbox. This allows you to light only like the borders of objects.

Lastly we were discussing about Ludum dare. This game jam starts in 11th of December. We were thinking about making a game in the jam and since we have 72 hours to make it it'll probably be possible. We don't know the theme of the challenge there yet but we’re going to try to make something. We need to test the engine and what it is like to make an actual game with it.

Regarding the game engine there’s going to have to be functionality for saving the game state. The game itself is going to have selected locations where the player can save their progress. In these cases the progression, meaning the player items, statistics, and level states, are saved in a file.

# November 19th

We decided to start using another level editor besides Tiled. The idea came from problems with the Tiled level editor. Mainly the issue is its usage of XML. The idea has always been that we would be using a editor which operates with JSON files. So, I started looking for another editor which could handle our needs and also output JSON. I happened to remember that we had been looking for another editor before and ran into this one level editor that wasn't tile-based but which also was done with Java: Overlap2D.

Overlap2D seems to be quite capable of doing everything we want but there are some problems with it. First and foremost we need to make a runtime for the Overlap2D data because there is no runtime for C++ language at all. Luckily the documentation of Overlap2D includes helpful tools for using the data . There seems to be a documentation for creating a custom runtime.

Initially the interface of the editor feels kind of weird in the same sense that Blender feels weird. I don't, however, think that it's gonna be a problem. The editor seems really simplistic when you look at the menus and the tools that are spread around the user interface. But looking at the video that the creators of the editor supply at the front page of the program it seems that it should be capable of a lot of interesting things. It is certainly more capable than Tiled, but on the other hand we're going to have to figure out a way2Do the levels in a completely different way.

Overlap2D doesn't use tiles. This means that all of the levels are created out of objects that can be of different sizes. This doesn't necessarily presented problem and it might even make the levels look a little bit more interesting than if they were just plain tile-based.

One of the problems we were discussing regarding Overlap2D is trying to figure out whether or not the editor is going to be developed in the future. There are some alternatives to Tiled and Overlap2D, such as an online Tile Map Editor at apps.elias.media. This editor doesn't, however, work too well on Chrome which in itself is a problem. Also it's lacking some features such as a tile brush that would automatically do borders on the tile sections and the fill tool of the editor is very buggy.

One of the good things with Overlap2D is that since it is made with Java you can also use it on Linux and Mac. The good thing about creating our own runtime is that we can only select to support the features of the editor that we actually need in our game. What we also need to consider regarding the new editor is how well it fits together with box2d. I personally don't think it's going to be a problem since they seem to be very similar mechanically. They both deal with polygonal type of shapes that should glue together very nicely. The problem with Tiled, I always thought, was that having tile-based data for box2d would most likely caused some sort of problems. 

Lastly, we were discussing about maybe developing our game with another engine, such as Unity or Unreal. We came to the conclusion that the interesting part of creating games is working on the low level stuff, which in turn means that we are going to try and develop our games from bottom up  ourselves.
