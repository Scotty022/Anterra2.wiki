The basis of all HOI games is creating and commanding units. In this tutorial, I will explain how to create units and unit templates that will be available at the start of the game.

There are several steps to creating units and unit templates. 
1. Creating Necessary Files
2. Creating Unit Templates
3. Creating Units
4. Naming Units

# Creating Necessary Files
To create your nation's army, there are 2 files you need to create. The first file is named TAG_1936.txt where tag is the country tag and is located in Anterra2>history>units. The second file is TAG_names_divisions.txt where tag is the country tag and is located in Anterra2>common>units>names_divisions. 
## TAG_1936
TAG_1936.txt contains the Units and Unit Templates available to your country at the start of the game. It is split into 2 sections. The first section is where your unit templates are located and the second section is where your units are created.
## TAG_names_divisions
TAG_names_divisions.txt is where the names of your units are stored. It contains a section for each template but additional naming conventions can be added even if they are not used by default. 

# Creating Unit Templates
Unit templates are the basis of every single unit in the game. Without them, you simply cannot make units. Luckily, unit templates follow a basic structure that can be copy and pasted and then modified to create different units. 
## The Template
Each unit template will follow the following template which is stored in TAG_1936.txt.

![](https://i.imgur.com/rFLImIN.jpg)

_Sample Unit Template_

### Name
The name is what the unit is called and is how it will appear in your template list in the game. 

### division_names_groups
division_names_groups refers to an ID that will be required to properly name each division. We will return to this later.

### Regiments
In HOI4 there are 3 levels of organization. The smallest unit is the battalion which is represented by a single rectangular icon within each unit template. Just above battalion is the regiment. Each regiment is represented by a vertical column within each unit template. Finally, we have the division itself which can consist of multiple regiments and support units.

Within the sample code for a division template above, we see there is a section for regiments represented by regiments = { }. Each line between the 2 brackets is a single battalion. Battalions are stored in something similar to a 2d array where each x and y coordinate corresponds with a column and row. For example, infantry = { x = 0 y = 0 } is an infantry battalion located in the first column and first row. cavalry = { x = 2 y = 2 } represents a cavalry battalion located in the 3rd column and 3rd row. As shown in the template, when creating units you should work left to right completing each column before moving onto the next.

For a full list of potential battalions, you can consult Anterra2>common>units.

### Support
The support section of each division template is where your division's support companies are located. It follows the same structure as your regiments but you can only have one column so your x value should never be any value other than 0. For a list of support companies you can include please consult the link below.

https://hoi4.paradoxwikis.com/Support_companies_technology#Technologies

# Creating Units
Creating Units is done in the units = { } section of the TAG_1936.txt document. 

![](https://i.imgur.com/fHRvVb3.jpg)

_Sample Code to spawn a unit_

As seen in the sample code, spawning units also follows a basic template. Within division = { } it should have name, location, division_template, start_experience_factor, and start_equipment_factor.

## Name
Name is the name of your unit. Naming your unit can happen in 2 ways. First, by using name = "". This is good for naming pre-existing units that don't abide by your normal naming convention. You can simply insert whatever you want to call your unit into the quotes. The second way to name units, is by using the following snippet of code. 

![](https://i.imgur.com/TvJJDXZ.jpg)

_Naming Units Alternate Method_

This snippet of code will allow you to generate names following a naming convention you will establish in TAG_names_divisions.txt.

## location
Location is where the unit will spawn. The number value is the province ID you want said unit to spawn in. To find your unit ID you can locate it in the Nudger or you can play a game and use the debugger to get the province ID.

## division_template
Division_template is which template this unit is using. Without this, the unit will not spawn. The string value that goes between the quotes is the name of the template. If I wanted to spawn an Infantry Division, I would type Infantry Division because that is what I named this sample unit in the sample unit template provided above.

## start_experience_factor
Start_experience_factor is how much experience your unit will spawn with and is completely optional. 1 experience factor will make your units veteran, 0 experience factor will make your units green, and 0.5 experience factor will make them regular

## start_equipment_factor 
Start_equipment_factor is how much equipment your units will spawn with. 0 equipment factor will give them 0 equipment and 1 equipment factor will make them spawn fully equipped.

# Naming Units
Naming units takes place in the TAG_names_divisions.txt file located in Anterra2>common>units>names_divisions. This file is one of the more complicated parts of creating units. When creating your own file it is easiest to copy-paste from an existing file and change the names and tags to suit your own needs.

Like the Unit Templates, naming units has a template that can be followed and modified.

![](https://i.imgur.com/ceYiujV.jpg)

_Naming Units Template_

## ALV_CAV_01
In this sample, ALV_CAV_01 is the ID I referred to earlier. It will be used in the division_names_group of the division template to identify what names will be used for the template. For your own templates, it should use your countries tag. 

## name
Name = " " refers to what the naming convention will be referred to as in the template naming convention drop-down menu in-game.

## fallback_name
Fallback_name refers to the naming convention that will be used when the game runs out of ordered unit names. If you'll notice, the sample template provided has %d. Kavallerie-Division. %d means it will use whichever decimal number it is currently on. For example, if you start your ordered unit names at 1 and end it at 4, after 4 the next unit spawned will be the 5. Kavallerie-Division and so on. You can also use %s which will use roman numerals instead of numbers.

## ordered = { }
Ordered = { } is a list of specific names you want units to have. for example, if I wanted to have a unit called the 1st Volunteer Cavalry 'Rough Riders', I would have it listed as 1 = { "%dst Volunteer Cavalry 'Rough Riders'"}. One potential issue you may encounter is if you skip numbers in the ordered section. If you go from 1 to 101, then the next unit spawned, even if it is a fallback unit, will be 102. Additional testing is required to see if you can circumvent this issue.