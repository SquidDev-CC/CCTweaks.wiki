# Turtle tweaks
These are tweaks that affect turtles. They are found under the 'Computer' config section.

## Disable particular actions
Some actions may not be wanted (such as `inspect`). You can disable them with the `Disabled turtle actions` config option:

```
computer {
    S:"Disabled turtle actions" <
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

## Refuel from Redstone Flux
Anything that implements IEnergyContainerItem (Flux capacitor, energy cell, etc...) can be recharged from:

```
computer {
    # Enable refuel from redstone flux items
    B:"Flux refuel"=true

    # Amount of flux required for one refuel point
    I:"Flux refuel amount"=100
}
```

You may wish to fine-tune the flux amount depending on difficulty wanted.

**Note:** `refuel all` will not actually work as expected as it limits the turtle to refueling by the stack count. `turtle.refuel()` does work though.