"Hey, I want to change the provinces on the map to match my country!"

No worries, that can be fixed! But first, lets talk about how provinces work, so nothing goes wrong!

# What are provinces exactly
Provinces are the smallest land entities in Hearts of Iron. They can be combined into states and then into nations. Each province has an unique code to keep track of what province they are part of, what terrain it has, and if some of the important buildings/cities are located there. This unique code is linked to an unique colour. The colour is defined as RGB colours in 8-bit (256 colour levels for each Red, Green and Blue, a total of nearly 17 million colours). So every province has his own colour; these might look like the other, but it can be that for example the Red is off by 1 level (which you cannot notice with the naked eye). But, even though you cannot see it, the computer very well can. So **it is important to ensure that every colour only exists once**!

![Example of how provinces.bmp looks](https://i.imgur.com/V3ej2mc.png)
_How the provinces map (provinces.bmp) looks like_

# How do I ensure every colour is used only once?
The map has been rendered by a computer, automatically dividing all the land and sea into small unique provinces. This means that a whole lot of colours are already in use! But luckily, there are two ways to deal with this.

## Redrawing provinces
One option is to redraw provinces. You can use the colour droplet to pick a colour of a province and redraw its shape. Be sure to not create enclaves of colours!

A variant of this is picking a colour from the map, writing down its RGB code, and then 'removing' that province and then using that colour to draw a new province somewhere else. You need to be really careful with this, and it is advised to only use this with for example provinces that are split in two at a border during a redraw.

## Try finding new colours
That a lot of colours are in use does not mean all colours are in use. In fact, not even half of the colours are in use (this does not mean you should not be careful with duplicates!!!). What you can do is pick a colour from your colour wheel and then draw a dot on the map. Then, select the Magic Want and turn off 'continuous'. Then click the pixel you placed and zoom out the map. If no area on the map appears to have been selected, you have found a new colour! Remove the dot and draw the province you want :)

If some province **does** light up, it means the colour is already in use.

# Working on the map
Using the two previous methods, you can edit the map in a safe way.

Now load in the map from the folder 'map' and then _provinces.bmp_. Open it in your favourite image editing program and get to work! When finished with your work, you can upload the map back again to the respitory. As the update title, put: "U- provinces map" and in the comment, mention which nations you have worked on. This way we can keep track of progress!

# Tips!
1. When editing maps, you can overlay other maps using transparent layers. However! Make sure that you get the colours from the right layer :)
2. Make sure that provinces aren't too big or too small! The default sizes are pretty okay, so try too keep that.
3. Double check for accidentality splitting provinces; when drawing new borders, you might have divided a province up. Make sure both parts have either different colours or annex one/both into neighbouring provinces.
4. Very small islands can be annoying. If the island is less than 10ish pixels big, then it convenient to merge it with another island or a mainland province! You can have as many small islands as you want, but try making them share the same sea region (darker 'provinces'). Also make sure that one of the islands is at least 8 pixels big, even if it is artificially.


Thank you for helping! For any questions, ask @Pjoot (or @TurtleAndRabbit / Mursland on Discord).

Sources and more reading:
*  https://hoi4.paradoxwikis.com/Map_modding#Height_map