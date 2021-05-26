This section will be about customizing politics and (potential) political leaders.

# Ideologies
In-game, there are 5 main-ideologies with each their own modifiers. They are set on a national level. Each ideology is split into sub-ideologies, which give some aesthetic flair to leaders (_note that sub ideologies do not (yet) give bonuses_). The following ideologies (and their sub ideologies) are currently in game:

* democracy
** conservatism
** liberalism
** socialism
* communism
** marxism
** leninism
** stalinism
** anti_revisionism
** anarchist_communism
* fascism
** gen_nazism (name will change)
** fascism_ideology (a more general description of the ideology)
** falangism
** rexism
* neutrality
** despotism (= kingdom)
** oligarchism
** anarchism
** moderatism
** centrism
* authdemocracy (a new ideology)
** authoritarian_democracy

# Setting a national ideology
Go to your nation's history file (history/countries/TAG - name.txt). Here you can find the set_politics variable. Example:

	set_politics = {
		ruling_party = neutrality
		last_election = "1936.1.1"
		election_frequency = 48
		elections_allowed = no
	}

This determines what your ruling government is at the start of the game. For ruling party, you can select one of the five **main ideologies**. Under the set_politics parameter, you should find the set_popularities parameter. Here you can set the popularity of each main ideology within the nation. Note that the total should be 100 (as it is a percentage). Example:

	set_popularities = {
		democratic = 67
		fascism = 7
		communism = 0
		neutrality = 18
		authdemocracy = 8
	}

Note that the popularity is what the people want, not what the government is.

# Setting leaders
If you scroll below, you should find an example of a leader. A nation has one set leader (which is the leader with a sub ideology matching the national main ideology) as well as various leaders of other ideologies waiting for their time to come. An example, with each parameter explained below:

	create_country_leader = {
		name = "Martin I"
		desc = "POLITICS_Martin_I_DESC"
		picture = "Portrait_Mursland_Martin_I.dds"
		expire = "1955.7.7"
		ideology = despotism
		traits = {
			staunch_monarchist unpopular_monarch
		}
	}

* name: the display name of the leader
* desc: the description of the leader. This text shows up when you hover over the leader and adds some flavour to it all. To set the description, use the template "POLITICS_name_with_lowerscores_DESC". You can then go to /localisation/leaders_description_l_english.yml and add your description there.
* picture: here you determine the image used to display your leader. The image has to come from gfx/leaders/TAG/Portait_name.dds. If you do not define a file, or refer to an not existing file, it will show the default leader silhouette. Note that you can also refer to images in the base game, or can copy over images into the folder with adjustments.
* expire: the date the leader 'expires', in other words: ceases to exist. Usually you will set this "1970.1.1" (After the game ends), but if your leader dies early, you can adjust the date.
* ideology: here you select a **sub-ideology** your leader has. The selection does not affect the game beside a flavour text. Based on your national main-ideology, a leader with matching sub-ideology will be displayed.
* traits: these parameter determines if your leader has special modifiers. This is an optional parameter, and can be removed if you do not desire to use it for the leader at hand. A list of traits can be found on [this HOI4 wiki link](https://hoi4.paradoxwikis.com/Political_parties_and_leaders), and more traits can be made on request. Please, do not spam your leader full with all kinds of traits, and be realistic. Besides, negative modifiers are more challenging and fun than only positive ones ;)

Since there are 5 main ideologies, the most ideal case is having 5 leaders in your file for each. **If you do not make a leader for an ideology, the game will auto generate a leader for the nation, so do not fret if you cannot come up with an idea!**

If you need inspiration, you can check history/countries/MUR - Mursland.txt and the Mursland section in the localisation file for some ideas. If you have questions or issues, you can ask in the discord :)