States are collections of provinces. They have many parameters important to the game, which all have to be defined in **State files**.

# What are states
A state fire can be found in your game files under '\history\states\' and take the shape of '###-name.txt' files. The the ### stand for a number which is the id of the file, which you should never change. 

Inside the file, you can find a number of things: which provinces are part of the state, the name, who owns it, who has a claim on it, what buildings there are, how many people live in the province, and various of other small things. There will be many many of these state files, and updating each hand by hand can be a pain in the ass; therefore, we have created a spreadsheet which can be used to update all the files automatically! A link to this you can find bellow. 

**The collection of all state data:**
* **https://docs.google.com/spreadsheets/d/14EU_Lp9Rm_Lbt5dcttNY01JkOPeeQKuHjGKQLE5_hXw/edit?usp=sharing**

# What does all the spreadsheet stuff mean? 
Well, luckily for you, each column is equipped with a small description when you hover it! But for some consistency here are the descriptions (and some other stuff):
### id
The id is an identifier of the state, do not change it, as it will confuse the game a lot.
### name
The name of the state. You can change this when you communicate it with the others.
### population
This is the population of each state. The sum of them should equal your nation's population. Population affects recruitment (which is determined as a percentage of all 'core' states), production (how many factories can be in the state), and some other small factors.
### Owner and cores
Nations are abbreviated to 3 letter codes. Ask Scotty if you dont know what your country code is. 

The Owner parameter determines who is the current holder of the state. The core determines who has a population living there. Usually, the owner has also a core on the state, but that is not mandatory. When an owner has a core on his own states, it has full access to its resources and manpower. When he has no core on it, he will get a debuff for that state. If you have a core on a state which is not part of your nation, you can declare war on the holder fairly easy. However, it is not mandatory to have a core on an enemy to declare war.

### Victory points
In a war, one has to conquer the enemy. Victory points are more valuable than other provinces. The victory points are determined as a id of a province and a size (rn set as 1, balance will come later). It will be hard to do it yourself, so ask someone if you need help placing victory points. 

Note: They are fully optional and should only go for important settlements (capital, large cities, etc.). Right now, there is a soft cap of 3, but more are possible at a later stage.

### Infrastructure
The level of the infrastructure determines the amount of resources extracted, the amount of supplies that can be moved through the region, and a few other factors. 

The value needs to be between 1 and 10. Poor states are usually 1-3, developed states 4-5, advanced states 6-8.

### Civi and mili (Civilian and Military factories)
Civilian factories are used for constructing buildings and trade, Military factories for constructing weapons and planes. Keep it a bit balanced, and ask around for advice.

### Refinery
A special structure. You can add them with permission

### Airbase
Every state can have 1 airfield from which planes are deployed. Having no airbase means that no planes can be deployed from there. Each level will increase the amount of planes deployable in that state.

Value is between 1 and 10, or no value.

### Building factor
A factor used to determine building slots in the state. It defaults to 1 and that is the standard. You can change it if you think there cant be many factories in the state, but also know that it is based on technology level and population of the state, so you never touch it except for some special cases.

# Example
You can find an example for Mursland under state ID's 58, 59 and 60.