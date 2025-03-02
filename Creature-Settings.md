Default settings: 
![image](https://github.com/user-attachments/assets/d9a4727a-a89b-4ff5-8a51-29177391a718)

## Combat
Enable an independent stat called Combat that can be edited and rolled.

## Instinct
Enable an independent stat called Instinctt hat can be edited and rolled.

## Loyalty
Enable an independent stat called Loyaltyt hat can be edited and rolled.

## Speed
Enable an independent stat called Speed that can be edited and rolled.

## Armor
Enable an independent save called Armor that can be edited and rolled.
When combat automation is implemented on future releases this stat will be taken into account for damage calculation.

## Sanity
Enable an independent save called Sanity that can be edited and rolled.

## Swarm
Change the creature type to "Swarm" and change the combat stat to a Swarm Combat system (with name "Combat W*"). This will not work if stat "Combat" is disabled.

This will scale the combat stat following the formula: RemainingWounds * (Combat w*),
will also scale the damage of the weapons lists to be scaled by wounds following the formula: RemainingWounds * (Damage w*). 

Example:

A creature with "Combat W*" of 10 and 5 remaining wounds will have an efective combat of 50. The same creature having a "Damage W*" of 1d10 will have an efective damage with 5 remaining wounds of 5d10.