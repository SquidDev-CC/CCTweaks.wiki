You may wish to read a similar section on [the CCTweaks-Lua wiki][1]. This details all computer related configuration
options not detailed here.

## Sponge tick limiting support
[Sponge][2] recently added the option\* to disable TileEntities ticking outside a specified radius. Whilst this is
benificial for server performance, it does result in computers shutting down if left alone. CCTweaks adds an option
to suspend computers which are still loaded but outside the tick radius. The computer still recieves events, but does
not process them until ticked again.

You can enable this suspending of computers by setting `Computer.suspendInactive` to true.

\* Enabled through `tileentity-activation` in `global.conf`.

## Monitor light levels
CCTweaks adds the option for monitors and advanced monitors to give off light. There isn't much more to say than this.
These light levels can be changed with the `Misc.monitorLight` and `Misc.advancedMonitorLight` options, setting them to
0 to disable.

![](images/monitor-light.png "A monitor giving off light")

## Pocket ender modem
ComputerCraft provides a wireless varient of pocket computers, but no ender modem varient. Whilst there is limited use
of such a computer, CCTweaks provides a pocket upgrade for it anyway. This can be disabled by setting
`Misc.pocketEnderModem` to false.


[1]: https://github.com/SquidDev-CC/CCTweaks-Lua/wiki/Configuring-computers "Configuring computers"
[2]: https://www.spongepowered.org/ "The SpongePowered webiste"