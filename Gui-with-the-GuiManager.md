# Depricated API use the GuiSystem instead. Tutorial: [GuiSystem](https://github.com/dg092099/Dillons-Java-Game-API/wiki/Gui-with-the-GuiSystem)
# Gui with the GuiManager
There are a few methods in the GuiManager in regards to Gui. You may need to use one of these depending on what you need. 

### Blackout
When you use a blackout, this means that the entire screen will be filled with the image or data given.
When you use it, you would invoke one of the blackout methods in the guiManager.
If you want to use an image to do this, the method you invoke will require the image as a parameter only.

If you would like to make a blackout with some text, you would invoke the same method, however you give it a background color, the text to display, a font name, a font size, and the font color.

When you do this, you will then encounter a screen showing what you requested.

### Dialogs
You may eventually need to use some form of a dialog. You can do this easily through a method in the guiManager.
The method is showDialog. It will take several parameters: The text you want to display, the font size, and the border color.
If you do this, the game will show a popup using the border color you requested with the text in the middle.

### Prompts
This is similar to dialogs, with the exception that you can respond to them. They use the same parameters as a dialog.
The only exception is that there needs to be a long inputted. This will identify the prompt later. When the player presses enter,
the guiManager will fire a promptEvent. The metadata in the event is the message and the number you used earlier.

### Checking gui
There are a few functions to cleanup or check for the gui. The first is the clearBlackout method. This does what it says, and removes the blackout.
One other is getDisplaying which will show if the guiManager is showing something on the screen.