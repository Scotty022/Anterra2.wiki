# What are national ideas?
National ideas are a set of modifiers for your country. They make your country unique in playing and have various uses. The types of ideas are:
* National spirits (called 'country' in coding)
* Political advisors
* Theorists
* High command
* Army, air and navy chief
* And a whole bunch of different manufactures

They all have to be defined in various places, so this is a tutorial for it! :)

# What do I need?
Beside having the git and mod on your computer, you need the following files:
* File: /common/ideas/{country}.txt (you should make this one)
* File: /history/countries/TAG - {country}.txt (should already exist)
* File: /localistation/ideas_l_english.yml (idem)
* File: /Interface/ideas.gfx 
* (optional) Folder: /gfx/interface/ideas/ (we come back later on images)

In case you get lost/mess up, you can use the Mursland files for reference, or ask @turtleandrabbit on Discord.

# Creating your first idea
First, you need to determine what kind of 'idea' you want. This helps keeping the focus in check during work. Note that although the various Idea types differ in-game, they are coded very similar. For illustration purposes, lets say you want a national spirit (the big icons on your overview screen you start with or get via focuses). You will need to do the following things:

## Step 1: creating the base
create the aforementioned '/common/ideas/{country}.txt' file (henceforth counrty_idea file). Copy over the following template:

	ideas = {
		country = {
			Martin_I = {
				picture = Martin_I 		# refers to /Interface/ideas.gfx, later more
				allowed = { 			# determines who can get it. Used for advisors and such
					original_tag = TST	# place your country tag here
				}
				available = {				
				}

				#cancel = { }

				removal_cost = -1
			
				modifier = {
				}
			}

		}
	}

This will form the base of your national spirit. From here, you can add modifiers. For a full list of modifiers, see [this HOI4 wiki link](https://hoi4.paradoxwikis.com/Modifiers#Country_scope). Note that it might not always be up to date or accurate, so somethings you have to try around a bit.

## Step 2: gfx and localisation
When you have created your base, it is time to get crafty (or just copy existing stuff, lol). 

Firstly the icon used: to set an icon you need to change the picture parameter. You use the name of a 'SpriteType' found in the ideas.gfx. You can either use the in-mod file one for a custom image, or use the main game folder (Documents\Paradox Interactive\Hearts of Iron IV\mod\Anterra2\Interface\ideas.gfx) to look for one from the base game. 

To add a custom image, add an image (.dds) to the /gfx/interface/ideas/ folder. Give it a name starting with 'idea_'. Next, go to the mod's ideas.gfx file and copy the entry for Martin_I. Add the route+filename as the texturefile parameter. Change the name parameter to one matching your national idea. Make sure you have added 'GFX_idea_' in front of the name you are going to refer to. Example

	SpriteType = {
		name = "GFX_idea_Martin_I"		# The 'GFX_idea_' part is required here
		texturefile = "gfx/interface/ideas/idea_Martin_I.dds"
	}

Localisation (aka name and description) is optional, but nice to have, even if it is an initial short description. To do so, go the the ideas localisation file. Here, you write down your national idea name followed by ':0 ' and then the name you want displayed. You can add a description by copying your entry and adding '_desc' after the name and before the ':0 '. Example: 

	Martin_I:0 "Martin I"
	Martin_I_desc:0 "Overlord of Bonamech and Traxí, Duke of Circe, Heleovo and Visia. Also known as 'Martin the Stern', Martin I is the de facto king of Mursland. Assending power in 1922 after his fathers death, his reign has been busy. The 1926 Barxia war with Lusjki was his fireproof, which was greatly won by the Mursian troops. Since then, he has used his anti-communist and nationalist platform to oppress opposition to his political interventions. His scheming has greatly impacted the political landscape in the country; not only did it saw the rise of the MPP and Martinites, but also Katá-Vasiliko which was formed as a direct response to the former."


## Step 3: Testing out
To test your idea, you will have to add it to your nation. To do so, go to your nations history file (/history/countries/TAG - {country}.txt). Add the following:

	add_ideas = {
		YOUR_IDEA_NAME
	}

This will make your country have the focus on the game start. Note that if you already have an add_ideas variable, you should add your idea name onto there.

You can now run the game (in debug mode) to check if everything works right. Go single player -> new game -> your nation -> start. If everything went right, you should now have a working focus. If not, notify @turtleandrabbit and he might be able to help.

If everything worked, congrats! You did it!

# Advisors, theorists and chiefs
Now you have created your first national spirit, you can also learn how to make the other ideas. Its the same process except you now have to do it under a different category. For a few examples of default officers, I refer to the /common/ideas/zzz_generic.txt file.

Note that if you are creating a duplicate of version of an idea that exists in zzz_generic.txt, you can "unsubscribe" the generic idea by adding 'tag = TAG' to the not allowed section. Example:

	generic_communist_revolutionary = {
		
		allowed = {
			NOT = { OR = { tag = MUR tag = VRT tag = SAM } }
			NOT = {
				has_available_idea_with_traits = { idea = communist_revolutionary limit = 1 }
			}
		}
		...

For more questions, ping @turtleandrabbit in the discord.