Well, the mod is currently in no state to be tested. In fact, attempting to open the mod without using debug mode will crash the game during start up. That is because there are many many unknowns currently. However, there are ways to view progress! But for that, we need some proper file management!

# Setting up Github desktop
First thing you need to do is download Github desktop (A download link find below). I will not go into the details of how to set-up GitHub exactly; the link and google should help you figure it out.

* Github desktop download: https://desktop.github.com/

Once you have acquired Github desktop (or already have it), next thing you want to do is set up the repository! To do so, we first need to find a certain folder. This folder is the mod folder of HoI4. You can find it usually under "..\Paradox Interactive\Hearts of Iron IV\mod" or similar depending on how your game is installed. In this folder, there are a bunch of .mod files in case you have downloaded mods before. When you find the folder, you want to copy over the **path** (the bar on top of explorer with all the folder names). 

Then, you want to go back to Github, and **clone** a repository. Select Scotty022/Anterra2 and in the _local path_ paste the path you copied earlier. You can now click clone, and Github will download the repository to the \mod\Anterra2 folder. 

Once the download is completed, you want to open the folder and **COPY** the file "Anterra2.mod", and paste it in the \mod folder. This will enable HoI4 to read the folder.

# Setting up Hearts of Iron
Now that you have the mod in the right place does not mean it will work. What you will want to do is set the game into debug mode. If you have the game downloaded via steam, you can do the following:
1. Open steam, go to your library.
2. Right click on Hearts of Iron 4 and select *properties* from the appearing tab. A screen appears with the general properties.
3. In the bottom of that screen there are *start options*. In the field, type _-debug_.
The game has now converted into debug mode.

Now we only need to add the mod to the start-up sequence. To do so, start HoI4 and in the Launcher screen, go to Playsets. In case the mod shows up, turn on the mod here.

The mod might not have shown up, in which case you will need to press "Add more mods" in the top right. A list of Installed mods will pop up, from which you select the Anterra2 mod. Press "Add 1 to play set" in the bottom left.

Note: make sure you have disabled all other mods! Otherwise, the game might encounter contradictions in its code and crash upon start up.

# Starting up the game
With your playset selected, press Play in the home screen of the Launcher. The game will boot up as usual. At some point, a text editor screen will be prompted to open and spew a whole bunch of error codes. Don't be afraid! Do not! The computer smells fear! The error messages are the computer reporting files missing, and the game will continue to load.

After loading, you will come in the titlescreen with a warning that the game might crash if you press play. That is true. However, in the menu you now also have the "NUDGE!" option, which is the state editor of the game. Pressing that shows the map. 

If the game does not boot up to the titlescreen, something went wrong! It might be that you have conflicted mods enabled, or that you did not enable the debug mode correctly. Advise on Discord for help.

# What does NUDGE do?
Nudge can be used for editing certain files easier. I do want to mention that the functioning is a bit more complex in a Github setting than the usual. There will be a tutorial on that later.

Regarding _what_ you can do in the NUDGE tool, I refer to other literature in no particular order:
* https://hoi4.paradoxwikis.com/Modding
* https://www.youtube.com/watch?v=0uBkW4aVqso (the video might be slightly outdated from 2017)
* https://www.youtube.com/watch?v=YbViu2xl--s
* https://www.youtube.com/watch?v=RENWnf9sBco

I also want to mention the [Tutorial on data of states](https://github.com/Scotty022/Anterra2/wiki/States-and-how-to-work-them) from this wiki as well! 