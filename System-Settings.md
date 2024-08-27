Hello Wardens!

This page documents all of the settings available in the current system.

## Rolltable Configuration
![image](https://github.com/user-attachments/assets/a768b6a8-d968-4bda-8c18-146d261fa86f)

Opens up an advanced configuration dialog where you can enter a replacement for any built-in roll table. Currently, the replacement roll table must exist in a compendium. You can find out how to export roll tables in your world to a compendium [here](https://foundryvtt.com/article/compendium/). Once you have a suitable table in a compendium, you can find out the ID by hovering over the globe icon in the top left of your roll table _(after bringing up the edit dialog)_:

![image](https://github.com/user-attachments/assets/09efb0d5-e0d5-41c4-a4fc-a948f02391f5)

To substitute an official table for your own, delete the existing ID in the menu and paste your own: 

![image](https://github.com/user-attachments/assets/15dc1ed2-da83-46d5-ba64-2a77c88fec45)

## 1e Rules
![image](https://github.com/user-attachments/assets/be9db421-5aa5-456b-9ea0-d47592b8efaa)
Enables all systems to use the First Edition version of the rules. Checked by default.

## Macro Target
![image](https://github.com/user-attachments/assets/3eae1c86-36a6-4850-adec-5bfbd2bce6b6)

This setting controls which actors our macros target. There are two options:
* `Currently selected character for the player` - To select a character, modify your User Configuration in the Players menu located in the lower-left of the interface
* `Currently selected token(s) in the scene` - To select token(s), click or draw a box around token(s) in the current scene

## Critical Hit Damage
![image](https://github.com/user-attachments/assets/5bf2a5b3-9ff7-4c8c-a439-c36c751fe1de)

This setting determines what happens when a player rolls a critical on a weapon attack. There are several options:
* `Roll with advantage` - Rolls twice and keeps the highest result _(selected by default)_
* `Double the damage result` - Multiplies the damage result value by 2
* `Double the damage dice` - Rolls an additional set of damage die, adding to the result
* `Maximum possible damage result` - No roll occurs, you deal highest possible damage
* `Defer to each weapon's critical damage` - Roll the critical damage specified in each weapon
* `No critical damage` - No bonus applied when a critical occurs

## Damage Dice Theme
![image](https://github.com/user-attachments/assets/ebc0ef54-63f6-4318-b52a-0d5d024fe7ff)

If you have DiceSoNice installed, enter the theme of the dice you want for dealing damage. By default, this is set to the theme included with our system.

## Panic Die Theme
![image](https://github.com/user-attachments/assets/3bcdc227-71fd-4e49-ad87-a60f69a01e0c)

If you have DiceSoNice installed, enter the theme of the dice you want for making a panic check. By default, this is set to the theme included with our system.

## Hide Weight
![image](https://github.com/user-attachments/assets/8b465492-014d-4246-a65f-53c8cf4f4f17)

This turns off the house rule related to encumbrance by [traaa.sh](https://www.traaa.sh/): [Link](https://www.traaa.sh/mothership-house-rules)

## Use Calm?
![image](https://github.com/user-attachments/assets/51cd4721-bffb-4367-897c-c9ee302cb200)

Disabled by default, this turns on Calm for Mothership by [traaa.sh](https://www.traaa.sh/): [Link](https://www.traaa.sh/calm-for-mothership)

## Use Android Panic Tables?
![image](https://github.com/user-attachments/assets/f786a43e-483e-4fab-9398-42746674a771)

Disabled by default, this turns on Android panic tables for both Panic and Calm:
* Android Calm Table by @Amputret on the Mothership Discord: [Link](https://docs.google.com/spreadsheets/d/1DEzaacFv9Bo4_cB5x9uNkyjQ6BCX61e2NwAETBNcMto/edit?gid=0#gid=0)
* Android Panic Table by Fiona: [Link](https://miro.medium.com/v2/resize:fit:4800/format:webp/1*nYfDLokHhTimKYP8MWycDA.png)

## Auto Stress Gain on Failures?
![image](https://github.com/user-attachments/assets/81669026-c11a-4806-b53e-0cb21ef50e6e)

Mothership prescribes gaining panic when failing rolls. Enabled by default, uncheck this to no longer automatically apply stress in these cases.