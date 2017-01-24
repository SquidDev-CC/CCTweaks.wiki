CCTweaks provides some optimisations to ComputerCraft's packets, limiting who data is sent to. However, due to their
implementation, mods which add their own computers may not function correctly. If you encounter this issue, [file a bug][1]
on the issue tracker and I should be able to resolve it.

 - `Packets.requireContainer=true`: This requires a player to be registered as interacting with a computer in order to
   accept input from them. As mentioned above, mods which provide a custom computer may not register their GUI as a
   computer and so will not function correctly. If you find such a mod, please [report it to me][1].
 - `Packets.updateLimiting=true`: Only send computer updates (whether the computer is on or blinking) to those within
   render distance. This helps reduce network traffic though the may cause issues. Again, please report if you find
   such issues.
 - `Packets.terminalLimiting=true`: Only send terminal updates to those interacting with the computer. This significantly
   reduces network usage but will not work with mods which do not register the custom computer.

[1]: https://github.com/SquidDev-CC/CCTweaks/issues/new "Report a bug on the tracker"