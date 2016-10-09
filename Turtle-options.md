CCTweaks allows modifying various aspects of turtles.

## Disable particular actions
Some actions may not be wanted (such as `inspect`). You can disable them with the `tutle.disabledActions` config option. When calling these methods you will get an error message instead, informing you it has been blacklisted.

```cfg
Turtle {
    S:disabledActions <
          inspect
     >
}
```

The actions available are:

 - Compare
 - CompareTo
 - Craft
 - Detect
 - Dig
 - Drop
 - Equip
 - Move
 - Place
 - Refuel
 - Select
 - Suck
 - Tool
 - Turn

## Refuel sources
CCTweaks allows refuling from Redstone Flux (RF) or IC2's EU batteries. By default one "refuel point" costs 25 EU or 100 RF. You can set the value to 0 to disable refuelling from that source.

```
turtle {
    I:fluxRefuelAmount=300
    I:euRefuelAmount=100
}
```

You may wish to fine-tune the amount required depending on difficulty wanted.

**Note:** `refuel all` will not actually work as expected as it limits the turtle to refueling by the stack count. `turtle.refuel()` does work though.
