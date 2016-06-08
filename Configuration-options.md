CCTweaks has a series of configuration options for computers. These are mostly intended for developing ComputerCraft programs, though they can also be used in normal gameplay.

## Computer Timeout
Computers will timeout after 7 seconds (7000 milliseconds). This can be changed with the `computerThreadTimeout` config option:

```cfg
computer {
    I:"Computer timeout"=10000 # 10 seconds instead
}
```

**Note:** Due to how ComputerCraft works `shutdown`, `restart` or `terminate` will have no effect whilst a program is running, so be careful with how you (ab)use this feature.

## Debug API
Lua's [`debug` API](https://www.lua.org/manual/5.1/manual.html#5.9) provides useful functions for finding and tracing errors.

**Important:** Under the normal Lua VM the `debug` API allows accessing the string metatable and therefore communicating with other computers. Only enable this setting if you trust every user (not on a public server). Cobalt does not suffer from this issue.

```cfg
apis {
    B:debug=true # Enable the debug API
}
```
## LuaJC
The LuaJC compiler compiles Lua code to Java bytecode. This produces a 2x performance increase in code. However there may be issues with this code.

```cfg
computer {
    B:luaJC=true
    B:luaJCVerify=true # Produce more informative error messages in the log
}
```

**Note:** If you experience issues whilst LuaJC is enabled, turn on `luaJCVerify` and post your logs to the [luaj.luajc repo](https://github.com/SquidDev/luaj.luajc). Actually, just turn it on all the time.

**Note:** The LuaJC compiler will not work with Cobalt.

## Cobalt
[Cobalt](https://github.com/SquidDev/Cobalt) is an alternative Lua VM. This fixes many of the bugs that LuaJC suffers from and adds additional context to error messages.

Cobalt also adds an alternative timeout mechanism. This handles timeouts differently and catches infinite loops which do not touch ComputerCraft APIs. For instance the following code shuts down the computer without this setting, but produces an error with it.
```lua
while true do end
```
You can enable this with the `timeoutError` option.

```cfg
computer {
    B:cobalt=true
    B:timeoutError=true # Fancier timeout error
}
```

**Note:** There may be compatibility issues when running under Cobalt. If so, please report any issues to the [Cobalt repo](https://github.com/SquidDev/Cobalt).