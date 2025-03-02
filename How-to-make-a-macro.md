Hello Wardens!

You might run across a situation where you need to create a macro that we don't have in the system. If you do, we have some step-by-step instructions on how to do so.

You can make a macro by clicking on an empty space on the hotbar, set the Type to Script, and enter some code!
![image](https://github.com/Futil/foundry-mothership/assets/17795348/b3eb4864-01d5-49aa-9508-800c652340d3)

## Rolling on a Table
We have a centralized function for handling this task, which has the following structure:
```game.mosh.initRollTable(tableId,rollString,aimFor,zeroBased,checkCrit,rollAgainst,comparison);```

Here are the parameters:
* `tableId` : `string` The Document ID for a table in the Compendium. This can be any table in the Compendium!
* `rollString` : `string` The roll string you want to perform. This supports [-] or [+], with rolls typically looking like this: '1d100 [+]'.
* `aimFor` : `string` Define what direction advantage is. If a lower number is better, put 'low'. If a higher number is better, put 'high'.
* `zeroBased` : `boolean` Is this a zero based roll (0-9 or 0-99), or is this a regular roll?
* `checkCrit` : `boolean` Should we check for a critical hit? (doubles)
* `rollAgainst` : `string` Are we rolling against a player attribute? Or is this just a generic table roll?
* `comparison` : `string` If this is comparing against a player attribute, do we want a higher number or a lower number?

Here is an example macro for rolling a regular Gunshot Wound:

```game.mosh.initRollTable(`XjDU2xFOWEasaZK0`,`1d10`,`low`,true,false,null,null);```

Here is an example macro for rolling a Bleeding Wound with Advantage:

```game.mosh.initRollTable(`ata3fRz3uoPfNCLh`,`1d10 [+]`,`low`,true,false,null,null);```

Here is an example macro for rolling a standard 1e Stress-based panic check:

```game.mosh.initRollTable(`ypcoikqHLhnc9tNs`,`1d20`,`high`,false,false,'system.other.stress.value','>');```

## Rolling a Check or Save
We have a centralized function for handling this task, which has the following structure:
```game.mosh.initRollCheck(rollString,aimFor,attribute,skill,skillValue,weapon);```

Here are the parameters:
* `rollString` : `string` The roll string you want to perform. If null, the user is prompted to select one.
* `aimFor` : `string` Define what direction advantage is. You can put 'low' or 'high'. If null, the user is prompted to select one.
* `attribute` : `string` Which character attribute does this roll use? If null, the user is prompted to select one.
* `skill` : `string` Which character skill does this roll use? If null, the user is prompted to select one.
* `skillValue` : `number` What is the bonus for the selected skill? If null, the user is prompted to select one.
* `weapon` : `object` The weapon (item) object. If null, this is not an attack.

Here is an example macro for rolling a regular Body Save:

```game.mosh.initRollCheck('1d100','low','body',null,null,null);```

Here is an example macro for rolling a Fear Save with Advantage:

```game.mosh.initRollCheck('1d100 [+]','low','fear',null,null,null);```

Here is an example macro showing how you can trigger an attack roll for a weapon:

```game.mosh.initRollCheck(null,'low','combat',null,null,[weapon object]);```

## Modifying an Actor
We have a centralized function for handling this task, which has the following structure:
```game.mosh.initModifyActor(fieldAddress,modValue,modRollString,outputChatMsg);```

Here are the parameters:
* `fieldAddress` : `string` The location in the actor object for the value you want to change.
* `modValue` : `number` If you want to change this value by a specific amount, specify the integer here.
* `modRollString` : `string` If you want to change this value by a roll, specify the roll string here.
* `outputChatMsg` : `boolean` Do you want to output a chat message directly?

Here is an example macro for reducing stress by 1:

```game.mosh.initModifyActor('system.other.stress.value',-1,null,true);```

Here is an example macro for reducing a character's Strength by -1d10:

```game.mosh.initModifyActor('system.stats.strength.value',null,'-1d10',true);```

Here is an example macro for increasing a character's Maximum Stress by 1d10:

```game.mosh.initModifyActor('system.other.stress.max',null,'1d10',true);```

## Modifying an Actor's Item
We have a centralized function for handling this task, which has the following structure:
```game.mosh.initModifyItem(itemId,addAmount);```

Here are the parameters:
* `itemId` : `string` The Document ID for an item in the Compendium. This can be any item in the Compendium!
* `addAmount` : `number` An integer value describing how many of this item you want to add

Here is an example macro for adding/increasing the Nightmares condition of a player by 1:

```game.mosh.initModifyItem('MLPSYfWrwY6R7JDy',1);```

Here is an example macro for adding 6 Bleeding to a character:

```game.mosh.initModifyItem('pxtF1NfletmoFFGV',6);```