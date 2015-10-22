# Gui with the GuiSystem
This tutorial is for version 1.11 or above. If you need the tutorial for 1.10 and below, go to [GuiManager](https://github.com/dg092099/Dillons-Java-Game-API/wiki/Gui-with-the-GuiManager).

The new system will allow you to make your own GUI. 

***
The newest addition is the GuiComponent interface, all GUI would implement this interface. In the interface there are several methods to override:
* bringToFront() - Use to move the menu to the front.
* dropBehind() - This is to move the menu behind another component.
* getSize() - This method should return an integer array composed of a width and a height. This is to indicate where to put the keyboard focus.
* getTopLeftCorner() - This indicates where the top left of the GUI is.
* getZIndex() - This should return an int that tells where the GUI should be on the screen. The lower the number, the higher it is on the canvas.
* onKeyPress(java.awt.event.KeyEvent) - This method occurs when a button is pressed.
* onMouseClickLeft(int, int) - This method fires when the GUI is clicked. The coordinates are absolute to the screen, but is planned to be fixed to be relative in a future update.
* onMouseClickRight(int, int) - This fires when it is right clicked.
* onUpdate() - Fires in coordination with the engine.
* render(java.awt.Graphics2D) - This method allows the GUI to render.
* slide(int, int) - This fires when the mouse tries to drag the GUI.

***
The GUI package contains a few built in components, specifically what was already there, but converted over.
The classes are:
* BasicDialog - The basic dialog box invoked from showDialog() method in the old API.
* BlackoutImage - This is the same as the blackout method in the old API, the method that only takes an image.
* BlackoutText - This is BlackoutImage, but can use text.
* Prompt - This is the same as the showPrompt() method in the old API.

***
In the GuiSystem class, there are a couple of static methods that handle the GUI. The most prominent is the startGui method that takes a GuiComponent. It will show the GUI on the screen that's given. The other is removeGui, which removes the component. Note that the constructor for this class should not be used under normal circumstances.