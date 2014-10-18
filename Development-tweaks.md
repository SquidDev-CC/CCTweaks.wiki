These are a collection of tweaks for single player, to help make code easier to debug.

## Whitelisted globals
By default some globals are set to `nil` when the computer is turned on. You can set which ones to whitelist with the `Whitelisted globals` config option.

```
computer {
    # Globals to whitelist (are not set to nil)
    S:"Whitelisted Globals" <
        debug
     >
}
```

## Timeout
Computers will timeout after 5 seconds (5000 milliseconds). This can be changed with the `Computer timeout` config option:

```
computer {
    # Time in milliseconds before 'Too long without yielding' error
    I:"Computer timeout"=10000 # 10 seconds instead
}
```

**Note:** Due to how ComputerCraft works `shutdown`, `restart` or `terminate` will have no effect whilst a program is running, so be careful with how you (ab)use this feature.