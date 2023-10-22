Hello Developers!

This page documents the central actor functions _(/module/actor/actor.js)_ that do most of the hard work running things in the background. You may find many of them useful when building new functionality on top of the existing system.

## getFlavorText()
We have a centralized function for handling this task, which has the following structure:
```game.mosh.initRollTable(tableName,rollString,aimFor,zeroBased,checkCrit,rollAgainst,comparison);```

Here are the parameters:
* `tableName`: The Document ID for a table in the Compendium. This can be any table in the Compendium!

Here is what is returned:
*

Here is an example macro for rolling a regular Gunshot Wound:

```game.mosh.initRollTable(`XjDU2xFOWEasaZK0`,`1d10`,`low`,true,false,null,null);```

Here is an example macro for rolling a Bleeding Wound with Advantage:

```game.mosh.initRollTable(`ata3fRz3uoPfNCLh`,`1d10 [+]`,`low`,true,false,null,null);```

Here is an example macro for rolling a standard 1e Stress-based panic check:

```game.mosh.initRollTable(`ypcoikqHLhnc9tNs`,`1d20`,`high`,false,false,'system.other.stress.value','>');```

