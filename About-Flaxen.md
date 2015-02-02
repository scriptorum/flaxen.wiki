##About Flaxen
> You've got Haxepunk in my Ash! You got Ash in my Haxepunk!
Flaxen is a Haxe 3 project that combines [HaxePunk](https://github.com/HaxePunk/HaxePunk) (a game engine) with [Ash-Haxe](https://github.com/nadako/Ash-HaXe) (an entity component system or ECS). Flaxen wraps a HaxePunk engine and provides an interface to manipulate Ash entities. Add some built-in components, and HaxePunk objects maaaaaaagically appear on the screen. This is due to the nodes and systems that map your Ash entities to their HaxePunk counterparts, behind-the-scenes. With Ash, you get a full ECS, instilling complex game behaviors and interaction by building your own systems and components.

Flaxen started as base code I just used for game jams. Pardon the dust as I try to make this project more useful to others. Most of this I typed up without testing it, so that makes me a rotten person.

Flaxen relies on two important projects, Ash and HaxePunk.

###Ash
In a typical ECS, you create entities to represent any kind of game object, whether they are on-screen elements or any state data you'd like to manipulate. To make the entities do things, first you add components to the entities. Components are simple objects that define the characteristics of the entity they belong to. Then you build systems, which observe changes in these components and respond appropriately. Rather than looking through all entities, Ash uses "nodes" to ensure a system only acts upon entities that match its criteria. 

A common example is movement. Give an entity Position and Velocity components. Create a MovementNode referencing both of those. Then add a MovementSystem that looks through all matching entities, updating each Position component based on the values of the Velocity component. For more information about ECS and Ash in particular, here's a [good overview](http://www.richardlord.net/blog/why-use-an-entity-framework) by Richard Lord, the author of original Ash. Ash-Haxe is a Haxe port.

###HaxePunk
HaxePunk is a game library that provides a number of useful constructs. It can be used on its own, separate from Flaxen; visit the [HaxePunk website](http://HaxePunk.com). You don't need to know HaxePunk to use many parts of Flaxen, but it is *super duper* helpful. Flaxen provides built-in components that abstract access to Image, Text, Backdrop, Emitter, Tilemap and Spritemap. Additional HaxePunk objects are available that Flaxen does not support. HaxePunk is a really great library and if you want cross-platform game development but don't care about a full entity component system, just skip Flaxen and use ([HaxePunk](https://github.com/HaxePunk/HaxePunk)) directly. I won't be mad. Seriously.
