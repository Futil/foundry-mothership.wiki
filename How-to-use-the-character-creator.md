# Use the character generator on a character sheet

## Steps:
1. Open character creator
2. Select class
3. Select skills and stats (only if class selected)
4. Make the Rolls
5. Save the character

## 1. Open character creator
For now to open the character creator you need to click on "character generator" on the top rigth corner of an already existing Character, as shown on the picture:
![image](https://github.com/user-attachments/assets/4d9d3aef-e6ad-4fba-be92-06573f4e74e6)

## 2. Select class
![image](https://github.com/user-attachments/assets/9169dcfa-a984-40a5-9714-76dce899d662)
You have two options to fill the class:
* You can fill any text you want (wont use the class system)
* Select a defined class from the drop-down menu (it will show all available class names and theyr sources) as shown on the picture:
![image](https://github.com/user-attachments/assets/e1116fb1-4b42-4a34-a5ba-455e8772d47e)


## 3. Select skills and stats (only if class selected)

If you selected a defined class a series of pop-up will guide you over the skills and stats options for the class. Skills are selected from top to bottom: Master first, then Expert and then Trained. 

Please note that the class stats adjustment are showed in the litle red dot, the big one are for the rolled result. When the character is saved both values will be combined.

Some examples:

### Scientist:

![image](https://github.com/user-attachments/assets/4360ecbc-a4b6-486e-bba5-f28367f1f78d)
![image](https://github.com/user-attachments/assets/5657f7c0-dbd4-4e1b-a1e0-d6f9f6e20769)
![image](https://github.com/user-attachments/assets/d0356bf4-d633-4585-9929-d9537bdea21d)

### Marine:

![image](https://github.com/user-attachments/assets/a8830275-000a-49ba-a118-0b288694e757)
![image](https://github.com/user-attachments/assets/ad3beeb3-0029-4265-a22c-8a5cb3a42194)


## 4. Make the Rolls
To make the rols you have two options, 

### Option A: 
Click on the individual dice-icon of each stat, save and items (patch, trinket and loadout)

### Option B: 
Or click on the roll everything dice to make all the rols at the same time,

Before the roll:

![image](https://github.com/user-attachments/assets/28139fd0-949e-4d54-a50a-236ff2c8334d)

After the roll:

![image](https://github.com/user-attachments/assets/a4abfb86-abc1-4c5d-8872-df12d63a03e3)

### Note: 
Patch, Trinket and Loadout will only work if you selected a class before. In the case you are creating a character with no class, or just a text entry on the class field you will have to manualy add the loadout, trinket and patch later on the character sheet.

## 5. Save the character
Before saving the character please note the "Remove Previous items" buttom, this is checked by default and it will clean up the character of previously existing items and skills before saving. If you uncheck this option the skills and items will be just added to already existing ones. This could be usefull in cases of death and the new character "looting" the previous one, so there is no need to transfer the items.

![image](https://github.com/user-attachments/assets/7532cea3-4f40-47c3-886e-665d680e9fc1)


To save the character with the current values, (if something is missing/not rolled will no be saved) click on the "Save character" button:

![image](https://github.com/user-attachments/assets/b8d5f722-bed5-4ff3-8f1b-245d3474719e)


# How to create a new class for the character generator
The class is a new item type introduced in version 0.5.25 that define the attributes, advancement and options of a class in mothership. 

To create a new class simply create a new item of type class: 

![image](https://github.com/user-attachments/assets/8e223e60-8aa6-4a5b-a6fd-ccb7223335bc)

![image](https://github.com/user-attachments/assets/989f4cb5-a957-4311-844f-61605e4ba430)

The "class item type", from now on just only "class" have the following elements/sections:

![image](https://github.com/user-attachments/assets/5ef61d58-a64a-4d26-a9d3-f37e9f121f82)

## 1. Name
This is where you define the name of your class, ie: Marine, Teamster, Android, etc

## 2. Atributes
Here you can define Fixed increment/decrement for each atribute in addition to the standard 2d10+25. For example a Marine would have a 10 in combat here and an android +20 to intellect.

## 3. Wounds
This are the extra wounds the class have on top of the normal 2. so a marine would have 1 here, but a teamster just 0. if for some reason you want a class with 1 wound you'll need to write -1 wounds here.

## 4. Saves
Saves are similar to attributes, we write here the increment/decrement for each save in addition to the standar 2d10+10. For example for a Marine we need 10 Body save and  20 Fear save.

## 5. Robotic status
This is a boolean check to specify if this class is robotic, like the android, or not. 

## 6. Trauma response
In this text box we can write the trauma response for the class. It will be copied over the character sheet.

## 7. Desciption
This is a textbox for flavor text for your class. This text will not be reflected over the character sheet.

## 8. "Stats & Saves"
This part is to define the optional stat and saves, like the one for the android: -10 to 1 stat. To do that first we click on the "+ Add option" text, and a litle pop-up apear where we can select the value (can be positive or negative) and the stats and saves that can be choosen for that value.
For the android we need to configure it like in the picture, and the click create:

![image](https://github.com/user-attachments/assets/0844a135-d87b-482a-84ad-decb873e8a58)

That will create the following row: 

![image](https://github.com/user-attachments/assets/f96c992b-e9dd-40d4-95a2-72ed04103d52)

This row can not be edited later (for now) and the row need to be deleted and recreated if an error was made.

## 9. Fixed Skills
This is a list of skill always granted by the class, in order to add skills to this list you need to drag a "Skill item" from a world element or a compendium into the empty space bellow.

For example, for the Marine we need: Military Training and Athletic, and it would look like this:
![image](https://github.com/user-attachments/assets/b7c578f4-ece9-491b-b25c-6b7bb45c778c)


## 10. Selected Skills
In this section we can define set of skills that can be selected by the player based on the rank of the skills,
Trained, Expert and Master will grant the player only the skills defined by the number. But Expert Set and Master Set will grant the player the master or expert skills and the necesary prerequisites (the player can choose the prerequisite in case of multiple ones exist). 
To enable the selected skills simply write the number of skills you want the player to be hable to choose. 

For example, the Scientist should look like this:
![image](https://github.com/user-attachments/assets/b18757df-547f-4621-beb1-2a325982e818)

## 11. Optional Skills
This sections is similar to the selected skills but you can have groups and on each group a set of options, the player will then choose one of the options of the group to apply it to its character. To add a group simply click on "+Add group" and a list will apear with an empty/editable row. 
In the row you can provide a name for the option, and similarly to "Selected Skills": Trained, Expert, Master, Expert set and Master set. But we also have "Skills" that are fixed skills, to add them to the option simply drag and drop them. When you are happy with the option click the save button. 

Once created the options can not be edited (for now) but you can always delete the option and recreate it. 

To delete a group of options click on the trash icon on the header of the group. 

For example, an Android that have Bonus: 1 Expert Skill OR: 2 Trained Skills will look like this:
![image](https://github.com/user-attachments/assets/bb642840-23b7-4cb3-8bcc-2c31b3c1ac2c)

## 12. Tables
In this section we can cofigure the item tables to be use: Trinket table, Patch table and Loadout Table. 
Write on the corresponding text entry the full UUID of the table, if you are using a compendium it should look something like this:

![image](https://github.com/user-attachments/assets/a76e0811-fbcc-4736-85c4-1647a43ed992)


## 13. Common Skills

This last section is a list of common skills for the class to be use on random character generator, and quick npc generator that are yet to be implemented. (yes, random NPC generator with full character sheet is comming, ^_^, but dont go telling anybody)

