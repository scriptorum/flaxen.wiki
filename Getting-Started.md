###Create Flaxen
Subclassing Flaxen is the recommended method to initialize it.

```haxe
class MyFlaxenApp extends Flaxen
{
	public static function main()
	{
		new MyFlaxenApp();
	}

	override public function ready()
	{
		// Setup here...
		var e:Entity = newEntity("player"); ...
	}
}
```

In the ready() method is where you add systems, create entities, and populate entities with components.

You may override the constructor to provide custom Flaxen settings. It's also *possible* to intialize Flaxen without subclassing, but then Flaxen does not wait for HaxePunk to initialize the scene, which may have repercussions. Ye be warned! 

```haxe
var f = new Flaxen();
var e:Entity = f.newEntity("player");
```

*NOTE: All code examples are given as if they are within a subclassed Flaxen. However, in a handler, or in a system, you will need to prefix these calls with `f.` to reach the Flaxen object.*

###Accessing Ash

The ash [engine](https://github.com/nadako/Ash-HaXe/blob/master/src/ash/core/Engine.hx) contains all your entities and systems. You can access it directly from Flaxen at any time.

```haxe
ash.entityAdded.add(myAshEntityAddedHandler); // get notified when an entitiy is added
```

###Entities

First, you need some entities! You can create a new, named entity with newEntity. This entity will be added to Ash, so it can be seen by systems.

```haxe
var e1 = newEntity(); // create new entity with generated name
var e2 = newEntity("sun"); // creates entity named obj
var e3 = newEntity("planet#"); // creates an entity with a name that begins with "planet" and ends in a unique digit.
var e4 = newEntity("me", false); // creates "me" but doesn't add it to Ash automatically
var e5 = new ash.core.Entity("you"); // creates "you" with the Ash API, not added to Ash yet, NPE if null
ash.addEntity(e5); // adds this entity to Ash
```

You can retrieve a named entity in a few ways:

```haxe
e = getEntity("moon"); // returns entity if found or logs error
e = getEntity("moon", false); // returns entity if found or null
e = resolveEntity("moon"); // returns entity, if not found creates it
ash.getEntity("moon"); // returns entity if found, faster call but NPE if null
```

And entities can be removed a few ways:

```haxe
removeNamedEntity("moon", false); // returns true if removed, false if not found
removeNamedEntity("moon"); // returns true if removed, or throws error 
removeEntity(moonEnt, false); // returns true if removed, false if not found
removeEntity(moonEnt); // returns true if removed, or throws error
ash.removeEntity(moonEnt); // no confirmation, faster call but NPE if null
```

###Components

Components are constructed like any object, and are added to entities. Ash entities also support adding components to them after creation with chaining:

```haxe
var e = newEntity()
	.add(new Hair(Color.SALTNPEPPA)) // newly created component
	.add(BadBack.instance); // cached, shareable component instance
var middleAge = new Age(45);
e.add(middleAge);
```

You can get components from entities a number of ways:

```haxe
var c1 = e.get(Hair); // Gets component or returns null (or throws error if e is null)
var c2 = getComponent("eric", BadBack); // Find entity and component therein, or return null
var c3 = demandComponent("eric", Age); // Find entity and component therein, or throw error 
```

Components are removed from entities through the Ash [entity](https://github.com/nadako/Ash-HaXe/blob/master/src/ash/core/Entity.hx): 

```haxe
e.remove(BadBack); // I'm cured!
```

Flaxen comes with many useful components, but you'll want to add your own to the mix. At its core, a component is simply an object with public data fields, and a constructor. Let's say you wanted a component to track the player, monster, or NPC health. This component has only one field in it, so it's just called *value*:

```haxe
class Health
{
    public var value:Int;
    public function new(value:Int)
    {
        this.value = value;
    }
}
```

Sometimes a component doesn't need to contain any data, its mere presence is helpful enough as a marker. To make such components, you can use a StaticComponent. Extending this class will give you a constructor and a static variable called instance.

```haxe
class IsCorpse extends StaticComponent
{
}
```

You can add your components to any entity, and modify them just like any pre-built component:

```haxe
e1.add(new Health(100));

var health = e2.get(Health);
health.value = 50;

e3.add(IsCorpse.instance);
```

####Note on Sharing Components####

In some cases, component instances *can* be shared between entities. If you want multiple entities to have the same position and move at the same time, they could share a Position component:

```haxe
var pos = Position.zero();
var e1 = newEntity().add(pos).add(anImage);
var e2 = newEntity().add(pos).add(otherImage);
pos.add(5,0); // both entities move 5 pixels to the right
```

Sharing components that are processed by systems may have a deleterious effect. Consider this consequence of sharing Position:

```haxe
var vel = new Velocity(5,0);
e1.add(vel);
e2.add(vel);
```

Since both entities have a Position and a Velocity, the MovementSystem processes both entities. The Velocity is applied to the shared Position object twice, effectively doubling its speed. The trick here is to only add Velocity to one of the entities, or even create a new entity for this purpose.

Components that have no values can and should be shared (which is why I built the StaticComponent class).

###Systems and Nodes

When you initialize Flaxen, it adds a set of pre-built systems to Ash. There are additional pre-built systems you can add. Once added, the update function in each of these systems will run in a loop, processing entities and responding appropriately.

* ModeSystem
* UpdateSystem
* ActionSystem
* TweeningSystem
* RenderingSystem
* AudioSystem

 To add a system is pretty durn simple. 

```haxe
addSystem(MySystem);
```

Systems are processed in the order they are added.

Build your own systems and nodes to handle game logic. Let's say you wanted to check if any entities have recently died.

```haxe
class DeathSystem extends FlaxenSystem
{
    public function new(f:Flaxen) // Access flaxen through "f"
    { 
        super(f); 
    }

    override public function update(time:Float)
    {
        for(node in ash.getNodeList(HealthNode))
        {
            if(node.health.value <= 0)
            {
            	var e = node.entity;
            	e.remove(Health);
            	e.add(IsCorpse.instance);
            	f.newSound("gasp-ack-dying.wav");
            }
        }
    }
}
```

Systems employ a speedy filtering mechanism called Nodes to get at just the entities that apply to them.

```haxe
class HealthNode extends Node<HealthNode>
{
    public var health:Health;
}
```

Only entities with a health component will be returned by getNodeList(). In this case we only have one component we're looking for, but you could specify multiple components, and they would all have to be present in the entity for getNodeList to include it. Ignore the fact that it looks weird having a class extend a typed version of itself, that's a strange Ash-ism but it works. Just effin weird. Super weird.