The ActionQueue lets you chain events, add and remove components/entities, wait for components to reach a certain state, do timed delays, and make callbacks to your functions. I like. Scotchy scotch scotch. ActionQueue is a component. It must be added to an entity to be processed. Here's a basic action queue that waits for a sound to complete before removing an entity. 

```haxe
var aq = newActionQueue() // makes entity which it destroys when queue finishes
    .waitForProperty(deathSound, "complete", true) // wait for sound to finish
    .removeEntity(dyingMonster);
```

The method newActionQueue creates a new entity to put the ActionQueue into. It also marks the queue as destroyEntity, so it will destroy the containing entity when it completes.

You can also make an action queue manually, which is helpful in several cases.

```haxe
var aq1 = new ActionQueue()
    .delay(1.0) // wait 1 second
    .addCallback(myFunc); // call myFunc after 1 second
var e = new Entity()
    .add(aq1);
fuction myFunc(): Void
{
    e.remove(aq1);
    // ... repurpose entity
}
```

See [ActionQueue.hx](https://github.com/scriptorum/flaxen/blob/master/source/flaxen/component/ActionQueue.hx) for a full list of commands.