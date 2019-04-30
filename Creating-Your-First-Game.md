# 0. Prerequisites
To use IntFicPy, first make sure you have Python 3 installed, and you are familiar with how to run Python files on your system. python.org has excellent resources for installing and using Python.<br>
You also need to have the PyQt5 library installed in order to create a game with a graphical interface. Instructions for creating a terminal game will not be covered here.<br>
All other libraries used in IntFicPy are standard.<br>

# 1. Setting up your project
Create a folder for your game, and copy the intficpy folder inside of it. Create a new .py file for your game.<br>

# 2. Imports
To create a game with a graphical interface, import the following files:<br>
`import sys`<br>
`from PyQt5.QtWidgets import QApplication`<br>
`from intficpy.room import Room`<br>
`from intficpy.thing import Thing, Surface, Container, Clothing`<br>
`from intficpy.player import Player`<br>
`import intficpy.actor as actor`<br>
`import intficpy.parser as parser`<br>
`import intficpy.gui as gui`<br>


# 3. Creating the GUI Application
To create to GUI application, add the following code below your imports:<br>
`app = QApplication(sys.argv)`<br>

At the bottom of your file, add the following lines to create the main screen, and start the application.<br>
`# type your game code before this`<br>
`screen = app.primaryScreen()`<br>
`screen = screen.size()`<br>
`ex = gui.App(me)`<br>
`ex.show()`<br>
`sys.exit(app.exec_())`

# 4. Creating the First Room
Create an instance of IntFicPy's Room class with the following syntax:<br>
`room_name = Room("Room Title", "Description to print when the player arrives in the room.")`<br>
# 5. Creating the Player Character
Create a player in the room like so:<br>
`me = Player(room_name)`<br>
If you choose to use a variable name other than 'me', make sure to modify the argument passed to gui.App in step 3.

# 6. Creating Items
**Warning: Do not create items or rooms inside of loops, conditional statements, or functions as this will break the save/load system. Placing items in a room inside of such constructs is permissible. Support for dynamically created identical items is coming soon.**<br>
Create items for the Room using the Thing class.<br>
`thing_name = Thing("noun")`<br>
The quoted string should be a one word noun, by which you want your players to refer to the item. For instance, call a rock "rock". You can add synonyms ("stone", "pebble") one by one with the following syntax:<br>
`rock1.addSynonym("pebble")`<br>
You can also add adjectives to your item. Pass setAdjectives a list of strings containing all adjectives you wish to apply.<br>
`rock1.setAdjectives(["round", "grey"])`<br>
Our rock will now be described as 'a round, grey rock.'
# 7. Moving Between Rooms
You can create any number of rooms in the same way you created the first. Connect them together by setting each room's direction properties.<br>
`forest7.east = beach2`<br>
`beach2.west = forest7`<br>
Make sure to set the direction property AFTER the definition of BOTH rooms.
# 8. Actors, and Other Thing Subclasses
See examples for how to define Actors, Surfaces, Containers, and Clothing.
# 9. Custom Functions
Game creators can embed custom functions inside any text that's printed during the game. This could be used to randomize descriptions, respond to an item being seen for the first time, etc. To create such a function, first create a Python function, with a single argument app, then add it to parser.inline.functions:<br>
`def test2(app):`<br>
`&nbsp;&nbsp; return "You blink. "`<br>
<br>
`parser.inline.functions["test2"] = test2`<br>
Return values should be strings to print.
# 10. Run Every Turn
Game creators can also have functions run every turn. This could be used to count turns, describe weather and atmosphere, etc. To create such a function, create a Python function with a single argument app, then add it to parser.daemons. <br>
`def windFunc(app):`<br>
`&nbsp;&nbsp; p = random.randint(1,7)`<br>
`&nbsp;&nbsp; if p>6:`<br>
`&nbsp;&nbsp;&nbsp;&nbsp; app.newBox(1) # creates a new textbox with style 1` <br>
`&nbsp;&nbsp;&nbsp;&nbsp; app.printToGUI("The wind whistles against the shack.")`<br>

`parser.daemons.add(windFunc)`

# Conclusion
IntFicPy has many more capabilities than what's described here. Feel free to explore the source code, and the examples.
IntFicPy is also still in early development, and contains bugs. In addition, some features are not yet completely implemented, and some features standard to IF are not yet implemented at all. Please check back often, as development is very rapid at this stage. Thank you!
-JSMaika
